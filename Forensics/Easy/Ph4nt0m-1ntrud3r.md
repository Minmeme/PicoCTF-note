# Ph4nt0m-1ntrud3r
 link: `https://play.picoctf.org/practice/challenge/459?category=4&difficulty=1&page=1`

## Description
  A digital ghost has breached my defenses, and my sensitive data has been stolen! 😱💻 
  Your mission is to uncover how this phantom intruder infiltrated my system and retrieve the hidden flag.
  To solve this challenge, you'll need to analyze the provided PCAP file and track down the attack method. 
  The attacker has cleverly concealed his moves in well timely manner. Dive into the network traffic,
  apply the right filters and show off your forensic prowess and unmask the digital intruder!
  Find the PCAP file here Network Traffic PCAP file and try to get the flag.
## Hist 
 1. Filter your packets to narrow down your search.
 2. Attacks were done in timely manner
 3. Time is essential

## slove
fist i use wireshrk for analysis this pcap
in every packet is have a base644
so i use tshrak for get that base64

my fist command is
```
tshark -r myNetworkTraffic.pcap -Y "tcp.len==12 || tcp.len==4"  -T fields -e frame.time -e tcp.segment_data | xxd -p -r | base64 -d
```
i get `base64: invalid input`
i try so hard to got
```
tshark -r myNetworkTraffic.pcap -Y "tcp.len==12 || tcp.len==4"  -T fields -e frame.time -e tcp.segment_data |sort -k4 | awk '{print $6}'|xxd -r -p| base64 -d
```
answer : `picoCTF{1t_w4snt_th4t_34sy_tbh_4r_8e10e839} `
