Day 1 of Learning Windows Server Active Directory:

Set up my azure account

Created a resource

<img width="1878" height="935" alt="Screenshot 2026-08-25 184812" src="https://github.com/user-attachments/assets/54590df4-be33-4b8c-918b-3a0e8b21e51d" />

Setting up virtual machine

<img width="1875" height="863" alt="Screenshot 2026-08-25 185831" src="https://github.com/user-attachments/assets/30e74c72-2ac7-4687-9486-5fd87bd2a408" />
<img width="1873" height="882" alt="Screenshot 2026-08-25 185904" src="https://github.com/user-attachments/assets/9b6fe980-4494-47c3-aea5-377286fb8a02" />
<img width="1874" height="882" alt="Screenshot 2026-08-25 185923" src="https://github.com/user-attachments/assets/cfa0f367-e22d-4d6f-adff-3fa62c8c734f" />

Deploy Bastion

<img width="1875" height="928" alt="Screenshot 2026-08-25 200407" src="https://github.com/user-attachments/assets/9072f492-7ecd-4f91-9bbe-20dfa96adcfd" />


Change network settings

Set Static IP Address


<img width="1876" height="928" alt="Screenshot 2026-08-25 200437" src="https://github.com/user-attachments/assets/5e984931-4ebb-4240-9069-a21028995144" />
<img width="1875" height="928" alt="Screenshot 2026-08-25 200613" src="https://github.com/user-attachments/assets/aa2b1f88-ae0a-4a5c-8ec0-327338417403" />

Day 2

Connect to server via bastion

<img width="1916" height="953" alt="Screenshot 2026-08-26 105606" src="https://github.com/user-attachments/assets/a258b62f-32fe-4542-94c4-d44aaa66f877" />

Adding roles and features

<img width="1915" height="931" alt="Screenshot 2026-08-26 105809" src="https://github.com/user-attachments/assets/2ae0f27b-ef9e-4599-9387-44e002fe37b6" />
<img width="795" height="566" alt="Screenshot 2026-08-26 105853" src="https://github.com/user-attachments/assets/a855fbe6-a557-4fdb-af83-0bec1d6da12c" />
<img width="791" height="567" alt="Screenshot 2026-08-26 105907" src="https://github.com/user-attachments/assets/09fc8741-43a8-4f25-9899-7d1592a3065e" />

Added roles:

Active Directory Domain Services

DHCP Server

DNS Server

Print & Document Services

Web Server (IIS)

<img width="789" height="562" alt="Screenshot 2026-08-26 110010" src="https://github.com/user-attachments/assets/6102dbde-6e81-4f38-a329-1b9ac65452b3" />

Make sure Group Policy Management is On

<img width="789" height="563" alt="Screenshot 2026-08-26 110225" src="https://github.com/user-attachments/assets/470a0bb5-6fd9-4a05-bf2d-5f90380433af" />

Installing Roles

<img width="790" height="559" alt="Screenshot 2026-08-26 110323" src="https://github.com/user-attachments/assets/56d84682-3ece-4f45-9f03-ac9a0167d57f" />

Rebooting Server

<img width="1906" height="951" alt="Screenshot 2026-08-26 110745" src="https://github.com/user-attachments/assets/0d49c15d-7ab8-4d39-8fb3-05e343ca87e2" />

Roles have been added to the server

<img width="1910" height="948" alt="Screenshot 2026-08-26 111147" src="https://github.com/user-attachments/assets/17858ffc-6da1-4a3a-8dd6-8c85a9ea34d2" />


Part 1 Summary:

Created Azure Account

Created Windows Server VM

Set a Static IP Address

Deployed Server via Bastion

Installed Roles and Features for Future Labs

