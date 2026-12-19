# Defense-in-Depth Strategies to Secure Network Assets

Defense-in-depth is a cybersecurity strategy where multiple defensive controls are layered to protect network assets. In this lab, I fixed an overly permissive firewall rule in pfSense, configured Snort as a NIDPS and a HIDS, and tested both with simulated attack traffic from Kali Linux.

## Tools Used

- pfSense (open-source virtual router and firewall)
- Snort (NIDS/NIDPS on pfSense and HIDS on WebServer02)
- Kali Linux and Nmap (attack simulation)
- Netcat and SSH tunneling

## What I Did

**Part 1: Update Firewall Rules**
- Reviewed the DMZ firewall rules in pfSense and found that the DMZ was allowed to access the LAN.
- Created a block rule that denies DMZ traffic to the LAN net.
- Added a Snort interface on the DMZ, enabled the Balanced IPS policy, and turned on `emerging-scan.rules`.
- Configured Snort as a HIDS on WebServer02 and wrote custom rules in `/etc/snort/rules/local.rules`.

**Part 2: Validate IDS Security Controls**
- Ran an aggressive Nmap scan from Kali, connected to WebServer01 over SSH, and built an SSH tunnel through it.
- Viewed the "Attempted Information Leak" alerts in Snort and the ICMP alerts on WebServer02.
- Re-enabled the "Deny DMZ to LAN" rule and turned on Block Offenders. The Kali IP address was blocked and the Nmap scan no longer worked.
- Tested IPS mode on the HIDS. Snort could not drop or reject the pings because it was running in passive mode.

**Part 3: Identify and Suppress False Positives**
- Created a suppression list for the `http_inspect` alerts that were unusual but not malicious.

## Key Commands

Test the Snort configuration and save the output:

```
sudo snort -T -i ens192 -c /etc/snort/snort.conf &> testSnortConfig.out
```

Make a local copy of the Snort configuration file:

```
sudo cp -p /etc/snort/snort.conf /etc/snort/snort.local.conf
```

Edit the local rules:

```
sudo vi /etc/snort/rules/local.rules
```

## Key Takeaways

- Misconfigured firewall rules can let attackers move from the DMZ into the internal LAN, even in a complicated network architecture.
- An IPS with Block Offenders can automatically stop an attacker after the detection system flags them.
- Snort cannot drop packets in passive mode. It has to run inline to act as a true HIPS.
- Suppression lists reduce false positives so real attacks are not buried under unnecessary alerts.
- No single control can protect a network on its own. Firewalls, network segmentation, and IDS/IPS tools must be layered together and tuned regularly.

## Author

Saminur Karim, Cybersecurity Systems major at St. John's University

- GitHub: [karimsaminur123](https://github.com/karimsaminur123)
- LinkedIn: [Saminur Karim](https://www.linkedin.com/in/saminur-karim-46bb65306)
- Medium: [@karimsaminur123](https://medium.com/@karimsaminur123)
