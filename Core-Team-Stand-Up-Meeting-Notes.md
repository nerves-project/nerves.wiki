This page is for capturing notes about what was discussed in our core team stand-up meetings, in reverse-chronological order.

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