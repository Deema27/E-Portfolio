# Lab 6: Assessing Common Attack Vectors

## Lab Overview:

This lab focused on the "attacker's perspective," investigating how different motives drive the use of specific attack vectors. By understanding how attackers exploit vulnerabilities, I learned how to better design and implement defensive security controls.

## Process and Tools:

I used a vulnerable web application to execute SQL Injection and Cross-Site Scripting (XSS) attacks, which taught me how manipulated input can bypass authentication or steal user data. I utilized Metasploit (Msfvenom) to create a malicious payload that established a reverse shell, giving me remote command-line access to a target machine. I also explored network-level threats by simulating a Botnet attack and researching social engineering tactics such as Punycode to create deceptive URLs.

## Security and Risk Framing:

This lab utilizes the Lockheed Martin Cyber Kill Chain model, specifically focusing on the Weaponization and Exploitation phases. Understanding these vectors is also critical for compliance with the OWASP Top 10, which ranks injection and cross-site scripting as major threats to web applications. By mastering these, I can help an organization move toward a "proactive" defense stance.

## Risk Analysis:

If attack vectors like SQL injection are not mitigated, an attacker can dump an entire customer database in seconds. Similarly, failing to block unauthorized outbound connections allows an attacker to maintain a persistent presence within the network, which may lead to long-term data exfiltration.

## Professional Reflection:

The most interesting part of this lab was seeing how a simple reverse shell can bypass a firewall. It reinforced the idea that defending the perimeter is not enough; we must also monitor internal traffic and outbound connections to identify compromised hosts.
