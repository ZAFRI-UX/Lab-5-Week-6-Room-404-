# TryHackMe: Room 404 — Byte Lotus Guest Platform Walkthrough

**Lab 5 — Vulnerable Machine Walkthrough**

| | |
|---|---|
| **Name** | Muhammad Imran Zafri bin Mohd Suhaini |
| **Student ID** | 52215226113 |

> **Note on scope:** this room's objective (per the TryHackMe brief) is a single flag recovered through an exposed `.git` directory — there is no separate root/system-shell objective on this target. If the course brief for Lab 5 expects a privilege-escalation-to-root step in addition to this, that step is not covered here and would need to be identified from the actual room/brief and added separately.

## Lab Details

| Field | Value |
|---|---|
| Lab | Lab 5 - TryHackMe Vulnerable Machine |
| Room | Room 404 (Hacker Holidays: Day 2) |
| Room URL | https://tryhackme.com/room/room404 |
| Category / Difficulty | Web, Very Easy (30 points) |
| Target | Lab machine: `10.48.190.27:8080` (Flask / Werkzeug 3.0.1, Python 3.12.3) |
| Attacker machine | TryHackMe AttackBox, then own Kali Linux via OpenVPN |
| Flag captured | `THM{byt3_l0tus_n3v3r_f0rg3ts}` |

## 1. Target Overview

The target is the 'Byte Lotus' guest-experience web platform, reachable at `10.48.190.27` on port `8080`. The room briefing hints that the platform was launched in a hurry, and that "the night-shift developer shipped more than the website" — a strong clue that something besides the public site is exposed on the server.

![Figure 1: Active machines panel showing the AttackBox and lab machine IP addresses](evidence/fig01-active-machines-panel.png)
*Figure 1: Active machines panel showing the AttackBox and lab machine IP addresses*

