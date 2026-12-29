---
title: 'Back To Coding'
pubDate: 2026-04-19
description: 'Noting down my thoughts when setting up my Dev Environment'
tags: ["blogging", "learning in public"]
layout: ../../layout/BlogPost.astro
---
# Setting Up My Dev Workspace
I wanted to get back to writing code as a hobby and building projects. It's been 4 years or so since I last did that.
Coincidentally, that's about the same time frame when I started working professionally as a software engineer.
So today being a Sunday, I thought it would be a good time to pick up a new course and try to code something.
The journey, has been interesting to say the least.

<br/>

## What do I do?
Firstly, figuring out what I want to work on. Yes, I could have picked up a project and worked on it, but I wanted to build a specific skill. So, I picked AI. Because it's interesting and employable (at least that's what the public says).

I'll document the steps I took to get there.

<br/>

## Linux Desktop Setup
I've moved to a Linux desktop setup long ago. However, it was after I was actively coding on my personal computer. Hence, I didn't really have a great dev setup. I didn't even have enough space on my filesystem.

It used to be easy to find a tree view of files on Windows, with some third party software.
I didn't want to install something new, but make use of the CLI, so I used du and cleared up some space. Interesting to learn how to list the space of hidden files `* ./*`.

I already have VS Code for a code editor, and now I need an AI agent on my desktop. It's not a very powerfull system, so I can't run large models. Given that, I would prefer to try out the cloud models first and then the local ones. Did a bit of research, and looks like OpenCode is a good one. I'm not sure how safe any of these things are, but looks like OpenCode is a bit of a popular one.

I would have used Claude Desktop, but that's not there on Linux for some reason.

### Side Rant Pt. 1
I tried to find out some good models to use for AI enabled development, and stumbled across [models.dev](https://models.dev), but ... why is it so slow ? 
Okay, taking a look, it seems like the performance is really bad. Lighthouse scores it at 38 , and doesn't even score the accessability. It just shows a big red warning mark. That doesn't sound good, does it?

<br/>

## OpenCode
There were three ways to use this thing apparently. Through the terminal, desktop application, and through an IDE.
The IDE part is just like another terminal though, so not too much difference.

Not too hard to set it up, it uses a free model by default. Big Pickle is the name. Not bad.

It's quite good actually. I can write code in plan & build mode. I can create agents through the guided setting.
Now I need to explore skills, tools, and MCPs to see how those features work.

This is the first time I'm using a CLI based AI coding tool, and it seems as good as the VS Code based Copilot.
The only thing is that reviews are a bit more challenging. But I would have like to review from git diffs in any case.

<br/>

## Containers
These coding harnesses ask for access to make edits, read files etc. which you need to review and accept.
Doing it manually is a bit time consuming, but not doing it is a mega-risk I would never take. No robots running wild in laptop.

Thus I decided to try out running the coding harness in a container. Is it bulletproof ? Idk, maybe not. Is it safer? I would like to think so. Maybe I should do some research on this.

Podman seems to be the way to go nowadays, rootless container runtime, no daemons. I would have thought there would be more options, but seems like podman & docker are still the main contenders for personal desktop container runtimes.

Installing podman was fairly easy, and so was setting up a custom cache location. Actually, I used Mistral to figure out how to do that, guess I'm getting lazy to read the docs? :( I hope not.

Pulling the opencode image was slightly trickier. I've used docker before, and didn't have to authenticate before pulling images.
However, opencode hosts their images on github container registry, ghcr.io, and that needs auth for some reason.

Authenticating yourself via podman was an interesting point. I would never type my github password in the terminal, but that's what most blogs seemed to be suggesting. Until, I came across this wonderful post : `https://documentation.breadnet.co.uk/kb/podman/authenticate-podman-to-ghcr/#doing-it-our-selves` which said that you can just get your token, encode it and paste it in the auth file. Awesome! That person is a security engineer too, so makes sense that they suggested a simple & safe option.
Their website looks neat & clean too. I like it. This is the kind of high quality content I love the internet for. Not blogs written by AI, ugh.

Anyhoo, now that worked, and I got the image on my system, let's see what's going to break when I try to run it.

Quite a few things can break actually. Listing them:
* I need to connect to the api providers again and again. So I tried copying the api keys file into the image when building
* But it seems that I can't provide absolute paths when building images, I can't even provide symlinks, it has to be a file in that folder. Maybe there's a way around this
* Adding bind mounts during every run. This is a bit of a pain, maybe I should make a bash alias, but would've liked it to be a config file. Like there is a config file approach, through podman compose, but when I start podman compose, it says it needs docker compose also to be installed. Whaat? Why would you do that.
* Volumes are cool and all, but I'd like to be able to access files outside the container too. Guess it's aliases for now.

<br/>

## Update on harness
In the end, I switched to [pi](https://pi.dev) as it has fewer moving parts (including 3rd party dependencies, given the increase in cyber attacks),
is easier to understand, and I liked the idea they have that it's meant to be hackable.
It works very well in a container setup and I've used it for a few projects now.

<br/>

## Choosing a model
I don't use coding tools every day, but rather use them sporadically for a few deep coding / research sessions once in a while.
Considering that, and also considering that I like to use a harness of my choice, the Claude Pro plan wasn't very appealing.
I'll stick to OpenRouter for now. It's just that their credit card overhead charges are a bit too much.

The models I'm comparing are deepseek v4.1 flash compared to sonnet5.6, neon4, and sol6.2, given that it's december 2026 right now.
I've tried out Mistral models before, and wasn't impressed by the intelligence factor. Kimi K3 was good, and was a daily driver for some time, but these models seem much better now.

Comparing against benchmarks, I found these to be the best as of December 2026:
* 6.1 Terra for low-intelligence tasks
* 6.2 Sol for mid-to-high intelligence tasks
* Opus 5.6 for high intelligence tasks

I did consider the reasoning effort and costs as well, and the Pareto was plotted according to that.

I use Google Helium with high effort regularly, but looks like it's not that cheap. Sol 6.2 delivers more value per cost.
Helium is much smarter than I imagined though, and it's got a generous free tier by Google.

OpenRouter provides a batch mode with 50% cost pricing, but the SLA is 24 hours, so it's not feasible for daily tasks.
The p90 was 1 hour, but even that isn't feasible for interactive chatting. Could be good for bigger tasks though.