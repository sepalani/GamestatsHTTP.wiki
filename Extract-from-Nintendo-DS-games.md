# Prerequisites
A tool that can extract Nintendo DS game filesystem:
 - [Tinke](https://github.com/pleonex/tinke) or [CrystalTile2](https://gbatemp.net/threads/crystaltile2-2008-02-28.80133/)

# How-to
Most of the time, the GamestatsHTTP secret is located in the **arm9.bin** file. This file can be extracted using the tools mentioned above. Extracting the whole filesystem might be necessary if the GamestatsHTTP secret is stored somewhere else.

Then, follow the "[Extract from file](https://github.com/sepalani/GamestatsHTTPList/wiki/Extract-from-File)" guide to extract the secret.