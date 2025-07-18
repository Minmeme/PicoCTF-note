# Scan Surprise
link: `https://play.picoctf.org/practice/challenge/444?category=4&difficulty=1&page=1`

## Description
cool if they were an image instead?
You can download the challenge files here:
  challenge.zip
Additional details will be available after launching your challenge instance.

## Hinst
 1. QR codes are a way of encoding data. While they're most known for storing URLs, they can store other things too.
 2. Mobile phones have included native QR code scanners in their cameras since version 8 (Oreo) and iOS 11
 3. If you don't have access to a phone, you can also use zbar-tools to convert an image to text

## solve
  fist open file
  ```
  eog flag.png 
  ```
  in Hint it tell use zbar-tools for scan image
  ```
  zbarimg flag.png
  QR-Code:picoCTF{p33k_@_b00_3f7cf1ae}
  scanned 1 barcode symbols from 1 images in 0.01 seconds
  ```
