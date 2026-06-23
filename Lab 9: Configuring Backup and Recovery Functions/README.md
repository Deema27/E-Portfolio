# Lab 9: Configuring Backup and Recovery Functions
## Lab Overview:

In this lab, I learned how to support the Availability component of the CIA triad. I explored how a Business Impact Analysis (BIA) informs the technical requirements for backups, redundancy, and disaster recovery.

## Process and Tools:

I used Windows Server Backup to perform a System State backup of a Domain Controller, which is vital for recovering Active Directory services. To ensure high availability for web services, I configured a Network File System (NFS) share for data consistency and used HAProxy on a pfSense router to set up load balancing. I finished by performing a "failure test," stopping a web service to verify that the load balancer automatically redirected users to a healthy server without downtime.

## Security and Risk Framing:

This lab focuses on Business Continuity Management as defined by ISO 22301. It addresses the "Availability" leg of the CIA triad and focuses on Resilience. By establishing Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO), an organization can ensure it meets its Service Level Agreements (SLAs) with customers and stakeholders even during a disaster.

## Risk Analysis:

A failure to implement backups and redundancy can lead to total business failure. In the event of a ransomware attack or a site-wide power outage, an organization without a tested Disaster Recovery Plan (DRP) may lose all its data permanently, which will lead to massive financial and reputational damage.

## Professional Reflection:

I found the failure test to be the most valuable part of the lab. It proved that "Availability" is about designing systems that can heal themselves through redundancy.
