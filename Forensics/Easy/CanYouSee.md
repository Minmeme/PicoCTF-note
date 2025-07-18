# CanYouSee
link : `https://play.picoctf.org/practice/challenge/408?category=4&difficulty=1&page=1`

## Description
 How about some hide and seek?
  Download this file here.

## Hints
  1. How can you view the information about the picture?
  2. If something isn't in the expected form, maybe it deserves attention?

## slove
 use exiftool for check
 ```
exiftool ukn_reality.jpg
 ```
 ang i got base64. and decode it
 ```
 echo "cGljb0NURntNRTc0RDQ3QV9ISUREM05fZGVjYTA2ZmJ9Cg==" | base64 -d
 ```
