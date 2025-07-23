# DISKO 2
link : `https://play.picoctf.org/practice/challenge/506?category=4&difficulty=2&page=1`

## Desripition
  Can you find the flag in this disk image? The right one is Linux! 
  One wrong step and its all gone! 
  Download the disk image here.

## Hints
 1.How can you extract/isolate a partition?
 
## slove
1.i use mmls for check the layout of the partitions in file
  ```
  └─$ mmls disko-2.dd          
  DOS Partition Table
  Offset Sector: 0
  Units are in 512-byte sectors
  
        Slot      Start        End          Length       Description
  000:  Meta      0000000000   0000000000   0000000001   Primary Table (#0)
  001:  -------   0000000000   0000002047   0000002048   Unallocated
  002:  000:000   0000002048   0000053247   0000051200   Linux (0x83)
  003:  000:001   0000053248   0000118783   0000065536   Win95 FAT32 (0x0b)
  004:  -------   0000118784   0000204799   0000086016   Unallocated
  
  ```

2. i use autophy
   go new case and add disko-2.dd
   in Select a volume to analyze or add a new image file. choose disko-2.dd-2048-53247
   and choose keyword seach --> pico
   i got `picoCTF{4_P4Rt_1t_i5_d3f931a0}`

answer : `picoCTF{4_P4Rt_1t_i5_d3f931a0}`
   
