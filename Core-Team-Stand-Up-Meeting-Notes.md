This page is for capturing notes about what was discussed in our core team stand-up meetings, in reverse-chronological order.

# 2017-11-17

Frank:
* Looking at conman as an alternative to nerves_network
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