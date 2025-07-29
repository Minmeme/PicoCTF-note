# hideme
#solve
```
└─$ binwalk flag.png            

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             PNG image, 512 x 504, 8-bit/color RGBA, non-interlaced
41            0x29            Zlib compressed data, compressed
39739         0x9B3B          Zip archive data, at least v1.0 to extract, name: secret/
39804         0x9B7C          Zip archive data, at least v2.0 to extract, compressed size: 2997, uncompressed size: 3152, name: secret/flag.png
43036         0xA81C          End of Zip archive, footer length: 22
```

```
└─$ foremost flag.png                                
Processing: flag.png
|foundat=secret/UT
foundat=secret/flag.pngUT
*|
```
```
└─$ ls
flag.png  output
                                                                                                                                                                           
┌──(env)─(kali㉿kali)-[~/…/pico/forensics/medium/hideme]
└─$ cd output 
                                                                                                                                                                           
┌──(env)─(kali㉿kali)-[~/…/forensics/medium/hideme/output]
└─$ ls
audit.txt  png  zip
                                                                                                                                                                           
┌──(env)─(kali㉿kali)-[~/…/forensics/medium/hideme/output]
└─$ cd png 
                                                                                                                                                                           
┌──(env)─(kali㉿kali)-[~/…/medium/hideme/output/png]
└─$ ls
00000000.png
                                                                                                                                                                           
┌──(env)─(kali㉿kali)-[~/…/medium/hideme/output/png]
└─$ cd .. 
                                                                                                                                                                           
┌──(env)─(kali㉿kali)-[~/…/forensics/medium/hideme/output]
└─$ ls
audit.txt  png  zip
                                                                                                                                                                           
┌──(env)─(kali㉿kali)-[~/…/forensics/medium/hideme/output]
└─$ cd zip  
                                                                                                                                                                           
┌──(env)─(kali㉿kali)-[~/…/medium/hideme/output/zip]
└─$ ls
00000077.zip
                                                                                                                                                                           
┌──(env)─(kali㉿kali)-[~/…/medium/hideme/output/zip]
└─$ unzip 00000077.zip 
Archive:  00000077.zip
   creating: secret/
  inflating: secret/flag.png         
                                                                                                                                                                           
┌──(env)─(kali㉿kali)-[~/…/medium/hideme/output/zip]
└─$ ls
00000077.zip  secret
                                                                                                                                                                           

┌──(env)─(kali㉿kali)-[~/…/medium/hideme/output/zip]
└─$ cd secret 
                                                                                                                                                                           
┌──(env)─(kali㉿kali)-[~/…/hideme/output/zip/secret]
└─$ ls
flag.png
             
```

```
┌──(env)─(kali㉿kali)-[~/…/hideme/output/zip/secret]
└─$ eog flag.png   
```