![Figure 2: Room 404 briefing — category Web, difficulty Very Easy, target http://10.48.190.27:8080](evidence/fig02-room404-briefing.png)
*Figure 2: Room 404 briefing — category Web, difficulty Very Easy, target http://10.48.190.27:8080*

![Figure 3: Flag answer box, format THM{...}](evidence/fig03-flag-answer-box.png)
*Figure 3: Flag answer box, format THM{...}*

## 2. Methodology

The engagement followed a standard black-box web methodology:

1. **Reconnaissance** — identify the web server and technology stack (`curl -I`).
2. **Enumeration** — discover hidden files and directories (`gobuster`).
3. **Vulnerability identification** — an exposed `.git` directory was found, which can leak full source code and commit history.
4. **Exploitation** — manually confirm the `.git` exposure, then dump the full repository with `git-dumper`.
5. **Post-exploitation / loot analysis** — inspect git commit history for sensitive data removed from the live site.
6. **Environment setup** — connected directly from a personal Kali VM via OpenVPN so that `git-dumper` could be installed and run against the target.
7. **Flag capture** — retrieved from a git commit diff that had staged, then supposedly removed, a flag string before launch.

**Tools used:** `curl`, `gobuster`, `wget`, `git`, [`git-dumper`](https://github.com/arthaud/git-dumper), OpenVPN.

## 3. Step-by-Step Walkthrough

### Step 1 — Fingerprinting the target

The engagement started with a quick fingerprint of the web server using `curl -I http://10.48.190.27:8080`, to confirm the target was reachable and identify the technology stack. The response — `HTTP/1.1 200 OK` with `Server: Werkzeug/3.0.1 Python/3.12.3` — confirmed a Flask (Python) web application.

![Figure 4: curl -I response confirming a Werkzeug/Flask (Python) web application](evidence/fig04-curl-fingerprint-werkzeug.png)
*Figure 4: curl -I response confirming a Werkzeug/Flask (Python) web application*

### Step 2 — Checking available enumeration tools and wordlists

Before scanning, the available tooling on the machine was checked with `which gobuster dirb wfuzz ffuf nikto`. All five were already present, so `gobuster` was selected for directory enumeration. Available wordlists were then listed with `ls /usr/share/wordlists/`.

![Figure 5: Wordlists available (SecLists, dirb, dirbuster, rockyou.txt, etc.)](evidence/fig05-wordlists-available.png)
*Figure 5: Wordlists available (SecLists, dirb, dirbuster, rockyou.txt, etc.)*

### Step 3 — Directory enumeration with gobuster

`gobuster` was run against the target root with the dirb common wordlist and common web extensions:

```
gobuster dir -u http://10.48.190.27:8080 -w /usr/share/wordlists/dirb/common.txt -x html,txt,json
```

The scan returned a single hit — `/.git/HEAD` responded with HTTP 200 — a strong indicator that the application's `.git` directory (version-control metadata) was exposed on the live web server, which should never be publicly accessible.

![Figure 6: gobuster finds /.git/HEAD with Status 200](evidence/fig06-gobuster-git-head-200.png)
*Figure 6: gobuster finds /.git/HEAD with Status 200*

### Step 4 — Confirming the .git exposure manually

Running `curl http://10.48.190.27:8080/.git/HEAD` returned `ref: refs/heads/main`, confirming the file was genuine git metadata and that the live branch was `main`.

![Figure 7: curl confirms .git/HEAD points to refs/heads/main](evidence/fig07-curl-git-head-refs-main.png)
*Figure 7: curl confirms .git/HEAD points to refs/heads/main*

### Step 5 — Setting up a personal attacking machine over OpenVPN

To get full, unrestricted internet access for tooling (needed for the `git-dumper` step below), the engagement moved from the browser-based TryHackMe AttackBox to a personal Kali Linux VM connected directly over TryHackMe's OpenVPN. The OpenVPN profile was generated and downloaded from the TryHackMe account settings (Access > VM and VPN Settings > OpenVPN).

![Figure 8: TryHackMe 'VM and VPN Settings' page, used to generate the personal OpenVPN profile](evidence/fig08-thm-vpn-settings-page.png)
*Figure 8: TryHackMe 'VM and VPN Settings' page, used to generate the personal OpenVPN profile*

Running `sudo openvpn --config ~/Desktop/ap-south-1-imranbonbon4-regular.ovpn` brought the tunnel up (`tun0`, `192.168.129.120/18`) with a route to the `10.48.0.0/12` lab network, shown by the "Initialization Sequence Completed" message.

![Figure 9: 'Initialization Sequence Completed' - VPN tunnel established](evidence/fig09-openvpn-init-sequence-completed.png)
*Figure 9: 'Initialization Sequence Completed' — VPN tunnel established*

Connectivity to the lab machine was then confirmed directly from the personal Kali VM with `ping -c 4 10.48.190.27` and `curl -I http://10.48.190.27:8080`, both succeeding with 0% packet loss and HTTP 200 respectively.

![Figure 10: Successful ping (0% packet loss) and HTTP 200 response from the personal Kali machine](evidence/fig10-ping-curl-success-personal-kali.png)
*Figure 10: Successful ping (0% packet loss) and HTTP 200 response from the personal Kali machine*

### Step 6 — Dumping the repository and recovering the flag

With full internet access available, the exposed `.git` directory was dumped using `git-dumper`, a tool that reconstructs a full working repository and commit history from a web-exposed `.git` folder.

| Command | What it does | What to look for |
|---|---|---|
| `git clone --depth 1 https://github.com/arthaud/git-dumper.git` | Downloads the git-dumper tool from its public GitHub repository (latest snapshot only). | A new `git-dumper` folder in the current directory. |
| `cd git-dumper && pip install -r requirements.txt --break-system-packages` | Installs the Python libraries git-dumper needs. | Pip finishing without errors. |
| `python3 git_dumper.py http://10.48.190.27:8080/.git/ ~/room404` | Requests the objects, refs and packs listed inside the exposed `.git` folder and rebuilds a full working repository in `~/room404`. | A list of downloaded files, then the project files appearing in `~/room404`. |
| `cd ~/room404 && ls -la` | Lists the rebuilt project, including hidden files. | `app.js`, `index.html`, `README.md` and a `.git` folder. |
| `git log --all --oneline` | Lists every commit on every branch, one line each. | Commit `0f13550` — "initial Byte Lotus guest platform". |
| `git log --all -p \| grep -i -E "flag\|secret\|password\|api_key\|token"` | Prints the full diff of every commit and filters it for common sensitive keywords. | The added line `+Staging flag (remove before launch): THM{...}`. |
| `git show 0f13550` | Shows that one commit in full (message, author and exact file changes), to confirm which file the flag came from. | The flag line inside the commit's diff. |

Listing the recovered files and the commit history revealed the flag directly in the diff of the very first commit, `0f13550` ("initial Byte Lotus guest platform"), which contained the line `+Staging flag (remove before launch): THM{byt3_l0tus_n3v3r_f0rg3ts}`.

![Figure 11: git-dumper output - recovered files and the flag visible in the commit diff](evidence/fig11-git-dumper-output-flag-found.png)
*Figure 11: git-dumper output — recovered files (app.js, index.html, README.md, .git) and the flag visible in the commit diff*

> **Note:** git-dumper only works because the web server exposes the `.git` folder; it uses the same requests a browser would, then reassembles the files locally.

### Step 7 — Submitting the flag

The recovered flag, `THM{byt3_l0tus_n3v3r_f0rg3ts}`, was copied exactly as printed and entered into the answer box on the Room 404 page (format `THM{...}`) to complete the task.

## 4. Flag

| Field | Value |
|---|---|
| Flag | `THM{byt3_l0tus_n3v3r_f0rg3ts}` |
| Location found | Git commit `0f13550` ("initial Byte Lotus guest platform"), recovered via exposed `/.git/` directory |
| Root cause | The developer committed a staging/test flag, later removed it from the live `index.html`, but left the `.git` metadata folder reachable over HTTP — so the old commit (and the flag inside it) could still be reconstructed |

## 5. Root Cause & Remediation

- **Root cause:** the web server's document root included the project's `.git` directory, and no server rule blocked requests to dotfiles/`.git` paths, so git internals (`HEAD`, `config`, `objects`) were served like any other static file.
- **Impact:** anyone can rebuild the entire commit history of the application, including secrets, credentials, or data that were committed and later "removed" — removal in a later commit does not delete the data from history.
- **Fix 1:** block access to dotfiles and version-control directories at the web server/reverse proxy level (e.g. deny `/\.git/`, `/\.env`, `/\.svn/`).
- **Fix 2:** never deploy the `.git` directory to a production web root — deploy only the built/exported artifact, not the full working copy.
- **Fix 3:** scrub secrets from git history entirely (e.g. `git filter-repo` or BFG Repo-Cleaner) rather than relying on a later commit to "remove" them — a later commit only hides the data from the current checkout, not from history.
- **Fix 4:** rotate any credential or token that was ever committed, even if later removed, since history exposure should be treated as a full compromise of that secret.

## 6. References

| No. | Reference |
|---|---|
| 1 | TryHackMe. Room 404 - Hacker Holidays 2026, Day 2 ("The Byte Lotus"). https://tryhackme.com/room/hh-room404-804573bf |
| 2 | OWASP ZAP Project. Alert 41 - Source Code Disclosure - Git, mapped to CWE-541. https://www.zaproxy.org/docs/alerts/41/ |
| 3 | MITRE. CWE-541: Inclusion of Sensitive Information in an Include File. https://cwe.mitre.org/data/definitions/541.html |
| 4 | UK Government Cyber Security advisory. Git configuration exposure - causes, risks and fixes. https://www.security.gov.uk/?p=21918 |
| 5 | Reeves, O. (TheColonial) & Mehlmauer, C. (firefart). gobuster - directory/file enumeration tool. https://github.com/OJ/gobuster |
| 6 | Arthaud, M. git-dumper - tool for dumping a web-exposed .git repository. https://github.com/arthaud/git-dumper |
| 7 | OpenVPN Inc. OpenVPN 2.7 reference manual / community documentation. https://openvpn.net/community-docs/community-articles/openvpn-2-7-manual/ |
| 8 | Pallets Projects. Werkzeug documentation (the WSGI server/framework identified on the target). https://werkzeug.palletsprojects.com/ |
