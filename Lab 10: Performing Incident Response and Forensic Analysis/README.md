# Lab 10: Performing Incident Response and Forensic Analysis
## Lab Overview:

 This lab covered the critical steps taken after a security breach is detected. I practiced the six phases of Incident Response and used forensic techniques to reconstruct an attacker's actions while preserving the integrity of the evidence.

## Process and Tools:

I followed a formal Incident Response plan to analyze a compromised system. Using the digital forensic tool Autopsy, I parsed a disk image to find "smoking gun" evidence, such as exfiltrated files and phishing emails. I specifically used the E-mail Parser to trace a breach back to a suspicious message containing a malicious URL. I also documented "red flags" found in the evidence, such as generic greetings and unusual software requests, to help improve future user awareness training.

## Security and Risk Framing:

This lab aligns with the Respond and Recover functions of the NIST Framework. Incident response is about containment and eradication, while forensics is about understanding the "how" and "why" to prevent the incident from happening again. It also emphasizes the Chain of Custody, ensuring evidence remains legally defensible.

## Risk Analysis:

Without a structured Incident Response process, an organization might accidentally destroy volatile evidence or tip off the attacker, causing them to delete their tracks or launch a more destructive attack. Poor forensic handling can also make evidence inadmissible in court.

## Professional Reflection:

This lab helped me realize that an incident is a learning opportunity. By acting as a "digital detective" with Autopsy, I saw how a single human error, such as clicking a phishing link, can compromise an entire workstation, which reinforces why technical controls must be paired with user security awareness.
