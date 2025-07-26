# Bitlocker-1
link: `https://play.picoctf.org/practice/challenge/453?category=4&difficulty=2&page=1`

## Description
  Jacky is not very knowledgable about the best security passwords and used a simple
  password to encrypt their BitLocker drive. See if you can break through the encryption! 
  Download the disk image here 

## Hist
  1.Hash cracking

## solve

```
└─# bitlocker2john -i bitlocker-1.dd > bitlocker-1.hash  
```

```
└─# john --wordlist=dictionary.txt bitlocker-1.hash 
```

```
└─# sudo bdemount  -p 'jacqueline' bitlocker-1.dd /mnt/bitlocker 
```


```
└─# sudo su                                                     
┌──(root㉿kali)-[/home/…/pico/forensics/medium/Bitlocker-1]
└─# cd /mnt/bitlocker 
                                                                                                                                
┌──(root㉿kali)-[/mnt/bitlocker]
└─# ls    
bde1
                                                                                                                                
┌──(root㉿kali)-[/mnt/bitlocker]
└─# cd b
cd: no such file or directory: b
                                                                                                                                
┌──(root㉿kali)-[/mnt/bitlocker]
└─# ls -la
total 4
dr-xr-xr-x 2 root root         0 Jul 25 20:30 .
drwxr-xr-x 3 root root      4096 Jul 25 20:25 ..
-r--r--r-- 1 root root 104857600 Jul 25 20:30 bde1
                                                                                                                                
┌──(root㉿kali)-[/mnt/bitlocker]
└─# strings bde1 | grep pico
picoCTF{us3_b3tt3r_p4ssw0rd5_pl5!_3242adb1}
```
