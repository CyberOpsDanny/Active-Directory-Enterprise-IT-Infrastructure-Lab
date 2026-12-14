# Active-Directory-Enterprise-IT-Infrastructure-Lab
This repository is for my Active Directory and OUs lab I created.
<h2>Description</h2>
This hands-on lab simulates a real-world enterprise IT environment for a fictional company called Simpson Technologies. Using Windows Server 2022, Windows 11 Pro, and VMware Workstation Pro 17, I designed and implemented an Active Directory environment to centralize user administration, authentication, and departmental resource management.

The simulated organization consists of five departments, ten employees, and five department managers. Each department is structured using Organizational Units (OUs), security groups, and role-based access controls to support secure access to company resources.

The environment is designed to allow employees to access their designated departmental resources while providing managers with access to all work files within their respective departments. Security permissions follow the principle of least privilege to prevent unauthorized access across departments.

This project also incorporates internal DNS configuration, static IP addressing, network troubleshooting, domain integration, and access control testing to replicate responsibilities commonly performed by IT Help Desk technicians, Systems Administrators, and Identity and Access Management professionals.
<br />
<h2>Technologies and Tools</h2>

- <b>Windows Server 2022</b> 
- <b>Windows 11 Pro</b>
- <b>VMware Workstation Pro 17</b> 
- <b>Active Directory Domain Services</b>
- <b>Active Directory Users and Computers</b> 
- <b>Server Manager</b>
- <b>DNS Manager</b> 
- <b>Windows Command Prompt</b>
- <b>NFTS Permissions</b> 
- <b>SMB File Sharing</b>
- <b>TCP/IP</b> 
- <b>DHCP</b>
<h2>What I Learned</h2>
Through this project, I developed practical experience building and administering a simulated enterprise Active Directory environment. I strengthened my understanding of centralized identity management, security group administration, network configuration, and the relationship between DNS and Active Directory authentication.

I also encountered and resolved a DNS configuration issue that prevented the Windows 11 workstation from locating the internal domain. By examining the network configuration, identifying the incorrect DNS server, and configuring the workstation to use the domain controller's DNS service, I successfully restored internal domain name resolution.

This lab reinforces the importance of structured troubleshooting, centralized resource management, secure access controls, and enterprise IT administration.
<br />
<p align="center">
Install Active Directory: <br/>
<img src="https://i.imgur.com/WTEBc1q.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Promote server to a domain controller:  <br/>
<img src="https://i.imgur.com/O5nBhed.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Create the Organizational Units (OUs):  <br/>
<img src="https://i.imgur.com/0WR8aLP.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Create employee accounts:  <br/>
<img src="https://i.imgur.com/7ocTHyp.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<img src="https://i.imgur.com/RBtyV5n.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<img src="https://i.imgur.com/456A7gc.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<img src="https://i.imgur.com/P5MQTPn.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Create department security groups for both global and domain local for each department and add members:  <br/>
<img src="https://i.imgur.com/x558hst.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<img src="https://i.imgur.com/98l9Tpx.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<img src="https://i.imgur.com/0FUoYGP.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Configure department file shares:  <br/>
<img src="https://i.imgur.com/DIfGyDs.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<img src="https://i.imgur.com/iF51py9.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<img src="https://i.imgur.com/0ucLKMw.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Configure NTFS permissions for each department:  <br/>
<img src="https://i.imgur.com/CnsYauY.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Share the folders over the network:  <br/>
<img src="https://i.imgur.com/81XM7oh.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Join Windows 11 to the domain:  <br/>
<img src="https://i.imgur.com/QIBuX2F.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<img src="https://i.imgur.com/i9H1l0l.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<img src="https://i.imgur.com/FPDizn7.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Testing file permissions with “Ethan Brooks” employee credentials on a management folder:  <br/>
<img src="https://i.imgur.com/AzHJ57c.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
