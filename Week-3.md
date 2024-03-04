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

- `Pn`: 

## Zone Transfer

## Reflection