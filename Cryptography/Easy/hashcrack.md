# hashcrack
link : `https://play.picoctf.org/practice/challenge/475?category=2&difficulty=1&page=1&search=`

## slove
```
┌──(kali㉿kali)-[~]
└─$ nc verbal-sleep.picoctf.net 57819
Welcome!! Looking For the Secret?

We have identified a hash: 482c811da5d5b4bc6d497ffa98491e38
Enter the password for identified hash: password123 
Correct! You've cracked the MD5 hash with no secret found!

Flag is yet to be revealed!! Crack this hash: b7a875fc1ea228b9061041b7cec4bd3c52ab3ce3
Enter the password for the identified hash: letmein  
Correct! You've cracked the SHA-1 hash with no secret found!

Almost there!! Crack this hash: 916e8c4f79b25028c9e467f1eb8eee6d6bbdff965f9928310ad30a8d88697745
Enter the password for the identified hash: qwerty098 
Correct! You've cracked the SHA-256 hash with a secret found. 
The flag is: picoCTF{UseStr0nG_h@shEs_&PaSswDs!_869e658e}
```
```
┌──(kali㉿kali)-[~/Documents/pico/Cryptography/easy]
└─$ nano code1.txt

┌──(kali㉿kali)-[~/Documents/pico/Cryptography/easy]
└─$ john --format=Raw-MD5 --wordlist=/usr/share/wordlists/rockyou.txt code1.txt      
Using default input encoding: UTF-8
Loaded 1 password hash (Raw-MD5 [MD5 256/256 AVX2 8x3])
Warning: no OpenMP support for this hash type, consider --fork=6
Press 'q' or Ctrl-C to abort, almost any other key for status
password123      (?)     
1g 0:00:00:00 DONE (2025-07-31 22:30) 50.00g/s 76800p/s 76800c/s 76800C/s 753951..mexico1
Use the "--show --format=Raw-MD5" options to display all of the cracked passwords reliably
Session completed. 
                                                                                       
┌──(kali㉿kali)-[~/Documents/pico/Cryptography/easy]
└─$ john --format=Raw- --wordlist=/usr/share/wordlists/rockyou.txt code1.txt 
                                                                                       
┌──(kali㉿kali)-[~/Documents/pico/Cryptography/easy]
└─$ nano code2.txt
                                                                                       
┌──(kali㉿kali)-[~/Documents/pico/Cryptography/easy]
└─$ john --format=Raw-SHA1 --wordlist=/usr/share/wordlists/rockyou.txt code2.txt
Using default input encoding: UTF-8
Loaded 1 password hash (Raw-SHA1 [SHA1 256/256 AVX2 8x])
Warning: no OpenMP support for this hash type, consider --fork=6
Press 'q' or Ctrl-C to abort, almost any other key for status
letmein          (?)     
1g 0:00:00:00 DONE (2025-07-31 22:31) 100.0g/s 51200p/s 51200c/s 51200C/s stupid..letmein
Use the "--show --format=Raw-SHA1" options to display all of the cracked passwords reliably
Session completed. 
                                                                                       
┌──(kali㉿kali)-[~/Documents/pico/Cryptography/easy]
└─$ nano code3.txt
                                                                                       
┌──(kali㉿kali)-[~/Documents/pico/Cryptography/easy]
└─$ john --format=Raw-SHA256 --wordlist=/usr/share/wordlists/rockyou.txt code3.txt
Using default input encoding: UTF-8
Loaded 1 password hash (Raw-SHA256 [SHA256 256/256 AVX2 8x])
Warning: poor OpenMP scalability for this hash type, consider --fork=6
Will run 6 OpenMP threads
Press 'q' or Ctrl-C to abort, almost any other key for status
qwerty098        (?)     
1g 0:00:00:00 DONE (2025-07-31 22:31) 11.11g/s 7645Kp/s 7645Kc/s 7645KC/s sammy987..blah19
Use the "--show --format=Raw-SHA256" options to display all of the cracked passwords reliably

```
