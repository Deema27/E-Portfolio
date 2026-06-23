# Lab 3: Performing Packet Capture and Traffic Analysis
## Lab Overview:
This lab focused on analyzing network traffic. I captured packets to see how data moves through a network and also simulated a wireless deauthentication attack to observe how malicious activity appears in packet captures.

## Process and Tools:
I used Wireshark to capture and analyze network traffic. I filtered for protocols such as FTP, ICMP, and HTTP to see how different types of communication appear in packet captures.To simulate a wireless environment, I used Mininet-WiFi with Airodump-ng to monitor the wireless spectrum and Aireplay-ng to execute a deauthentication attack. This attack targeted a specific Access Point and station, forcing a disconnection that allowed me to observe the WPA2 four-way handshake as the device reauthenticated.

## Security and Risk Framing:
This lab relates to network security monitoring. By analyzing packet-level communication, such as the TCP three-way handshake and the WPA2 four-way handshake, security analysts can detect suspicious activity that might indicate attacks like a man-in-the-middle attack or a denial-of-service attack.

## Risk Analysis:
During the packet capture, I noticed that FTP credentials were being transmitted in plain text. By using the "Follow TCP Stream" feature in Wireshark, I could see the USER and PASS commands clearly. This means that anyone on the same network segment could capture the packets and read the credentials.This creates a serious risk because attackers could use these credentials to access sensitive files or company systems.

## Professional Reflection:
I enjoyed seeing the deauthentication attack happen in real time. It showed me how visible network traffic actually is when someone uses the right tools. It also reinforced the importance of strong encryption and secure protocols when transmitting sensitive data.
