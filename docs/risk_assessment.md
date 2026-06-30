# Threat Intelligence Business Justification (ISO Control A.5.7)

## 1. Objective
To deploy an active deception control capable of intercepting, logging, and analyzing automated brute-force attacks and manual post-compromise reconnaissance sequences without risking internal assets.

## 2. Containment & Deception Mechanics
The honeypot architecture relies on a fully simulated Python-based environment rather than a raw Linux kernel terminal shell. 
* Attackers are dropped into a fake filesystem environment (`root@svr04:~#`).
* Built-in commands mimic standard Linux binaries (e.g., `ls`, `whoami`, `cat`) but prevent system changes or external network pivoting.
* Commands trying to probe genuine system properties fail gracefully or return randomized fake strings.