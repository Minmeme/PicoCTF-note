# information
link : `https://play.picoctf.org/practice/challenge/186?category=4&difficulty=1&page=1`

## Description
Files can always be changed in a secret way. Can you find the flag? cat.jpg

## Hints
 1. Look at the details of the file
 2.Make sure to submit the flag as picoCTF{XXXXX}

## slove
 use exiftool for check
 ```
exiftool cat.jpg 
 ```
 ang i got base64. and decode it
 ```
echo "cGljb0NURnt0aGVfbTN0YWRhdGFfMXNfbW9kaWZpZWR9" | base64 -d 
 ```
