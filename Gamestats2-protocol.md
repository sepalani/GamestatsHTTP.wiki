# Gamestats2
Reverse engineering based on Mario Strikers Charged Football dumps and debug messages.

## DWC_RnkPutScoreAsync
```C
DWC_RnkPutScoreAsync(uint32_t category, uint32_t region, uint32_t score, void* data, uint32_t len)
// category: 0, 1, 2, ...
// region: 1, 2, 4
// score: user score
// data: user data
// len: data length (0x80)
```
```HTTP
GET /mschargedwii/web/client/put2.asp?pid=355776439 HTTP/1.1
Host: gamestats2.gs.nintendowifi.net
User-Agent: GameSpyHTTP/1.0
Connection: close

HTTP/1.1 200 OK
Date: Sun, 18 May 2014 11:44:50 GMT
Server: Microsoft-IIS/6.0
p3p: CP='NOI ADMa OUR STP'
cluster-server: gstprdweb13.las1.colo.ignops.com
X-Powered-By: ASP.NET
Content-Length: 32
Content-Type: text/html
Set-Cookie: ASPSESSIONIDCATBCDCD=PHKJJNEAEICIGKFNNMFMECDD; path=/
Cache-control: private

yTeitsg1L1AD5u8bmx5T8VpS9QK7vNGX

GET /mschargedwii/web/client/put2.asp?pid=355776439&hash=a991ad96336e6ebcbdef5676f140a300a2a7b5de&data=QttED7e3NBWQAAAABAAAAAIAAAAQAAAAgAAAABIFB94AAAABAAAAAgACAHMAZQBiAAD_Vf3I-8MAqv9V_cj746hWAHMAZQBiAAAAAAAAAAAAAAAAAAB_UYB2N3fCXLmQIAxmAAGWCKIIjAhANEiYjTCKAIolBQAAAAAAAAAAAAAAAAAAAAAAAAAAlveDTEEndGCCEhX5wMekPim2 HTTP/1.1
Host: gamestats2.gs.nintendowifi.net
User-Agent: GameSpyHTTP/1.0
Connection: close

HTTP/1.1 200 OK
Date: Sun, 18 May 2014 11:44:51 GMT
Server: Microsoft-IIS/6.0
p3p: CP='NOI ADMa OUR STP'
cluster-server: gstprdweb15.las1.colo.ignops.com
X-Powered-By: ASP.NET
Content-Length: 44
Content-Type: text/html
Set-Cookie: ASPSESSIONIDSASRSATD=PIJLNNEAAAOKNLBLLBDAGGMP; path=/
Cache-control: private

done15a5ff3d835a9e893af615959c78552ac0f02909
```
```C
// Data base64 urlsafe decoded
00000000  42 db 44 0f b7 b7 34 15  90 00 00 00 04 00 00 00  |B.D...4.........|
00000010  02 00 00 00 10 00 00 00  80 00 00 00 12 05 07 de  |................|
00000020  00 00 00 01 00 00 00 02  00 02 00 73 00 65 00 62  |...........s.e.b|
00000030  00 00 ff 55 fd c8 fb c3  00 aa ff 55 fd c8 fb e3  |...U.......U....|
00000040  a8 56 00 73 00 65 00 62  00 00 00 00 00 00 00 00  |.V.s.e.b........|
00000050  00 00 00 00 00 00 7f 51  80 76 37 77 c2 5c b9 90  |.......Q.v7w.\..|
00000060  20 0c 66 00 01 96 08 a2  08 8c 08 40 34 48 98 8d  | .f........@4H..|
00000070  30 8a 00 8a 25 05 00 00  00 00 00 00 00 00 00 00  |0...%...........|
00000080  00 00 00 00 00 00 00 00  00 00 96 f7 83 4c 41 27  |.............LA'|
00000090  74 60 82 12 15 f9 c0 c7  a4 3e 29 b6              |t`.......>).|
0000009c
```
```C
// Data base64 urlsafe decoded (earlier ones)
00000000  42 db 44 5e b7 b7 34 15  90 00 00 00 04 00 00 00  |B.D^..4.........|
00000010  00 00 00 00 00 00 00 00  80 00 00 00 12 05 07 de  |................|
00000020  00 00 00 00 00 00 00 01  00 02 00 73 00 65 00 62  |...........s.e.b|
00000030  00 00 ff 55 fd c8 fb c3  00 aa ff 55 fd c8 fb e3  |...U.......U....|
00000040  a8 56 00 73 00 65 00 62  00 00 00 00 00 00 00 00  |.V.s.e.b........|
00000050  00 00 00 00 00 00 7f 51  80 76 37 77 c2 5c b9 90  |.......Q.v7w.\..|
00000060  20 0c 66 00 01 96 08 a2  08 8c 08 40 34 48 98 8d  | .f........@4H..|
00000070  30 8a 00 8a 25 05 00 00  00 00 00 00 00 00 00 00  |0...%...........|
00000080  00 00 00 00 00 00 00 00  00 00 96 f7 3e a1 1f 8a  |............>...|
00000090  7f 95 91 dd b9 97 0e 6b  ae 21 2c 0a              |.......k.!,.|
0000009c

