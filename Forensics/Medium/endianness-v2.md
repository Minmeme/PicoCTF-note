# endianness-v2
link : `https://play.picoctf.org/practice/challenge/415?category=4&difficulty=2&page=1`


## slove
```
└─$  exiftool challengefile 
ExifTool Version Number         : 13.25
File Name                       : challengefile
Directory                       : .
File Size                       : 3.4 kB
File Modification Date/Time     : 2024:02:07 12:54:09-05:00
File Access Date/Time           : 2025:07:27 23:15:03-04:00
File Inode Change Date/Time     : 2025:07:27 23:15:00-04:00
File Permissions                : -rw-rw-r--
Warning                         : Processing JPEG-like data after unknown 1-byte header

```
```
└─$ xxd challengefile | head  
00000000: e0ff d8ff 464a 1000 0100 4649 0100 0001  ....FJ....FI....
00000010: 0000 0100 4300 dbff 0606 0800 0805 0607  ....C...........
00000020: 0907 0707 0c0a 0809 0b0c 0d14 1219 0c0b  ................
00000030: 1d14 0f13 1d1e 1f1a 201c 1c1a 2027 2e24  ........ ... '.$
00000040: 1c23 2c22 2937 281c 3431 302c 271f 3434  .#,")7(.410,'.44
00000050: 3238 3d39 3433 2e3c 00db ff32 0909 0143  28=943.<...2...C
00000060: 0c0b 0c09 180d 0d18 211c 2132 3232 3232  ........!.!22222
00000070: 3232 3232 3232 3232 3232 3232 3232 3232  2222222222222222
00000080: 3232 3232 3232 3232 3232 3232 3232 3232  2222222222222222
00000090: 3232 3232 3232 3232 3232 3232 c0ff 3232  222222222222..22
```


```
 hexdump -v -e '1/4 "%08x"' -e '"\n"' challengefile | xxd -r -p > output_file.jpg
```
