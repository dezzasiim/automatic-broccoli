# Nmap Enumeration Lab Notes

## Lab Goal
Practice using Nmap to discover live hosts, detect open ports, enumerate services, identify operating systems, adjust scan timing, and run aggressive/script scans.

## Environment
- VM: Kali
- Tool: Nmap
- Target list file: `tl`
- Output files: `.nmap` scan results

## What I Practiced
- Creating a target list from ping sweep results
- Reading targets from a file with `-iL`
- SYN scanning with `-sS`
- Fast scans with `-F`
- Service enumeration with `-sV`
- UDP scanning with `-sU`
- OS detection with `-O`
- Timing templates with `-T5`
- Aggressive scanning with `-A`
- Script scanning with `-sC`
- Saving normal output with `-oN`
- Saving all output formats with `-oA`

## Key Commands

```bash
grep "Nmap scan report for" pingsweep.nmap | awk '{print $5}' | awk '!/\.66$/' > tl

nmap -iL tl -sV -F -oN target_services.nmap
grep open target_services.nmap
nmap -iL tl -p 53 -sU -sV -oN target_UDPscan.nmap
nmap -iL tl -O -F -oN target_OSes.nmap
nmap -iL tl -sS -F -T5 -oN target_T5scan.nmap
nmap -iL tl -A -oN target_Ascan.nmap
nmap -iL tl -sC -oN target_scriptscan.nmap
```
Things I Learned

The biggest lesson was that Nmap flags must match the task exactly. A scan can appear to work, but still not be the cleanest answer to the requirement.

I also learned that many Linux tools loop through text automatically. For example, grep and awk process files line by line, so I do not always need to write a visible loop.

Another important lesson was the difference between similar-looking flags:

-iL means read targets from a list file
-O means OS detection
-oN means normal output
-sS means SYN scan
-sV means service/version detection
-sU means UDP scan
-sC means default script scan
-A means aggressive scan
Mistakes and Corrections

I confused -iL with -il. The correct target list flag is uppercase L.

I also confused OS detection with output syntax. OS detection is -O, not -oS.

Reflection

This lab took longer than expected, but the time investment was useful. I used the lab to build stronger command-line memory, especially around Nmap syntax and scan flags.

The main point was not just completing the lab. The point was learning how to document what I tried, where I got stuck, what finally clicked, and how to improve my methodology.



