# DISKO 3
link : `https://play.picoctf.org/practice/challenge/507?category=4&difficulty=2&page=1`

## Descripition
Can you find the flag in this disk image? This time, its not as plain as you think it is! 
Download the disk image here.

## Hists
  1.How will you search and extract files in a partition?

## slove
use file for check file type
```
└─$ file disko-3.dd 
disko-3.dd: DOS/MBR boot sector, code offset 0x58+2, OEM-ID "mkfs.fat", Media descriptor 0xf8, sectors/track 32, heads 8, sectors 204800 (volumes > 32 MB), FAT (32 bit), sectors/FAT 1576, serial number 0x49838d0b, unlabeled
```
use fls for check directories within a disk image. and 'grep' for fing flag
```
└─$ fls -r -p disko-3.dd | grep flag
r/r 522628:     log/flag.gz
```
use icat for get file in disko-3
```
icat disko-3.dd 522628 > flag.gz  
```
cat it!!
```
 cat flag            
Here is your flag
picoCTF{n3v3r_z1p_2_h1d3_26d4f233}
```
