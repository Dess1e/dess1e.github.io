---
layout: default
title: My AirPods wouldn't switch to my Mac because someone else was logged in
---
# My AirPods wouldn't switch to my Mac because someone else was logged in

## TLDR
If your AirPods are not automatically switching to your Mac and connect only manually from the Bluetooth menu, run this while you're using the Mac:
```bash
notifyutil -g com.apple.sharing.activity-level-changed
```
If it prints 1, this is very likely your bug: another macOS account is still logged in in the background (Fast User Switching). In that case macOS stops reporting that you're active, and the AirPods logic relies on that to know when to connect.

**The solution** is to log out of every other account: switch to it, then Apple menu -> `Log Out <account name>`. Run the command again, and it should print a number larger than 1. If it still prints 1, do a reboot and don't log into the other account.

## The problem
AirPods autoswitching is one of the sweetest fruits of the Apple devices ecosystem where things, as advertised, "*just work*". Until "*they don't*". One random morning I noticed that starting music on my MacBook after opening it up in a cozy coffee shop started blasting it from the speakers at full volume, embarrassing everyone sitting nearby. "*Ahh, yes, bluetooth tech at its prime*", thought I, accepting that after a year of flawless bluetooth audio handoff experience this system may fail once and I won't blame anyone. I forced the bluetooth connection from the settings and called it a day.

But the next day the same happened. Then in a couple of weeks I noticed that I've already changed my habit of using my computer by always connecting AirPods manually through Settings every time I open the lid up. Surely, no reboots or daemon restarts fixed anything. This made me angry, so I started digging for some answers.

## The hunt
The problem was pretty much easily reproducible:
1. AirPods in their case, closed.
2. Take them out, start audio playback on your iPhone (or I guess any other Apple device).
3. Check your MacBook bluetooth connections, AirPods still not connected.
4. Start audio playback on your MacBook, no AirPods connection icon comes up, sound plays through the default output device, music still comes from your iPhone.

A year of daily macOS experience makes my face scowl on step 4, because I got so used to it doing an instant switch. And yes, as you may have guessed already, searching the internet yielded no particular solution, but it looks like people have had some related problems for nearly a decade:

