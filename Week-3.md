## DNS Enumeration
DNS Enumeration allows for more reconnaissance information based on poorly configured DNS Servers or other important information such as naming schemes, Hostnames, IP resolutions, and hierarchical namespaces.

In the example below, we can see from DNS Enumeration that the network for 10.0.5.0/24 has TCP port 53 open:

![image](https://github.com/seabar24/SEC-335/assets/71162295/6172107d-be3e-469d-9ba0-5bebf1972882)

The script used for this output can be found here:

[portscanner2.sh](https://github.com/seabar24/SEC-335/blob/Home/portscanner.sh)

## DNS Reverse Lookup
We can force a DNS reverse lookup of the host we found from the DNS Enumeration. A zone transfer won't work due to the host that was found being a secured DNS Server. But we can force a specific dns server to nslookup our host.

Using the following script, we can test an entire network prefix against our host to try nslookup commands:

![image](https://github.com/seabar24/SEC-335/assets/71162295/14e8361f-35bc-47c5-b001-f085a1b30f3b)

The script used for this output can be found here:

[dns-resolver.sh](https://github.com/seabar24/SEC-335/blob/Home/dns-resolver.sh)

## Nmap
Similarly, we can use NMAP to find DNS Servers. Running the following command with these filters can find a DNS Server with the opened port as shown before and output it to a file:

```
sudo nmap -Pn 10.0.5.1-254 --open -p 53 -oG dns-server2.txt
```

Output:

![image](https://github.com/seabar24/SEC-335/assets/71162295/d1b8ddc1-219f-459f-ad80-b07fbb07d966)

- `Pn`: This option disables host discovery and treats all specified hosts as online.
- `open`: This option tells Nmap to show only open (responsive) ports in the output.
- `p`: Specifies the port to scan.
- `oG`: This option specifies the output format and file name.

The following nmap command will list out targets while specifying a dns server. In this example, we filter the naming scheme shown before to print relevant dns servers:
```
sudo nmap -sL 10.0.5.1-254 --dns-server 10.0.5.22 | awk '$5 ` /sh.*ire.org/ {print $5,$6}'
```

Output:

![image](https://github.com/seabar24/SEC-335/assets/71162295/d754950c-13d4-4aff-8384-ee73de97d818)

- `sL`: This option is used to perform a list scan. It doesn't send any packets to the target hosts but simply lists the hosts that would be scanned based on the specified target IP range.
- `dns-server`: This option specifies the DNS server to use for reverse DNS resolution.

## Zone Transfer
For the zone transfer, we will be using [dig](https://digi.ninja/projects/zonetransferme.php) which will output our results to a zt.txt file. We will then filter out the file to find hostnames and asscoiated IPs. 

First, use the following dig command to find the name servers. 

This is querying the DNS Server for 8.8.8.8 and finding the Name Server Records for the domain `zonetransfer.me`:
```
dig @8.8.8.8 +short NS zonetransfer.me
```

Output:

![image](https://github.com/seabar24/SEC-335/assets/71162295/6b621b5b-ad15-4ca9-a6e9-b8c8aa38a34e)

- `+short`: This option is used to display only the essential information in a concise format. Helps to simplify outputs.
- `NS`: This specifies the type of DNS record to query for. In this example, it's a Name Server (NS).

Then attempt doing the zone transfer with the two Name Servers:
```
dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt

dig axfr @nsztm2.digi.ninja zonetransfer.me >> zt.txt
```

- `axfr`: This specifies a DNS zone transfer. It is a mechanism for replicating the entire DNS database from one DNS server to another.
- `> zt.txt`: This redirects the standard output to a file named "zt.txt," overwriting the file if it already exists.
- `>> zt.txt`: This appends the standard output to the file "zt.txt," preserving any existing content in the file.

Then use this command to filter out the zt.txt file to get the hostname and associated IP:
```
cat zt.txt | awk '$4 ~ /^A$/ {print$1","$5}'
```

Output:

![image](https://github.com/seabar24/SEC-335/assets/71162295/b4b07eef-6745-49e2-add9-e88b9b321bb6)


## Reflection

This was definitely was a useful lab for learning about DNS Servers and finding hostnames as well as name schemes. These will help when trying to infiltrate a host based on insecure servers and where to find certain hostnames to what IP Address. Dig is a useful tool for doing DNS Queries and Zone Transfers.  