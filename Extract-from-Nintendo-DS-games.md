# Prerequisites
A tool that can extract Nintendo DS game filesystem:
 - [Tinke](https://github.com/pleonex/tinke) or [CrystalTile2](https://gbatemp.net/threads/crystaltile2-2008-02-28.80133/)

A tool that can decompress LZ11 files:
 - [Nintendo DS/GBA Compressors](https://gbatemp.net/threads/nintendo-ds-gba-compressors.313278/)

# How-to
Most of the time, the GamestatsHTTP secret is located in the **arm9.bin** file. If the first byte of the file in hexadecimal is 0x11, it means it's LZ11 compressed and has to be decompressed. This file can be extracted using the tools mentioned above. Extracting the whole filesystem might be necessary if the GamestatsHTTP secret is stored somewhere else.

Then, follow the "[Extract from file](https://github.com/sepalani/GamestatsHTTPList/wiki/Extract-from-File)" guide to extract the secret.