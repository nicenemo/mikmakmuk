# 18. Nachtgespenst tests on mik: group access for SSH, test programs, and desk runs

Date: 2026-11-29

## Status

Proposed (prepared by Claude Code for the owner to review and commit; nothing has been run).

## Context

The Nachtgespenst branch (ADR 0017) makes mik the build, flash and test machine of the macro pad. Two findings of 2026-11-29:

* `SerialTest` could not read `/dev/input/event3`. The rule `72-nachtgespenst-input.rules` used `TAG+="uaccess"`, which
  gives an ACL only to the user who is
  **logged in at the seat**. The work on mik is done over SSH in tmux and seat0 holds only the login screen, so the ACL
  never appears (`loginctl`, 2026-11-29).
* The presentation clicker is to be tested against Okular, LibreOffice (both toolkits), Calligra Stage and web slides,
  on a headless KWin (`kwin_wayland --virtual`, KDE's own compositor; no X11 rig: the owner uses KDE on Wayland) and
  finally on the real
  Plasma desktop, where the screen lock and the sleep get in the way.

## Decision

* The rule opens the board's input nodes to the group `ngboard` (mode 0660) as well, next to `uaccess`; setup creates
  the group and adds `target_user` to it (a new login
  is needed). Only the board's nodes are opened (the match is the HID device `000[35]:1209:0001.*`), not every keyboard
  of the machine, which is why the group is not `input`.
* Setup installs the programs of `nachtgespenst_desktop_test_packages` (KWin and the Wayland protocol tools for a
  headless KDE session, Okular, LibreOffice, Calligra, Spectacle, geckodriver, Chromium) and records
  them with the other packages, so teardown removes what setup installed. `kdotool` is AUR and only reported.
* `nachtgespenst-desk-setup.yml` switches the screen lock, the screen blanking and the automatic suspend of the owner's
  Plasma session off, and
  `nachtgespenst-desk-teardown.yml` removes the keys again. It is **not** imported by `setup.yml`, because it changes
  the owner's desktop settings; its teardown is imported
  by `teardown.yml`. Claude Code, started from a terminal at the desktop, does the same itself at the start of a desk
  run and restores the values at the end.
* A polkit rule (`templates/50-nachtgespenst-inhibit.rules.j2`) lets `target_user` take blocking inhibitor locks for
  sleep and idle from an SSH session (without it logind answers "requires interactive authentication", checked
  2026-11-29), so Claude Code wraps a test run in `systemd-inhibit --what=sleep:idle` and mik neither suspends nor idles
  while it runs; the lock goes away with the command, no setting is changed. The virtual KWin of a test run has no
  screen lock of its own and gets a private `XDG_CONFIG_HOME` with `Autolock=false`, so the owner's settings are not
  touched.
* Only mik: the plays run for the group `nachtgespenst`; mak and muk have no desktop environment and are not members.

## Consequences

* `kos` (the laptop at the desk) keeps the plain `uaccess` rule; the two copies of the rule now differ on purpose.
* The packages are large (LibreOffice, Calligra): the first setup takes a while and disk space on mik.
* A member of `ngboard` can read the key events of the board, also those typed on it: acceptable on a machine of one
  user, and the reason for a group of its own.
