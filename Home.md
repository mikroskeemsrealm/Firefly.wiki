# MikroCord

## Why?

A personal fork for experimentation and squeezing out the maximum from BungeeCord.

This project tracks BungeeCord, Waterfall (as a base) and Velocity for improvements.

## Current features (may be incomplete)

- Uses Gradle to simplify build process and speed up build time
- Removes weird modules concept - they already behave like plugins, so what's the point?
- Adds a way for getting & setting configuration adapters (Upstream: https://github.com/PaperMC/Waterfall/issues/364)
- Plugins update folder support (behaves like Bukkit's plugin manager)
- Adds missing permission nodes for few built in commands (like /bungee)
- Adds /grestart command (behaves like Spigot's /restart)
- Generates event handler invokers using ASM (faster than using reflection. Similar to what Paper does)
- Adds `Event#callEvent()` (borrowed from Paper project)
- Wraps localization into ConfigurationAdapter
- Adds KyoriPowered/text API support
- Configurable command logging
- Various logging configuration knobs
    - Disable logging query session errors
    - Trim packet decode error stack trace size
    - Disable logging packet decode errors
- Blackhole query spammers
- Velocity's modern forwarding implementation (1.13+)
- TCP Fast Open support
- Netty event loop group API (can be used in plugins utilizing Netty for deduplicating event loop group implementation picking)
- '*' permission support (grants all permissions if group has said permission applied)
- Adds /gplugins command
- Speeds up shutdown (by removing arbitrary delays)
- Attempts to save memory on scoreboard teams (by mapping certain strings into enum values)
- Uses [zlib-ng](https://github.com/zlib-ng/zlib-ng)
- Adds Prometheus metrics
- Adds better empty packet handling (disallows an empty packet from client side, vanilla does not do this.)
- Adds server specific IP/profile forwarding support
- Improved keep alive packet mechanism
- Various micro optimizations
- Various hardening against malicious clients
- Removed (in progress) unneeded ByteBuf copies
- Simplified (and thus faster) code (in progress)