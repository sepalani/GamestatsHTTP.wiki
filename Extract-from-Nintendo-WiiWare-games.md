# Prerequisites
A tool that can extract Nintendo WiiWare game filesystem:
 - [ShowMiiWads](http://wiibrew.org/wiki/ShowMiiWads)

A tool that can decompress LZ11 files:
 - [Nintendo DS/GBA Compressors](https://gbatemp.net/threads/nintendo-ds-gba-compressors.313278/)

# How-to
Most of the time, the GamestatsHTTP secret is located in the **00000001.app** file. This file can be extracted using the tools mentioned above.

Extracting the whole filesystem might be necessary if the GamestatsHTTP secret is stored somewhere else.

If the first byte of the file in hexadecimal is 0x11, it means it's LZ11 compressed and has to be decompressed. If the first bytes are 0xFF 0xDE 0xFF 0xE7 0xFF 0xDE 0xFF 0xE7 0xFF 0xDE 0xFF 0xE7 0xFF 0xDE, it's BLZ compressed and need to be decompressed. To be sure that nothing is missing, trying all decompression algorithms from the tools mentioned above might be a good idea. Be careful though, it overwrites the original so a copy need to be created for each decompression tool.
Then, follow the "[Extract from file](https://github.com/sepalani/GamestatsHTTPList/wiki/Extract-from-File)" guide to extract the secret.