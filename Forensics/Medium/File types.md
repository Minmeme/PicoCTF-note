# File types
link : `https://play.picoctf.org/practice/challenge/268?category=4&difficulty=2&page=2`

## Description
This file was found among some files marked confidential 
but my pdf reader cannot read it, maybe yours can. You can download 
the file from here.

## Hist
 1.Remember that some file types can contain and nest other files

## slove
```
┌──(kali㉿kali)-[~/…/pico/forensics/medium/File-types]
└─$ ls
Flag.pdf
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/pico/forensics/medium/File-types]
└─$ file Flag.pdf 
Flag.pdf: shell archive text              
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/pico/forensics/medium/File-types]
└─$ cp Flag.pdf Flag1.sh        
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/pico/forensics/medium/File-types]
└─$ ls
Flag1.sh  Flag.pdf
```
```
┌──(kali㉿kali)-[~/…/pico/forensics/medium/File-types]
└─$ sudo chmod +x Flag1.sh 
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/pico/forensics/medium/File-types]
└─$ ./Flag1.sh 
x - created lock directory _sh00046.
x - extracting flag (text)
x - removed lock directory _sh00046.
```
got flag 
```
┌──(kali㉿kali)-[~/…/pico/forensics/medium/File-types]
└─$ ls
flag  Flag1.sh  Flag.pdf
```

```
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/pico/forensics/medium/File-types]
└─$ file flag                                       
flag: current ar archive
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/pico/forensics/medium/File-types]
└─$ binwalk flag          

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
100           0x64            bzip2 compressed data, block size = 900k

                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/pico/forensics/medium/File-types]
└─$ binwalk -e flag                                 

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
100           0x64            bzip2 compressed data, block size = 900k

                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/pico/forensics/medium/File-types]
└─$ ls
flag  Flag1.sh  _flag.extracted  Flag.pdf
```
```
┌──(kali㉿kali)-[~/…/forensics/medium/File-types/_flag.extracted]
└─$ ls
64
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/forensics/medium/File-types/_flag.extracted]
└─$ file 64           
64: gzip compressed data, was "flag", last modified: Thu Mar 16 01:40:15 2023, from Unix, original size modulo 2^32 328
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/forensics/medium/File-types/_flag.extracted]
└─$ binwalk -e 64                  

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             gzip compressed data, has original file name: "flag", from Unix, last modified: 2023-03-16 01:40:15

WARNING: One or more files failed to extract: either no utility was found or it's unimplemented

                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/forensics/medium/File-types/_flag.extracted]
└─$ ls
64  _64.extracted
```
```
┌──(kali㉿kali)-[~/…/forensics/medium/File-types/_flag.extracted]
└─$ cd _64.extracted  
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ ls
flag  flag.gz
```
```
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ file flag       
flag: lzip compressed data, version: 1
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ cp flag flag2.lzip    
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ ls
flag  flag2.lzip  flag.gz
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ lzip -d -k flag2.lzip          
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ ls                   
flag  flag2.lzip  flag2.lzip.out  flag.gz
```
```
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ cp flag2.lzip.out flag3.lz4      
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ lz4 -d flag3.lz4 flag4.out     
flag3.lz4                      : decoded 266 bytes                             
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ ls                        
flag  flag2.lzip  flag2.lzip.out  flag3.lz4  flag4.out  flag.gz

```

```
└─$ file flag4.out 
flag4.out: LZMA compressed data, non-streamed, size 255
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ ls
flag  flag2.lzip  flag2.lzip.out  flag3.lz4  flag4.out  flag.gz
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ lzma -d -k flag4.out      
lzma: flag4.out: Filename has an unknown suffix, skipping
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ mv flag4.out flag4.lzma   
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ lzma -d -k flag4.lzma  
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ ls                   
flag  flag2.lzip  flag2.lzip.out  flag3.lz4  flag4  flag4.lzma  flag.gz
```

```
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ file flag4 
flag4: lzop compressed data - version 1.040, LZO1X-1, os: Unix
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ cp flag4 flag5.lzop
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ lzop -d -k flag5.lzop -o flag6       
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ ls                            
flag  flag2.lzip  flag2.lzip.out  flag3.lz4  flag4  flag4.lzma  flag5.lzop  flag6  flag.gz
```

```
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ file flag6
flag6: lzip compressed data, version: 1
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ lzip -d -k flag6              
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ ls              
flag  flag2.lzip  flag2.lzip.out  flag3.lz4  flag4  flag4.lzma  flag5.lzop  flag6  flag6.out  flag.gz
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ file flag6.out 
flag6.out: XZ compressed data, checksum CRC64
```

```
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ cp flag6.out flag7.xz
                                                                                                                                                                                
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ xz -d -k flag7.xz   
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ ls
flag  flag2.lzip  flag2.lzip.out  flag3.lz4  flag4  flag4.lzma  flag5.lzop  flag6  flag6.out  flag7  flag7.xz  flag.gz
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ cat flag7 
7069636f4354467b66316c656e406d335f6d406e3170756c407431306e5f
6630725f3062326375723137795f33633739633562617d0a
                                                                                                                                                                                 
                                                                                                                                                                                 
┌──(kali㉿kali)-[~/…/medium/File-types/_flag.extracted/_64.extracted]
└─$ echo "7069636f4354467b66316c656e406d335f6d406e3170756c407431306e5f
6630725f3062326375723137795f33633739633562617d0a" | xxd -r -p
picoCTF{f1len@m3_m@n1pul@t10n_f0r_0b2cur17y_3c79c5ba}

```
