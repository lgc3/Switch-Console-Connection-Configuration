# Switch Console Connection Configuration Cisco Packet Tracer
<img width="830" height="508" alt="image" src="https://github.com/user-attachments/assets/51266e58-ee27-4fcb-b1a0-269d1d63b457" /> <br>


# Technology Utilized
- CISCO Packet Tracer
- Switch Device

## Objectives: 
- Simulate a console connection to a switch using Packet Tracer.
- Understand and configure hardening intructions on switch settings.
- Configure hostname, IP addresses, MOTD and passwords.
- Use show commands to verify switch configurations.

### Activity 1: Simulate the Console Connection Using Packet Tracer
#### From the End Devices section and the Network Devices section, drag and drop:
- One Cisco 2960 Switch and One PC, One Console Cable.
- Click on the PC and switch, and connect each end of the cable to the RS-232 port (console port). <br>
<img width="210" height="93" alt="image" src="https://github.com/user-attachments/assets/1bd8a891-27e9-4807-899c-3881532bda8a" /> <br>
#### Access the Switch via the Terminal on the PC <br>
<img width="677" height="431" alt="image" src="https://github.com/user-attachments/assets/ae6ebb69-6bc5-4519-9132-45a7f96e2cc2" /> <br> 

### Activity 2: Verify the default switch configuration.
#### Examine the current running configuration file. <br>
<img width="475" height="486" alt="image" src="https://github.com/user-attachments/assets/ef0a3cf9-27b7-4990-b50e-c8b551b58deb" /> <br>
#### Examine the startup configuration file in NVRAM. <br>
<img width="359" height="72" alt="image" src="https://github.com/user-attachments/assets/63cc1004-49b9-47a5-aa55-6a2f7473d8fa" /> <br>
#### Examine the Cisco IOS version information of the switch.<br>
<img width="842" height="34" alt="image" src="https://github.com/user-attachments/assets/ad26b091-45b7-4e36-9026-1c96764bb970" /> <br>
#### Examine the default VLAN settings of the switch. <br>
<img width="840" height="468" alt="image" src="https://github.com/user-attachments/assets/d5914565-d4b1-4b27-a9b8-441767d5295b" /><br>

### Activity 3: Configure Basic Network Device Settings
#### Configure basic switch settings including hostname and local passwords(Configure password encryption). <br>
<img width="502" height="69" alt="image" src="https://github.com/user-attachments/assets/e7e9ea68-4755-4caa-a2f8-18d7046bbc69" /> <br>
#### verify
<img width="139" height="67" alt="image" src="https://github.com/user-attachments/assets/19006dce-f63b-4b23-a041-dc401a91fac6" /> <br>

#### Prevent unwanted DNS lookups <br>
<img width="786" height="282" alt="image" src="https://github.com/user-attachments/assets/35325c27-a30d-4830-aa4c-b0aba3b614cf" /> <br>

#### Configure a MOTD banner <br>
<img width="674" height="143" alt="image" src="https://github.com/user-attachments/assets/fb3037df-bde4-4b3a-890c-5d454156374c" /> <br>

#### Restrict console port access. (The default configuration is to allow all console connections with no password needed) <br>
<img width="472" height="91" alt="image" src="https://github.com/user-attachments/assets/ab79b7df-d3ab-4920-95c0-b2fcd1b68c24" /> <br>
#### verify<br>
<img width="775" height="265" alt="image" src="https://github.com/user-attachments/assets/474bd7b0-634f-4c5c-bff2-39ebe24fbf0d" /> <br>

### Activity 4: Configure an IP Address on VLAN 1 (VLAN 1 is the default VLAN on most switches. Assigning an IP address to VLAN 1 allows one to remotely manage the switch.) <br>
<img width="844" height="21" alt="image" src="https://github.com/user-attachments/assets/fd0db672-a468-4f8d-9081-a73924dc5255" />
<img width="673" height="173" alt="image" src="https://github.com/user-attachments/assets/435e1ce3-dc50-4d69-9af3-d0f95e0d8c04" />
<img width="834" height="20" alt="image" src="https://github.com/user-attachments/assets/161b0505-6d74-4270-825d-583374372437" /> <br>

### Activity 5: Configure a Default Gateway (The default gateway allows the switch to communicate with devices outside its local network, enabling remote management from different subnets.) <br>
<img width="677" height="64" alt="image" src="https://github.com/user-attachments/assets/e0eae996-9b0d-463a-a470-d0dceafe496b" />

### Activity 6: Enable Remote Management SSH (more secure):
#### Create a local user, domain name, and generate RSA keys(needed for secure communication) for SSH
<img width="801" height="321" alt="image" src="https://github.com/user-attachments/assets/61d540c9-36f1-4c95-b0f4-6afc1df12f5d" />

### Activity 7: Enable SSH for remote access:
<img width="474" height="196" alt="image" src="https://github.com/user-attachments/assets/449d7552-f0f0-4663-af6a-80941d35267e" />

#### Test Remote Access for SSH from the pc terminal command prompt.
<img width="485" height="173" alt="image" src="https://github.com/user-attachments/assets/60f76a81-8d53-4685-a73b-5ffa0fa7f3b2" />








