# Bitlocker-2
  link: `https://play.picoctf.org/practice/challenge/454?category=4&difficulty=2&page=1`

## Description
  Jacky has learnt about the importance of strong passwords and made sure to 
  encrypt the BitLocker drive with a very long and complex password. We managed to 
  capture the RAM while this drive was opened however. See if you can break through
  the encryption! Download the disk image here and the RAM dump here 

## Hints
 1. Try using a volatility plugin

## solve 
ungzip and use strings
```
└─$ strings memdump.mem | grep "picoCTF"
picoCTF{B1tl0ck3r_dr1v3_d3crypt3d_9029ae5b}
picoCTF{B1tl0ck3r_dr1v3_d3crypt3d_9029ae5b}
picoCTF{B1tl0ck3r_dr1v3_d3crypt3d_9029ae5b}
```
