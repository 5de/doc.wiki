# Kickoff

5DE is a project to develop new desktop environment for Linux.

## What is desktop environment?

Desktop environment is a software for desktop (laptop) system that provides a
graphical interface to run multiple graphical applications, let them interact
and to manipulate various computer hardware.

Window manager is a subset of desktop environment, providing only application
multiplexing and not bothering with hardware control.

### Why new desktop environment?

There are many desktop environments and window managers for Linux, however none
of them seem to hit all the qualities mentioned below as goals:
- some compromise ergonomics or speed trying to be user-friendly or glitzy,
- some do not provide hardware manipulation component,
- some limit their hardware compatibility list due to political reasons,
- some are X11-only.

### Goals

The resulting qualities will be pursued actively:
- Support for wide variety of applications written for Wayland and X11. This
  includes both free and proprietary applications.
- Speed. 5DE takes its name from the goal to render any input from user within 5
  milliseconds from input event dispatch to flip, sans application time.
- Ergonomics. 5DE strives to put as little cognitive load on the user busy
  working on their tasks as possible.
- Support for wide variety of desktop/laptop hardware. This includes hardware
  with both free and proprietary drivers and firmware.
- Efficiency. Desktop environment is not useful _in itself_, its only reason for
  existence is to run applications. Therefore it should not be taking enormous
  amounts of computing resources. This goal is in tension with speed, and the
  balace will be found empirically.
- Freeness. The resulting software will be licensed under free software license.

### Indifferents

The following qualities are not going to be actively pursued. There is nothing
wrong with them _per se_, but in a conflict between goals and these qualities
goals win.

- Newbie-friendliness.
- Portability.
- Non-desktop usage.

## Project

- 5DE project is an open project inviting contributors.
- 5DE project is not political: its goal is to produce working software, not to
  achieve a political goal, implicit or explicit.
