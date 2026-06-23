# Lab 4: Applying User Authentication and Access Controls
## Lab Overview:
In this lab, I focused on managing user authentication and access permissions. The goal was to control who can access certain files and resources within an organization. I created different departments and made sure only the appropriate users could access their department’s files.

## Process and Tools:
I used Active Directory Users and Computers on the Domain Controller01 to create new user accounts and organized them into security groups. To facilitate file sharing across the LAN, I connected a TrueNAS file server to the Active Directory domain. After that, I configured Access Control Lists on the TrueNAS datasets to set folder permissions for these specific groups.

## Security and Risk Framing:
This lab focused on the Principle of Least Privilege. Instead of assigning permissions to individual users, I used security groups to manage access more efficiently. This approach is commonly used in identity and access management systems.

## Risk Analysis:
If permissions are configured incorrectly, such as giving everyone full control over a folder, important data could be deleted or modified accidentally. For example, if a member of the marketing team accidentally deletes a development database because they had unnecessary write access, it could disrupt business operations and create financial problems.

## Professional Reflection:
This lab helped me understand that authentication and authorization are two different things. Authentication was verified when users signed into the vWorkstation, but authorization was determined by the TrueNAS permissions. Just because someone can log in doesn’t mean they should have access to everything. Learning how to manage permissions using groups showed me how access control works in real-world enterprise environments.

