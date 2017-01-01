# Prerequisites
A tool that can extract Nintendo Wii game filesystem:
 - [Dolphin Emulator](https://dolphin-emu.org/) or [Wiimm's ISO Tools](http://wit.wiimm.de/wit/) or [WiiScrubber](https://wiki.gbatemp.net/wiki/WiiScrubber)

# How-to
Most of the time, the GamestatsHTTP secret is located in the **main.dol** file. This file can be extracted using the tools mentioned above. Extracting the whole filesystem might be necessary if the GamestatsHTTP secret is stored somewhere else.

Then, follow the "[Extract from file](https://github.com/sepalani/GamestatsHTTPList/wiki/Extract-from-File)" guide to extract the secret.