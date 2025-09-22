# intern-project-1

NOTE   ---->>_ before doing these task we need tools like NMAP & wireshark _  
    we can download these freely from their own websites.

_Scan Your Local Network for Open Ports__
by using nmap 
1. type the command " ipconfig " to get ipadress.
2. now, we can ip adress we can see the ip range there according to your details .
3. now,  scan for TCP SYN on that ip to get open ports.
4. the command for scan is  " namp -sS <target ip > " .
5. i didnt get any open port on my ip  .


_BY USING WIRESHARK WE CAN CAPTURE & ANALYZE THE PACKETS _

A Wireshark capture file, once loaded, presents the data through a three-pane window, each offering a different perspective on the network traffic.   

The Packet List pane, located at the top, provides a high-level summary of all captured packets in chronological order. This view includes several key columns:   

No.: The chronological packet number.   

Time: The timestamp, showing how long after the capture started the packet was recorded.   

Source: The address (IPv4 or IPv6) of the system that sent the packet.   

Destination: The address of the packet's intended recipient.   

Protocol: The specific protocol the packet belongs to, such as TCP, UDP, HTTP, or DNS.   

Length: The size of the packet in bytes.   

Info: A brief description of the packet's contents.   



1. first open the wireshark in device we can see some commands in top on thet we have " capture " command.
2. we can capture the packets optinally to analyze by "" for example open any website in browser we get lot of packets "".
3. basically we can see TCP (TRANSMISSION CONTROL PROTOCOL) AND UDP (USER DATAGRAM PROTOCOL).
4. Open the packet and analyze the packet in that packet we can see -
    ip adress
   destination adress
   ports
   time'
   services etc.,


 ---->> COMMON PORTS RUNNING ON THESE PORTS IS :

While many well-known services use TCP, a number of essential network functions rely on UDP. Some of the most common services that use UDP include:

DNS (Domain Name System): Used to translate human-readable hostnames into IP addresses.   

DHCP (Dynamic Host Configuration Protocol): Assigns IP addresses to devices on a network.   

NTP (Network Time Protocol): Synchronizes computer clocks across a network.   

TFTP (Trivial File Transfer Protocol): A simple file transfer protocol that uses UDP.   

Syslog: A protocol for collecting and organizing log files from various network devices.   


---->> OPEN PORTS AND THEIR RISKS

An open port is a logical endpoint on a system where a service or application is actively listening for and accepting incoming connections. For a device to function on a network, it must have ports open to provide services, such as a web server on port 80 or 443. This state is the primary objective of a port scan, as it confirms that a service is ready to interact.

The primary risks associated with open ports include:

Exploiting Exposed Services: An open port indicates a running service that could have known vulnerabilities. Attackers can exploit these flaws to gain unauthorized access. For example, the WannaCry ransomware attack spread by exploiting a vulnerability in the Server Message Block (SMB) protocol on port 445.   

Brute-Force Attacks: Services exposed on open ports, such as SSH (port 22) or Remote Desktop Protocol (RDP) on port 3389, are common targets for brute-force attacks where attackers systematically guess login credentials.   

Application-Layer Attacks: Web services on ports 80 (HTTP) and 443 (HTTPS) are susceptible to attacks that target flaws in the application code, such as SQL injection and cross-site scripting (XSS). These attacks manipulate web application inputs to steal data or gain control.   

Denial-of-Service (DoS) Attacks: Open ports can be used to launch DoS attacks, which overwhelm a system with excessive traffic to disrupt its services and make it unavailable to legitimate users.   

Malware Distribution: Open ports can serve as a conduit for attackers to infiltrate a network and distribute malicious software like trojans or ransomware.   

Information Gathering: Attackers often use port scanning as a reconnaissance technique to identify open ports and map out a network's potential entry points before launching a more targeted attack.   


