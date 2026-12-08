# Ex. No: 11 – Packet Tracer: Verify IPv4 and IPv6 Addressing

## NAME : JENOVIYA D

## REGISTER NO : 212225040151

# Date: 08/12/2026
________________________________________<br>
# Objective
To configure, verify, and test dual-stack (IPv4 and IPv6) addressing on a Cisco Packet Tracer network topology.<br>
Tasks:<br>
• Document IPv4 and IPv6 addressing details.<br>
• Test connectivity using ping for both protocols.<br>
• Trace the route of packets to verify end-to-end connectivity.<br>
________________________________________<br>
# Apparatus / Tools Required
• Cisco Packet Tracer<br>
• 3 Routers (R1, R2, R3 – 2911 or equivalent)<br>
• 2 PCs (PC1, PC2)<br>
• Copper straight-through and Serial DCE/DTE cables<br>
________________________________________<br>
# Network Topology Diagram
(Insert your Packet Tracer screenshot showing R1–R2–R3 in series and PCs connected to edge routers.)<br>

<img width="1073" height="775" alt="Screenshot 2026-12-08 175000" src="https://github.com/user-attachments/assets/a9a284b3-071c-47b4-b3c7-4817008ab26e" />

________________________________________<br>
# Addressing Table
Device	Interface	IPv4 Address / Subnet Mask	IPv6 Address / Prefix	Default Gateway<br>
R1	G0/0	10.10.1.97 / 255.255.255.224	2001:db8:1:1::1/64	N/A<br>
R1	S0/0/1	10.10.1.6 / 255.255.255.252	2001:db8:1:2::2/64	N/A<br>
R2	S0/0/0	10.10.1.5 / 255.255.255.252	2001:db8:1:2::1/64	N/A<br>
R2	S0/0/1	10.10.1.9 / 255.255.255.252	2001:db8:1:3::1/64	N/A<br>
R3	G0/0	10.10.1.17 / 255.255.255.240	2001:db8:1:4::1/64	N/A<br>
R3	S0/0/1	10.10.1.10 / 255.255.255.252	2001:db8:1:3::2/64	N/A<br>
PC1	NIC	(IPv4 auto/DHCP)	(IPv6 auto-config)	R1 G0/0<br>
PC2	NIC	(IPv4 auto/DHCP)	(IPv6 auto-config)	R3 G0/0<br>
________________________________________
# Procedure
# Part 1: Verify IPv4 and IPv6 Addressing
1.	On PC1, open Command Prompt → enter:<br>
2.	ipconfig /all<br>
Record IPv4 address, subnet mask, and gateway.<br>
3.	On PC2, repeat the same.<br>
4.	For IPv6 verification:<br>
5.	ipv6config /all<br>
Record IPv6 address, prefix, and default gateway for both PCs.<br>
________________________________________<br>
# Part 2: Test Connectivity Using Ping
1.	From PC1, ping the IPv4 address of PC2.<br>
2.	ping 10.10.1.20<br>
o	Verify success (Reply from 10.10.1.20).<br>
3.	From PC2, ping the IPv6 address of PC1.<br>
4.	ping 2001:db8:1:1::a<br>
o	Verify success for IPv6 reachability.
________________________________________<br>
# Part 3: Discover the Path Using Traceroute
1.	From PC1, trace route to PC2 using IPv4:<br>
2.	tracert 10.10.1.20<br>
Observe the hops across R1 → R2 → R3.<br>
3.	From PC2, trace route to PC1 using IPv6:<br>
4.	tracert 2001:db8:1:4::a<br>
Record IPv6 path hops.<br>
________________________________________<br>
# Commands Used (Summary)
Purpose	Command<br>
Check IPv4 details	ipconfig /all<br>
Check IPv6 details	ipv6config /all<br>
Ping test (IPv4/IPv6)	ping <IP><br>
Trace path (IPv4/IPv6)	tracert <IP><br>
________________________________________<br>
# Verification & Testing
• Successful ping replies indicate proper dual-stack connectivity.<br>
• Trace route confirms correct path through routers R1–R2–R3.<br>
________________________________________
# Output (Attach Screenshots)
• ipconfig /all and ipv6config /all output for both PCs.<br>

## ipconfig and ipv6congig output for PC1 :
<img width="811" height="1042" alt="Screenshot 2026-12-08 174815" src="https://github.com/user-attachments/assets/330bfac3-2aa9-4699-a42d-6d1a74d91324" />

## ipconfig and ipv6congig output for PC2 :
<img width="762" height="1035" alt="Screenshot 2026-12-08 174826" src="https://github.com/user-attachments/assets/14c12ae6-e1cd-4928-be78-08c7f8d5d264" />


• Ping results for IPv4 and IPv6.<br>

## Ping results for IPv4 and IPv6 in PC1 :
<img width="652" height="418" alt="Screenshot 2026-12-08 174857" src="https://github.com/user-attachments/assets/8123e07c-e201-4fd9-9317-5785c1ad00e7" />


## Ping results for IPv4 and IPv6 in PC2 :
<img width="640" height="425" alt="Screenshot 2026-12-08 174843" src="https://github.com/user-attachments/assets/82fd17a7-a9f4-4ff2-bb2d-9512d4dd7f9d" />

• Traceroute results showing intermediate hops.<br>

<img width="596" height="342" alt="Screenshot 2026-12-08 174911" src="https://github.com/user-attachments/assets/05ed0758-78b6-44e2-95d9-06797b02e956" />

<img width="697" height="342" alt="Screenshot 2026-12-08 174920" src="https://github.com/user-attachments/assets/39400727-c746-43b6-8df0-2934453664f0" />

<img width="1917" height="1078" alt="Screenshot 2026-12-08 174945" src="https://github.com/user-attachments/assets/81863f56-59ff-4f2e-ac97-979a1b73c6b0" />

________________________________________
# Result
The dual-stack IPv4 and IPv6 addressing scheme was successfully verified. Both addressing types achieved full connectivity between PC1 and PC2 through multiple routers, confirming correct configuration and routing.

