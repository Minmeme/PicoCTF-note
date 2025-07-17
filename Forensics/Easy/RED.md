# RED
link: `https://play.picoctf.org/practice/challenge/460?category=4&difficulty=1&page=1`

## Description
RED, RED, RED, RED
Download the image: red.png

## Hits
  1. Check whatever Facebook is called now.
  2. Red?Ged?Bed?Aed?
  3. Check whatever Facebook is called now.

## Solve
 i use zsted 
 
 note: zsted is detect stegano-hidden data in PNG & BMP dowlond: `https://github.com/zed-0xff/zsteg`
  ```
  zsted red.png
  ```
  now i got this some base64 code
  ```
  echo "cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ==
  cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ==
  cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ==
  cGljb0NURntyM2RfMXNfdGgzX3VsdDFtNHQzX2N1cjNfZjByXzU0ZG4zNTVffQ==" | base64 -d
  ```

answer : `picoCTF{r3d_1s_th3_ult1m4t3_cur3_f0r_54dn355_}`
