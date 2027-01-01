---
date: "2020-08-25T00:00:00Z"
title: Huion HS64 Drivers
description: I try to fix device drivers that weren't broken on Linux
tags:
  - Huion
  - Tech
  - Linux
---

Due to the ongoing COVID-19 pandemic, I found myself with so much free time that I decided to try a new
hobby: drawing. I don't plan to take it seriously. I just wanted to scribble whenever I had nothing
better to do.

So I decided to borrow a pen tablet from a friend who had a Wacom. It was a pretty neat device.
I just plugged it in and everything worked out of the box. I even managed to play a bit of osu! with it.

I returned it after two or three weeks and decided to buy one. I did some research and found that Huion tablets
were cheaper. Since I wasn't planning to take drawing seriously, I chose their HS64 model.

When it arrived, the tablet wasn't plug-and-play, but installing the [DIGImend](https://github.com/DIGImend/digimend-kernel-drivers) drivers fixed that. At least partially.

Two things didn't work:

- The Wacom tools didn't recognize the device, so things like configuring the active area weren't possible (at least not in a simple way).
- Even though I could use the pen and its buttons, the 4 buttons present on the tablet weren't recognized.

That's when I remembered this [video](https://www.youtube.com/watch?v=juGNPLdjLH4) with a little tip on how to get started with kernel hacking by developing drivers. I had an idea!

Of course, the next thing I did was clone the DIGImend repository and try to understand it.

My journey wouldn't last long, though.

The project's README was so useful that I was able to solve all my problems just by reading it.
It explains how to configure Xorg to use the Wacom input driver. Once I did that, I could use the Wacom tools and the tablet buttons started working.

It turned out the [AUR package](https://aur.archlinux.org/packages/digimend-kernel-drivers-dkms-git/) I was using left that configuration step out. So, instead of getting my hands dirty with driver code, I settled for writing a [new package](https://aur.archlinux.org/packages/digimend-drivers-git-dkms/).

Next time, maybe I'll be lucky enough to get a device with a broken driver...