00000000  42 db 44 5f b7 b7 34 15  90 00 00 00 04 00 00 00  |B.D_..4.........|
00000010  01 00 00 00 00 00 00 00  80 00 00 00 12 05 07 de  |................|
00000020  00 00 00 00 00 00 00 01  00 02 00 73 00 65 00 62  |...........s.e.b|
00000030  00 00 ff 55 fd c8 fb c3  00 aa ff 55 fd c8 fb e3  |...U.......U....|
00000040  a8 56 00 73 00 65 00 62  00 00 00 00 00 00 00 00  |.V.s.e.b........|
00000050  00 00 00 00 00 00 7f 51  80 76 37 77 c2 5c b9 90  |.......Q.v7w.\..|
00000060  20 0c 66 00 01 96 08 a2  08 8c 08 40 34 48 98 8d  | .f........@4H..|
00000070  30 8a 00 8a 25 05 00 00  00 00 00 00 00 00 00 00  |0...%...........|
00000080  00 00 00 00 00 00 00 00  00 00 96 f7 3e a1 1f 8a  |............>...|
00000090  7f 95 91 dd b9 97 0e 6b  ae 21 2c 0a              |.......k.!,.|
0000009c

00000000  42 db 44 58 b7 b7 34 15  90 00 00 00 04 00 00 00  |B.DX..4.........|
00000010  02 00 00 00 00 00 00 00  80 00 00 00 12 05 07 de  |................|
00000020  00 00 00 00 00 00 00 01  00 02 00 73 00 65 00 62  |...........s.e.b|
00000030  00 00 ff 55 fd c8 fb c3  00 aa ff 55 fd c8 fb e3  |...U.......U....|
00000040  a8 56 00 73 00 65 00 62  00 00 00 00 00 00 00 00  |.V.s.e.b........|
00000050  00 00 00 00 00 00 7f 51  80 76 37 77 c2 5c b9 90  |.......Q.v7w.\..|
00000060  20 0c 66 00 01 96 08 a2  08 8c 08 40 34 48 98 8d  | .f........@4H..|
00000070  30 8a 00 8a 25 05 00 00  00 00 00 00 00 00 00 00  |0...%...........|
00000080  00 00 00 00 00 00 00 00  00 00 96 f7 3e a1 1f 8a  |............>...|
00000090  7f 95 91 dd b9 97 0e 6b  ae 21 2c 0a              |.......k.!,.|
0000009c
```
```C
// Data Structure
struct put2_data
{
  uint32_le checksum;
  uint32_le pid;
  uint32_le packet_len;
  uint32_le region;
  uint32_le category;
  uint32_le score;
  uint32_le data_len;
  uint8_t data[0];
};
```