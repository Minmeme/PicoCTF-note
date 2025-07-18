# Verify
  link : `https://play.picoctf.org/practice/challenge/450?category=4&difficulty=1&page=1`

## Description
People keep trying to trick my players with imitation flags.
I want to make sure they get the real thing! I'm going to provide the SHA-256 hash and a decrypt script
to help you know that my flags are legitimate.
Additional details will be available after launching your challenge instance.

## Hist
 1. Checksums let you tell if a file is complete and from the original distributor. If the hash doesn't match, it's a different file.
 2. You can create a SHA checksum of a file with sha256sum <file> or all files in a directory with sha256sum <directory>/*.
 3. output of one command to another with |. Try practicing with the 'First Grep' challenge if you're stuck!

## solve
  first you use `ls` or `ls -R` for chack file in folder 
  seccond you `cat` all file in folder. now you see checksum.txt this file is for check answer in sha256sum
  third i use this coomad for find a correct file
    ```
    sha256sum  files/* | grep <text in checksum.txt>
    ```
  fourth use `decrypt.sh` for decoding
    ```
     decrypt.sh <files/correct-file>
    ```
