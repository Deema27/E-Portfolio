# Lab 5: Using Encryption to Enhance Confidentiality and Integrity
## Lab Overview:

In this lab, I explored the core principles of cryptography, confidentiality and integrity, by practicing symmetric, asymmetric, and hybrid encryption methods. The goal was to understand how to protect data during transmission and storage without creating significant obstacles for authorized users.

## Process and Tools:

I used Kleopatra (GPG4Win) to generate public and private key pairs, which simulated a secure exchange where I encrypted a message for a recipient and verified their digital signature. In a Linux environment, I utilized OpenSSL to implement hybrid encryption, which combined the efficiency of symmetric keys with the security of asymmetric key distribution. I also used WinSCP to securely transfer files between systems to verify that data remained protected and authentic across different platforms.

## Security and Risk Framing:

This lab aligns with the Protect function of the NIST Cybersecurity Framework. By implementing encryption, organizations ensure that even if a communication channel is compromised, the data remains unreadable to unauthorized actors, which maintains the "Confidentiality" of the CIA triad.

## Risk Analysis:

Without encryption, sensitive data such as passwords or financial records are sent in "plaintext." This leaves the organization vulnerable to sniffing or man-in-the-middle attacks. For a business, a lack of encryption could lead to regulatory fines, loss of intellectual property, and a total collapse of customer trust following a breach.

## Professional Reflection:

This lab taught me that security is a balance of performance and protection. I found the hybrid encryption approach especially interesting because it solves the "key distribution problem" of symmetric encryption while maintaining the speed required for large-scale data transfers.
