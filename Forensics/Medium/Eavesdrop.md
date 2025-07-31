# Eavesdrop
link : `https://play.picoctf.org/practice/challenge/264?category=4&difficulty=2&page=3`

## Description
Download this packet capture and find the flag.

## Hints
 1. All we know is that this packet capture includes a chat conversation and a file transfer.

## slove
 use tcp stream and i see
```
Hey, how do you decrypt this file again?

You're serious?

Yeah, I'm serious

*sigh* openssl des3 -d -salt -in file.des3 -out file.txt -k supersecretpassword123

Ok, great, thanks.

Let's use Discord next time, it's more secure.

C'mon, no one knows we use this program like this!

Whatever.

Hey.

Yeah?

Could you transfer the file to me again?

Oh great. Ok, over 9002?

Yeah, listening.

Sent it

Got it.

You're unbelievable

```

this is flag. save it to file.des3
```
Salted__...<.P...O.r..E~cbk.......p&.}.......
.F
```

use comand
```
└─$  openssl des3 -d -salt -in file.des3 -out file.txt -k supersecretpassword123
*** WARNING : deprecated key derivation used.
Using -iter or -pbkdf2 would be better.
                                                                                                                                                                                  
┌──(kali㉿kali)-[~/…/pico/forensics/medium/Eavesdrop]
└─$ cat file.txt 
picoCTF{nc_73115_411_5786acc3}
```
