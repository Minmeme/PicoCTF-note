# DISKO-1
link: `https://play.picoctf.org/practice/challenge/505?category=4&difficulty=1&page=1`

## Description
  Can you find the flag in this disk image?
  Download the disk image here.
  
## Hints
 1. Maybe Strings could help? If only there was a way to do that?

## Solve
  in Hints it tell use strings
  so i use strings and grep "pico" for find flag
  ```
  strings disko-1.dd | grep pico
  ```
answer: `picoCTF{1t5_ju5t_4_5tr1n9_be6031da}`
