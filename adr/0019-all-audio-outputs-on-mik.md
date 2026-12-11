# 19. Internal speaker and monitor audio at the same time on mik

Date: 2026-12-11

## Status

Proposed (prepared by Claude Code for the owner to review, run and commit).

## Context

mik has an AORUS FV43U on two DisplayPort connectors (DP-1 and DP-3, the latter presumably the USB-C option port). The
kernel sees audio on both (ELD valid, LPCM stereo). The built-in sound card, however, has one active profile, and the
default ALSA card profile set only has profiles with one output: analog **or** one DisplayPort. With the analog profile
active there is no monitor output to select in KDE.

## Decision

* A card profile set in `/etc/alsa-card-profile/mixer/profile-sets/` includes the default set and adds one profile with
  the analog output, both connected DisplayPort outputs and the analog input.
* WirePlumber rules in `/etc/wireplumber/wireplumber.conf.d/` select that set and prefer that profile, and name the two
  outputs "Monitor DP-1" and "Monitor DP-3". The default output stays the user's choice in KDE.
* `playbooks/audio-setup.yml` and `audio-teardown.yml`, for mik only.

The `pro-audio` profile also exposes all outputs, but without volume and port handling and with unreadable names.

## Consequences

* Speaker and monitor are both listed in KDE and can be switched per application.
* The mapping is tied to the connectors in use. A monitor moved to DP-2 needs `hdmi-stereo-extra2` in the profile.
