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
 hexdump -v -e '1/4 "%08x"' -e '"\n"' challengefile | xxd -r -p > output_file.jpg
```
