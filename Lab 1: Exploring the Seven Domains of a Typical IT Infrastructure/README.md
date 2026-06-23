# Lab 1: Exploring the Seven Domains of a Typical IT Infrastructure
## Lab Overview:

In this lab, I learned about the Seven Domains of a typical IT infrastructure using a small business named the Juice Shop as an example. The goal was to understand how a network is divided into different domains and how security controls protect each domain.

## Process and Tools:

During the lab, I used PuTTY to connect to remote systems such as Switch01 and the pfSense-office router. I also used command-line tools such as tracert to visualize the path network traffic takes as it travels from the vWorkstation through the pfSense-office gateway  toward the Data Center. I also used ls to view directory structures on FileServer01 to understand how data is organized within the LAN Domain. I also explored Windows Security settings on the vWorkstation to check the security protections, such as Virus & threat protection and account permissions, ensuring that the Workstation Domain was properly hardened against unauthorized changes.

## Security and Risk Framing:

This lab connects to the Identify function in the NIST Cybersecurity Framework. By separating the infrastructure into seven domains, organizations can apply a defense-in-depth strategy. This means that even if one security control fails, other layers of security are still in place to protect the system.

## Risk Analysis:

If the LAN-to-WAN domain is not configured properly, such as allowing all outbound traffic, an infected device inside the network could connect to a command-and-control server. For the Juice Shop, this could lead to stolen data or even a ransomware attack that stops the business from operating.

## Professional Reflection:

This lab helped me realize that security is not just about installing software. It’s about designing the entire network in a secure way. One thing that stood out to me was how VPNs extend the security boundary so that remote employees can still securely access the company network.
