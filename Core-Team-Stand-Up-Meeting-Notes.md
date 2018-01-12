This page is for capturing notes about what was discussed in our core team stand-up meetings, in reverse-chronological order.

# 2018-01-12

## Frank Hunleth & Justin Schneck
* Working to put out new system and toolchain releases primarily for:
  * Easier support for reverting back to old images (not as big a deal as expected)
  * Fix the bug where if you download the artifacts and they stop mid-way, to try again instead of getting stuck
  * Running into issues with changing functionality in the `nerves_bootstrap` archive, and trying to decide the best path forward

## Connor Rigby
* Wrote some blog posts and answered a lot of questions in Slack ❤️ 

## Greg Mefford
* Nearly ready to release a new version of `nerves_neopixel`, which is backwards-incompatible but has support for a lot of new features for drawing on a matrix using a C port with a simple ASCII interface.

## Amos King
* Working on IPv6 support for Nerves at work
* Thinking a lot about testing in hardware

# 2017-12-15

## Frank Hunleth
* Working on hardware-in-the-loop test infrastructure this week
* Mostly working now, planning to wrap up the docs and publish a blog post
* Hardware testing and ability to revert failed firmware

## Justin Schneck
* Hardware test uses Bootloader to detect test firmware failures and revert without bricking the device
* On every commit to a system, it will post back the test results to the GitHub commit
* Need to clean some things up still with how the new firmwares get downloaded and tested
* Working on getting WebEngine things working for Kiosk systems
* Have a way for a system to have a preferred platform to build under because WebEngine has some path-length issues.
* Motion to rename `Bootloader` to `Shoehorn - get your boot on` - everyone agrees. 😄 

## Greg Mefford
* Focused on training materials for Lone Star
* Fixing some rough edges based on going through some training exercises (e.g. the Nerves System Shell docs)
* Thinking about making Docker the standard for Nerves System Shell both Linux and non-Linux hosts

## Jeff Smith
* Mostly real work stuff on Le Tote's Kiosk system
* Working with `erlexec`, which is really nice for `Port` management
* Thinking about how to use it as a generic way to use this as a daemon-management system from within Nerves
* Working on some `picam` features (e.g. motion vectors)

# 2017-12-01

## Frank Hunleth
* SmartRent is going to sponsor the update/device management server work
* The specs are being defined, work will probably start in Jan
* Need to figure out if log-collection and crash reporting is part of the update server
* Working on an update letter to donors about recent Nerves work
* Looking forward to having hardware test lab set up for CI

## Tim Mecklem
* Looks like there is a path forward for `fwup` on Windows using WSL
* Planning on a blog post initially, maybe a mix-integrated solution following
* Will need to figure out the gadget serial/network integration with Windows

## Greg Mefford
* Updating the `nerves_neopixel` library for `rpi0` and RGBW support
* Identified and helped fix a few bugs with Justin Schneck with the Nerves plugin for Distillery
* Working on training materials for LoneStar (using `picam`)

## Connor Rigby
* Working on some checks for the Linux kernel configs
* Playing with firmware management server a little - seems like it won't be too hard on the back-end, mostly UI
* Chris Cote and Greg have volunteered to help with the front-end, suggest using Elm
* Tim Mecklem says that some Gaslighters have volunteered to help with front-end and design
* Keeping up with Amos King's `nerves_network` work

# 2017-11-17

Frank:
* Merged the WebEngine patches into nerves_system_br that aren't yet in a buildroot release itself
* Amos King is working with Schneider Electric to open-source some of their nerves_network stuff

Chris:
* `nerves_system_rpi` built-in wifi support
* mqtt firmware upgrades, starting document to capture requirements

Justin:
* Getting stuff updated for WebEngine (Chromium instead of ancient WebKit) on Kiosk systems for rpi3 and x86
* Still working with CircleCI internal issues preventing Nerves project configurations from building that are under the LeToteTeam organization
* Giving a talk at ElixirConf Mexico this week

Greg:
* Gave a talk at Elixir with Love conference, but it wasn't recorded.
* Talked to a few people at EWL who were interested in Nerves, and maybe one that had actually used it for a project.
* Planning on re-giving the talk at a local meetup, maybe in December, so we can record and share.
* Working on a few small random PRs to clean up issues.
* Starting to work on LoneStar ElixirConf training coming up with needs for `picam`.

Jeff:
* (mostly real work stuff on RFID)
* PSA: Le Tote has open-sourced a ThingMagic SDK for RFID in Nerves
* Working on `libudev` NIF for better low-level hardware notifications (https://github.com/electricshaman/udev)
* We should really look at using this for elixir_ale instead of using a Port for performance reasons

Connor:
* Helping people answer questions on the Slack channel
* (super busy with work stuff)
* Will reach out to Amos to help with `nerves_network` stuff

Tim:
* Not much progress with Windows support
* Working on the RFM69 library support
* Some issues where the Zero is slow unless you connect to the gadget serial first.
* Frank says this really shouldn't be a problem with `nbtty`.
* Tim will post more details and Connor will follow up about similar issues on BBGW.