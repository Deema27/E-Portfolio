# Lab 8: Implementing Security Monitoring and Logging
## Lab Overview:

This lab focused on Monitoring-in-Depth, the practice of using multiple layers of detective controls to maintain continuous visibility. The goal was to ensure that if prevention fails, the intrusion is detected and logged for response.

## Process and Tools:

I used the Windows Event Viewer to audit security logs for failed login attempts and configured the Snort Intrusion Detection System (IDS) on a pfSense router to monitor network traffic for suspicious patterns. On Linux, I reviewed system logs and deployed Tripwire to monitor the integrity of critical system files. Finally, I practiced transitioning from passive monitoring to active prevention by enabling Snort’s IPS (Intrusion Prevention System) Inline mode to block malicious traffic automatically.

## Security and Risk Framing:

This lab supports the Defense-in-Depth strategy and the Detect function of the NIST Framework by ensuring that no single security control stands alone. If an attacker bypasses a firewall or antivirus, internal sensors, IDS/IPS, and log servers are still positioned to capture their activity.

## Risk Analysis:

If an organization lacks reliable logging, they are essentially blind to ongoing attacks. This increases the "dwell time" of an attacker, allowing them to move laterally through the network and steal more data. In many cases, companies only discover a breach months later when their data appears on the dark web.

## Professional Reflection:

This lab taught me that security is a constant process of tuning. I learned that an IDS is only as good as its rules; if it generates too many "false positives," real threats might be ignored. Moving from IDS to IPS showed me the importance of safely automating defenses.
