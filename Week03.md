# Week03 Network Technologies
## Task 2 – View Your Addresses
Step 1. Open PowerShell
Press Windows + X → Terminal (PowerShell).
Run:
ipconfig /all
Get-NetIPConfiguration
Step 2. Identify addresses
IPv4 Address	Your computer's address on the local network
Subnet Mask	Identifies the network portion and host portion of the IPv4 address
Default Gateway	IP address of your local router
DNS Server	Server that translates domain names into IP
<img width="1020" height="680" alt="week3 task 2" src="https://github.com/user-attachments/assets/22db7686-e9e5-47bb-b27d-8662aad4db6d" />

## Task 3 – Ping your router
Replace the example IP below with your actual Default Gateway:
ping 192.168.0.1
To send 20 packets:
ping -n 20 192.168.0.1
Step 3. Understand the results
Example output (illustrative only):
Packets: Sent = 20, Received = 20, Lost = 0 (0% loss)
Minimum = 1ms, Maximum = 5ms, Average = 2ms
Record the three values from your actual output:
Measurement	Your result
Minimum delay	___ ms
Average delay	___ ms
Maximum delay	___ ms
Packet loss	___ %
<img width="1003" height="632" alt="week3 task 3" src="https://github.com/user-attachments/assets/48b54347-a9c8-4f45-a771-0cbf5cc72722" />
Step 4. Factors affecting delay
1. Network congestion: Multiple devices using the same network can increase delay.
2. Wi-Fi signal strength: Weak signals or physical obstacles can increase latency.
3. Distance: Greater distance between devices can increase transmission time.
4. Router performance: Heavy router processing or limited hardware resources can cause delay
## Task 4 – Ping Your OpenWRT Linux Server
Step 1. Start OpenWRT in VirtualBox
1. Open Oracle VirtualBox.
2. Select your OpenWRT virtual machine.
3. Click Start.
4. Log in to the OpenWRT terminal.
Step 3. Start packet capture on OpenWRT
If OpenWRT has tcpdump installed, run:
tcpdump -i any -w /tmp/week3-task4-ping.pcap icmp
This command:
- tcpdump – Captures network packets.
- -i any – Captures packets on available interfaces.
- -w – Saves captured packets to a file.
- icmp – Filters ICMP packets, including ping requests and replies.
Keep the capture running.
Step 4. Ping OpenWRT from Windows
Open another PowerShell window on your Windows computer.

Run:
ping -n 10 YOUR_OPENWRT_IP
Replace YOUR_OPENWRT_IP with the IPv4 address identified in Step 2.

For example:
ping -n 10 192.168.1.100
The example is not necessarily your server's IP.


