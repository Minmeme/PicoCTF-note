# flags are stepic
link : `https://play.picoctf.org/practice/challenge/481?category=4&difficulty=2&page=1`

## Description
  A group of underground hackers might be using this legit site to communicate. 
  Use your forensic techniques to uncover their message
  Additional details will be available after launching your challenge instance

## Hist
 1. In the country that doesn't exist, the flag persists

## solve
use curl for check soucre code. and find flag is not contry
```
curl http://standard-pizzas.picoctf.net:54018/
```
and i dowload that flag
```
wget http://standard-pizzas.picoctf.net:54018/flags/upz.png
```
in name challen is "flags are stepic"
so `stepic` is a python libery
i use it for find hiding arbitrary data within images by slightly modifying the colors.
```
from PIL import Image
import stepic

im1 = Image.open('upz.png')
s = stepic.decode(im1) 
print(s)
```
run code
```
python3 getflag.py 
/home/kali/Documents/pico/forensics/medium/flags-are-stepic/env/lib/python3.13/site-packages/PIL/Image.py:3452: DecompressionBombWarning: Image size (150658990 pixels) exceeds limit of 89478485 pixels, could be decompression bomb DOS attack.
  warnings.warn(
picoCTF{fl4g_h45_fl4g00518d32}
```
answer:`picoCTF{fl4g_h45_fl4g00518d32}`
