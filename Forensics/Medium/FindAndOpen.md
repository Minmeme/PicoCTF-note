# FindAndOpen.
```
└─$ echo "VGhpcyBpcyB0aGUgc2VjcmV0OiBwaWNvQ1RGe1IzNERJTkdfTE9LZF8=" | base64 -d

This is the secret: picoCTF{R34DING_LOKd_      
```

```
┌──(kali㉿kali)-[~/…/pico/forensics/medium/FindAndOpen]
└─$ unzip flag.zip
Archive:  flag.zip
[flag.zip] flag password: 
 extracting: flag                    
                                                                                    
┌──(kali㉿kali)-[~/…/pico/forensics/medium/FindAndOpen]
└─$ ls
dump.pcap  flag  flag.zip
                                                                                    
┌──(kali㉿kali)-[~/…/pico/forensics/medium/FindAndOpen]
└─$ cat flag            
picoCTF{R34DING_LOKd_fil56_succ3ss_5ed3a878}
```