Start up lab and connect via bastion
<img width="1917" height="954" alt="Screenshot 2026-08-27 100707" src="https://github.com/user-attachments/assets/b0834bd6-4567-404c-9746-d5b476a9a0b1" />
<img width="1915" height="954" alt="Screenshot 2026-08-27 100933" src="https://github.com/user-attachments/assets/e162c347-acbf-4d4a-8c9b-36f05b7d838d" />


Search server manager & open
<img width="1917" height="955" alt="Screenshot 2026-08-27 101052" src="https://github.com/user-attachments/assets/65016754-e86d-4b11-8cf8-ade47486a707" />
<img width="1916" height="953" alt="Screenshot 2026-08-27 101039" src="https://github.com/user-attachments/assets/3938d30c-a114-4260-b1cc-2eebcbb7ba38" />


Click AD DS (Active Directory Domain Services) the click "more" near the top right of the screen
Click "Promote this server to a domain controller"
<img width="1918" height="951" alt="Screenshot 2026-08-27 101316" src="https://github.com/user-attachments/assets/df6645d6-9230-4a47-a1d5-5310165df21d" />
<img width="1673" height="781" alt="Screenshot 2026-08-27 101334" src="https://github.com/user-attachments/assets/769d3750-9c7e-4fa1-af6e-c2a9b5e4e9d0" />


Click add a new forest
Give the root domain a name
<img width="1914" height="775" alt="Screenshot 2026-08-27 101758" src="https://github.com/user-attachments/assets/fac3f78f-26ef-4174-bd77-80ba2cd688d1" />

Set DSRM Password
(Screenshot9)<img width="1866" height="872" alt="Screenshot 2026-08-27 101857" src="https://github.com/user-attachments/assets/41b7a1c1-e72b-4fa9-993f-86d7271f15b6" />


Click next until Prerequisites Check then click install

After Installation is complete close server and reopen it

When server is reopened, search active directory users and computers
(Screenshot10)<img width="1896" height="952" alt="Screenshot 2026-08-27 102543" src="https://github.com/user-attachments/assets/1802b949-a1a8-4d4b-89de-264d4fff4ece" />


Click the forest dropdown (ex: lab.local) and see the OUs (Organizational Units)
(Screenshot11)<img width="1881" height="904" alt="Screenshot 2026-08-27 102948" src="https://github.com/user-attachments/assets/1fc4b4b8-8d16-449c-a2b0-ae00d30af160" />


Right Click the forest, click new, click Organizational Units, name it "Branch 1" and click ok
(Screenshot12)<img width="1850" height="815" alt="Screenshot 2026-08-27 103117" src="https://github.com/user-attachments/assets/4b645b62-fed1-49cc-b301-fa2c356b3b41" />
<img width="1893" height="936" alt="Screenshot 2026-08-27 103559" src="https://github.com/user-attachments/assets/3d97b0ad-fdfc-43c3-a0d0-b3bdb44798ac" />


Right click the new OU, click new, click Organizational Units, name it "Users" and click ok
Right click the new OU, click new, click Organizational Units, name it "Computers" and click ok
Right click the new OU, click new, click Organizational Units, name it "Groups" and click ok
(Screenshot13)
<img width="1867" height="888" alt="Screenshot 2026-08-27 103815" src="https://github.com/user-attachments/assets/623d844d-6456-4a8b-b1f8-8233d184e3a7" />

Right click the new User OU, click new, click User, type first name & last name, user logon name is "firstname.lastname"
Add password and click finish
<img width="1435" height="859" alt="Screenshot 2026-08-27 110838" src="https://github.com/user-attachments/assets/92aefc1a-6b4b-4e93-a8c1-0d937cb915cb" />
<img width="1400" height="890" alt="Screenshot 2026-08-27 110844" src="https://github.com/user-attachments/assets/d718ead0-9331-4fa3-a38c-899eb8e89a8e" />
<img width="1368" height="777" alt="Screenshot 2026-08-27 110907" src="https://github.com/user-attachments/assets/3f0434b4-457a-4096-b2b8-b7ad5dcbedff" />


