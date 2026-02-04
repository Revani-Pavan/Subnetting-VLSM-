# Subnetting-VLSM-

What is VLSM (Variable Length Subnet Mask)?

VLSM (Variable Length Subnet Masking) is a subnetting technique that allows you to use different subnet masks within the same network, based on the actual number of hosts required in each subnet.

Instead of giving every LAN the same subnet size, VLSM lets you:

Allocate larger subnets to LANs with more hosts

Allocate smaller subnets to LANs with fewer hosts

Minimize IP address wastage

In this topology, each LAN has different host requirements, which makes VLSM the correct and efficient choice.

2️Why VLSM is Better Than FLSM

FLSM (Fixed Length Subnet Mask)

Same subnet mask for all networks

Based on the largest LAN

Leads to huge IP wastage for smaller LANs

Example here:

Largest LAN needs 64 hosts

FLSM would force every LAN to use a /26

Small LANs (9 or 14 hosts) would waste many IPs 

VLSM Advantages

Each LAN gets exactly what it needs

Efficient IP utilization 

Supports scalable and real-world networks

Essential for enterprise and ISP designs

 That’s why VLSM is used in this design instead of FLSM.

 VLSM Subnetting for 192.168.0.0/24
<img width="1387" height="890" alt="image" src="https://github.com/user-attachments/assets/f3e3bb3d-6055-42eb-87e0-78eb6fd7a2ce" />



We subnet from largest to smallest:

Network	Hosts Needed	Subnet	Mask

LAN2	64	192.168.0.0	/25

LAN1	45	192.168.0.128	/26

LAN3	14	192.168.0.192	/28

LAN4	9	192.168.0.208/28

R1–R2	2	192.168.0.224/30

IP Address Assignment Rules (Given)

First usable IP → PC

Last usable IP → Router interface

 IP Address Configuration

🔹 LAN2 (64 hosts – SW2 – PC2)

Network: 192.168.0.0/25

PC2: 192.168.0.1
<img width="1374" height="1291" alt="image" src="https://github.com/user-attachments/assets/4c2db3d0-2bbf-4b8a-a93c-0bb8846da15c" />
<img width="1389" height="1245" alt="image" src="https://github.com/user-attachments/assets/51b2bea7-0d16-489a-bd1e-8015e85ea0be" />



R1 G0/1: 192.168.0.126
<img width="1309" height="844" alt="image" src="https://github.com/user-attachments/assets/2918cfd7-bf81-4b16-ac45-47de2ab99099" />



🔹 LAN1 (45 hosts – SW1 – PC1)

Network: 192.168.0.128/26

PC1: 192.168.0.129
<img width="1349" height="1262" alt="image" src="https://github.com/user-attachments/assets/b2feb307-f1e7-4bcf-9b24-7bf60f4aaf30" />
<img width="1367" height="1241" alt="image" src="https://github.com/user-attachments/assets/93573835-1188-40e3-a1a3-8a752054ebc5" />

R1 G0/0: 192.168.0.190
<img width="1823" height="1188" alt="image" src="https://github.com/user-attachments/assets/cf4e7de1-295e-4a5b-b703-7717b2b42ef0" />


🔹 LAN3 (14 hosts – SW3 – PC3)

Network: 192.168.0.192/28

PC3: 192.168.0.193
<img width="1340" height="1256" alt="image" src="https://github.com/user-attachments/assets/f2fa5589-f60d-4254-ad5a-d5412eaf635a" />


R2 G0/0: 192.168.0.206
<img width="1259" height="539" alt="image" src="https://github.com/user-attachments/assets/d4159c7b-ad67-4239-b02c-e882c42ee95b" />



🔹 LAN4 (9 hosts – SW4 – PC4)

Network: 192.168.0.208/28

PC4: 192.168.0.209
<img width="1361" height="1258" alt="image" src="https://github.com/user-attachments/assets/328bae9b-0045-4c8d-84aa-0ce12a8e4886" />
<img width="1330" height="1302" alt="image" src="https://github.com/user-attachments/assets/9fc5a2e6-70ae-4009-ba99-14d283ac7afe" />


R2 G0/1: 192.168.0.222
<img width="1294" height="745" alt="image" src="https://github.com/user-attachments/assets/1a1f9f44-2ee5-4b63-9dc2-d8580271f4db" />


🔹 Point-to-Point Link (R1 ↔ R2)

Network: 192.168.0.224/30

R1 G0/0/0: 192.168.0.225
<img width="1281" height="866" alt="image" src="https://github.com/user-attachments/assets/212bfab3-303c-4629-bf30-08da7caa70e3" />



R2 G0/0/0: 192.168.0.226
<img width="1264" height="921" alt="image" src="https://github.com/user-attachments/assets/451d5bef-566e-420e-a1a4-c0bd53ac53ba" />



 Static Routing Configuration
Static Routes on R1
ip route 192.168.0.192 255.255.255.128 192.168.0.226
ip route 192.168.0.208 255.255.255.240 192.168.0.226
<img width="2177" height="166" alt="image" src="https://github.com/user-attachments/assets/5669c6d1-1391-4af6-bb15-60ef1c157745" />
<img width="1913" height="139" alt="image" src="https://github.com/user-attachments/assets/0728558e-46ba-461c-b44b-b3b5afbf2a13" />


📌 Static Routes on R2
ip route 192.168.0.0 255.255.255.128 192.168.0.225
ip route 192.168.0.128 255.255.255.192 192.168.0.225
<img width="1219" height="384" alt="image" src="https://github.com/user-attachments/assets/dcb38aca-807c-43d0-b27b-d9dec54ce963" />

Pinging All PCs from One PC

From PC1, run:

ping 192.168.0.129
ping 192.168.0.193
ping 192.168.0.209
<img width="1978" height="528" alt="image" src="https://github.com/user-attachments/assets/d326effa-97c3-4bf1-81ee-fadbe80a0c25" />

<img width="2303" height="1387" alt="image" src="https://github.com/user-attachments/assets/bed64549-4fcf-40c3-bb17-c440344ace4b" />



✅ All pings are succeed, confirming:

Correct VLSM design

Proper IP addressing

Static routing is working

End-to-end connectivity achieved

🔚 Final Outcome

This lab successfully demonstrates:

Why VLSM is essential

How it is superior to FLSM

Real-world subnet planning