- [AirPods Pro 2 not switching automatically from iPhone to Mac (Sonoma)](https://discussions.apple.com/thread/255202339)
- [Automatic switching not working with AirPods 4 ANC](https://discussions.apple.com/thread/256219837)
- [Auto unlock iMac with Watch not working with two users](https://forums.macrumors.com/threads/auto-unlock-imac-with-watch-not-working-with-two-users.2170116/)
- [Fast user switching breaks Handoff, Continuity and Watch unlock](https://mjtsai.com/blog/2021/02/18/mail-search-vs-big-surs-fast-user-switching), "submitted multiple radars over the last 4 years, still not fixed" (that was 2021)

The last two aren't about AirPods at all, but remember them for later.

I'd found some info about the macOS smart routing system using some 'activity' levels and adapting its decisions to them dynamically. So I redid the test, but in the end went off blasting music while violently doing stuff, like pausing and resuming playback, changing volume, etc, hoping this activity parameter may be impacted by such moves. And... it did just randomly connect and switch. Not in that neat seamless way as before, but it did. I tried to reproduce that 'random' switch and concluded it doesn't depend on any of my activity. The delay seemed really unpredictable: sometimes the switch could happen in several seconds, sometimes it didn't happen for almost two minutes and I gave up.

So there is something going on, and here I decided we need to read some logs. But *which logs* do you even read? I had to research a little which daemons are there and what they do. There are *a shit ton of them*. To filter stuff out we will focus first on how audio flows from apps to hardware. If your browser is your playback source and you intend to listen to it through bluetooth, then your audio processing pipeline looks roughly like this:

![How sound gets from a browser to AirPods](bt-diag.svg)

Both `coreaudiod` and `bluetoothd` don't really fit our problem here. In theory, a borked `bluetoothd` would impair AirPods visibility and manual connection, while `coreaudiod` problems would mostly mean bad or missing audio output. So `audioaccessoryd` caught my attention. It's essentially the control plane for intelligent audio accessories, so smart routing could be implemented there.

Its logs revealed that the daemon knows when I start the playback pretty damn well:
```
18:52:49.862 audioaccessoryd  AudioStateChanged: Added audio session app org.mozilla.firefoxdeveloperedition NULL -> 301
18:52:49.862 audioaccessoryd  Updating local audio category 100 -> 301
```
100 here is a status code for "nothing playing", 301 goes for "media". And then it did nothing about it: in almost 2 minutes of music it never once checked whether to connect.

What about that random delayed switch? Here is how it looked when I managed to reproduce it playing music in Safari:
```
19:05:55.710  Updating local audio category 201 -> 301 app WebKit
              ...5 seconds of nothing...
19:06:01.030  Wx Device found/updated: BDA CC:22:…, RSSI -43, Ch 39
19:06:01.131  Evaluator: connect start: <AirPods address>
```
`Wx` seems to be Apple's internal name for its headphones, and that line is a small [status message](https://github.com/furiousMAC/continuity/blob/master/messages/proximity_pairing.md) AirPods broadcast over bluetooth, the same kind that lets an iPhone show the battery popup when you open the case up close. My Mac happened to hear one while music was playing, and ~100 ms later it started connecting. Just a lucky coincidence.

## Looking inside the daemon
This is clearly not the whole picture, this design can't just work on luck. So the only way was to look inside `audioaccessoryd` for what else can trigger that check and how it reacts to audio playback start.

The decision was to reverse-engineer the daemon's binary. Of course I did use agents for that. Nevertheless the RE chain was pretty straightforward: these services are written in Objective-C, which resolves methods by name at runtime, so the names are still in the binary and dumping them was the first thing to do. Then we grepped the method name table for `evaluat`, as we've seen `Evaluator` in the log lines above when the switch did happen:
```
0x100041B08  -[BTSmartRoutingDaemon _evaluatorRun]
0x100040794  -[BTSmartRoutingDaemon _evaluateNearbyDevice]
```
This does look relevant. Here the agent did some call names restoration and xref calculation and found that these 2 methods have only one caller:
```
0x10004027C  -[BTSmartRoutingDaemon _update]
```
Some code calls `_update` directly, but the interesting part goes through `_evaluatorCoalescer`, a small timer which groups events and is started with a call to `trigger`. Among the callers of `trigger` were:
```
_wxDeviceFound:             <- AirPods broadcast (random switches)
_nearbyInfoActivityChanged  <- activity level changed?
```
And what wasn't there is the code which runs when playback starts. It writes down that 301 and that's it. **Pressing play never makes the Mac look for AirPods.**

So there is some magical activity monitoring. Going up the call tree, one of the callers of `_nearbyInfoActivityChanged` was:
```
_activityMonitorEnsureStarted:
...
0x10004E12C  "com.apple.sharing.activity-level-changed"
0x10004E138  -> _notify_register_dispatch      ; subscribe to it
0x10004E148  -> _notify_get_state              ; read its current number
0x10004E158  -> _nearbyInfoActivityChanged     ; handle the change
```
Here we see a subscription to a Darwin notification named `com.apple.sharing.activity-level-changed`. So this daemon doesn't measure my activity, someone else does. Darwin notifications are system-wide public, so we can actually read it without root:
```
$ notifyutil -g com.apple.sharing.activity-level-changed
com.apple.sharing.activity-level-changed 1
```
Value of 1 doesn't tell a lot, also you might think it's a boolean. Here it was easy to check in the handler code:
```
_nearbyInfoActivityChanged:
0x10005411C  ldrb w8, [x19, #0x40]    ; load the activity level
0x100054120  cmp  w8, #0x9            ; 9 or less? check 3 and 7 below
0x100054128  cmp  w8, #0xa            ; 10?
0x100054130  cmp  w8, #0xb            ; 11?
0x100054138  cmp  w8, #0xe            ; 14?
             ...
0x1000541A8  cmp  w8, #0x3            ; 3?
0x1000541B0  cmp  w8, #0x7            ; 7?
```
So it's a list of states. Apple devices also broadcast this level to each other, and researchers have [already decoded it](https://github.com/furiousMAC/continuity/blob/master/messages/nearby_info.md): 3 is an idle user, 7 is screen on, 11 is recent user interaction, 14 is a call. And 1 is "Activity Reporting Disabled", while I was sitting there actively using my Mac.

## The culprit
Given the `.sharing.` part of the name it naturally led to the `sharingd` daemon as the first suspect. It is known as an 'AirDrop and Handoff daemon', so this kind of fits. Same trick with the method name table, and a good candidate was:
```
0x100196CE0  -[SDNearbyAgent _activityMonitorCurrentLevelAndNeedsPoll:recentUserActivity:]
```
And one of the first things it does:
```
0x100196D28  bl   multipleUsersLoggedIn
0x100196D2C  tbz  w0, #0, 0x100196D40   ; only one user? carry on
0x100196D38  mov  w24, #0x1             ; otherwise: level is 1
```

This was my case. I had a second account set up for some testing running in the background, because I never bothered to log out of it. With two users logged in `sharingd` always says 1, and as the level never changes, it never triggers a check. Pressing play doesn't trigger one either. All that's left is my Mac overhearing the AirPods at the right moment.

Here is the same diagram again with the part I was missing in red. Dashed lines are signals that don't start a check:

![The full picture, with login records and sharingd](bt-diag-full.svg)

I logged the second account out, but the number was still 1. Probably my own fault: earlier we had killed that session forcefully, and it left a stale login record behind. After a reboot the problem vanished fully, and `notifyutil` started reporting higher levels of activity:
```
$ notifyutil -g com.apple.sharing.activity-level-changed
com.apple.sharing.activity-level-changed 11
```
Seeing the logs only further confirmed it works now:
```
19:15:58.733 sharingd         Activity level changed 0 (Unknown) -> 11 (User)
19:15:58.736 audioaccessoryd  audio routing score has changed 1 (Idle) -> 7 (Max)
19:16:18.150 audioaccessoryd  Evaluator: connect start: <AirPods address>
```
And nothing was even playing. AirPods now stay connected to the MacBook in the background, so when I press play the switch is seamless again.

To be sure it wasn't just the reboot that helped, I logged into the second account again, switched back, and then logged it out properly. `sharingd` said everything by itself:
```
02:03:47.652 sharingd  Multiple users logged in changed: yes
02:03:47.652 sharingd  Activity level changed 7 (Screen) -> 1 (Disabled)
02:04:21.886 sharingd  Multiple users logged in changed: no
02:04:21.886 sharingd  Activity level changed 1 (Disabled) -> 11 (User)
```
So no reboot is needed after a normal logout. And Apple itself calls level 1 "Disabled".

This also explains why my reboots never helped: after each one I logged into that second account almost immediately, bringing the bug back myself. Who could know?

## What I don't know
- Was it a deliberate decision by Apple or not. Seems like yes, but only they know why.

Tested on one MacBook Pro M4 Pro with macOS 26.7.5.
