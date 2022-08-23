7.2.2.2 Stealth / SYN Scanning  

- SYN, or “stealth” scan 
- Sending SYN packets to various ports 

`sudo nmap -sS 10.11.1.220 `


7.2.2.4 UDP Scanning 

- Performing a UDP scan 

`sudo nmap -sU 10.11.1.115 `


7.2.2.5 Network Sweeping 

- Network sweeping 
- TCP ACK packet 
- ICMP timestamp


`nmap -sn 10.11.1.1-254 `\
`nmap -v -sn 10.11.1.1-254 -oG ping-sweep.txt `\
`grep Up ping-sweep.txt | cut -d " " -f 2 `\
`nmap -sT -A --top-ports=20 10.11.1.1-254 -oG top-port-sweep.txt `\


7.2.2.8 Nmap Scripting Engine (NSE) 

- NSE scripts

`nmap 10.11.1.220 --script=smb-os-discovery `\
`nmap --script=dns-zone-transfer -p 53 ns2.megacorpone.com `


7.3.1 Scanning for the NetBIOS Service 

- NetBIOS service
- SMB (TCP port 445)

`nmap -v -p 139,445 -oG smb.txt 10.11.1.1-254 `\
`sudo nbtscan -r 10.11.1.0/24`


7.3.2 Nmap SMB NSE Scripts 

- NSE scripts

`ls -l /usr/share/nmap/scripts/smb*`\
`nmap -v -p 139, 445 --script=smb-os-discovery 10.11.1.227`\
`nmap -v -p 139,445 --script=smb-vuln-ms08-067 --script-args=unsafe=1 10.11.1.5 `


7.4.1 Scanning for NFS Shares 


`nmap -v -p 111 10.11.1.1-254 `\
`nmap -sV -p 111 --script=rpcinfo 10.11.1.1-254 `


7.4.2 Nmap NFS NSE Scripts 

- NSE scripts

`ls -l /usr/share/nmap/scripts/nfs* `

`nmap -p 111 --script nfs* 10.11.1.72`


`mkdir home `\
`sudo mount -o nolock 10.11.1.72:/home ~/home `\
`cd home/ && ls`


`cd marcus `
`ls -la `

`sudo adduser pwn `\


`sudo sed -i -e 's/1001/1014/g' /etc/passwd `\
`cat /etc/passwd | grep pwn `\
`su pwn `


7.5 SMTP Enumeration 

- SMTP

`nc -nv 10.11.1.217 25 `\
`(UNKNOWN) [10.11.1.217] 25 (smtp) open `


`#!/usr/bin/python `\
`import socket `\
`import sys `\
`if len(sys.argv) != 2:`\
`print "Usage: vrfy.py "`\
`sys.exit(0) `

`# Create a Socket `\
`s = socket.socket(socket.AF_INET, socket.SOCK_STREAM) `

`# Connect to the Server `\
`connect = s.connect(('10.11.1.217',25)) `

`# Receive the banner `\
`banner = s.recv(1024) `\
`print banner `

`# VRFY a user `\
`s.send('VRFY ' + sys.argv[1] + '\r\n') `\
`result = s.recv(1024) `\
`print result `

 
`# Close the socket `\
`s.close() `


7.6 SNMP Enumeration 

 

- Simple Network Management Protocol (SNMP) is not well-understood 

- This often results in SNMP misconfigurations 

- Which can result in significant information leakage 

- SNMP is based on UDP 

 

 

7.6.1 The SNMP MIB Tree  

- SNMP Management Information Base (MIB) is a database  

- Containing information related to network management 


`1.3.6.1.2.1.25.1.6.0 System Processes `

`1.3.6.1.2.1.25.4.2.1.2 Running Programs `

`1.3.6.1.2.1.25.4.2.1.4 Processes Path `

`1.3.6.1.2.1.25.2.3.1.4 Storage Units `

`1.3.6.1.2.1.25.6.3.1.2 Software Name `

`1.3.6.1.4.1.77.1.2.25 User Accounts `

`1.3.6.1.2.1.6.13.1.3 TCP Local Ports `

 
7.6.2 Scanning for SNMP 

 
- To scan for open SNMP ports, we can run nmap 

 
`sudo nmap -sU --open -p 161 10.1.1.1-254 -oG open-snmp.txt `
 
`onesixtyone -c community -i ips `


7.6.3.1 Enumerating the Entire MIB Tree 

- Using some of the MIB list provided can attempt to enumerate their corresponding values 

`snmpwalk -c public -v1 -t 10 10.11.1.14 `

`snmpwalk -c public -v1 10.11.1.14 1.3.6.1.4.1.77.1.2.25 `


7.6.3.3 Enumerating Running Windows Processes  

- This example enumerates the running Windows processes 

`snmpwalk -c public -v1 10.11.1.73 1.3.6.1.2.1.25.4.2.1.2 `



7.6.3.4 Enumerating Open TCP Ports 

- This example enumerates the open TCP ports 

`snmpwalk -c public -v1 10.11.1.14 1.3.6.1.2.1.6.13.1.3 `


7.6.3.5 Enumerating Installed Software 

 - This example enumerates installed software 

`snmpwalk -c public -v1 10.11.1.50 1.3.6.1.2.1.25.6.3.1.2 `


8.3 Vulnerability Scanning with Nmap 

- NSE scripts useful 
- Directory has  /usr/share/nmap/scripts/ 

`cd /usr/share/nmap/scripts/ `

`head -n 5 script.db Entry { filename = "acarsd-info.nse", categories = { "discovery", "safe", } } Entry { filename = "address-info.nse", categories = { "default", "safe", } } Entry { filename = "afp-brute.nse", categories = { "brute", "intrusive", } } Entry { filename = "afp-ls.nse", categories = { "discovery", "safe", } } Entry { filename = "afp-path-vuln.nse", categories = { "exploit", "intrusive", "vuln", `

`cat script.db | grep '"vuln"\|"exploit"' Entry { filename = "afp-path-vuln.nse", categories = { "exploit", "intrusive", "vuln", Entry { filename = "clamav-exec.nse", categories = { "exploit", "vuln", } } Entry { filename = "distcc-cve2004-2687.nse", categories = { "exploit", "intrusive", " Entry { filename = "ftp-proftpd-backdoor.nse", categories = { "exploit", "intrusive", Entry { filename = "ftp-vsftpd-backdoor.nse", categories = { "exploit", "intrusive", " `


`sudo nmap --script vuln 10.11.1.10 `
