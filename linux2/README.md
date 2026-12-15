# Linux 2 Course Notes

National Quemoy University · Fall 2026 · September 8–December 22

These notes follow the Tuesday class schedule, starting on September 8. Weekly topics come from the Telegram class export. Review exercises expand on the topics from that week. The export covers classes through December 15 and contains paths to the original classroom photos. The Final Exam section covers Weeks 15–16 and records what I completed in the first session.

## Contents

| Week | Date | Topic |
| --- | --- | --- |
| [Week 01](#week-01) | Sep 8 | Linux lab setup, permissions, and standard streams |
| [Week 02](#week-02) | Sep 15 | SSH, hostnames, and key-based authentication |
| [Week 03](#week-03) | Sep 22 | User accounts, sudo, mounting, and Apache |
| [Week 04](#week-04) | Sep 29 | ngrok, file links, and file attributes |
| [Week 05](#week-05) | Oct 6 | LAMP, PHP database access, and permissions |
| [Week 06](#week-06) | Oct 13 | Apache WebDAV, client mounts, and GCP |
| [Week 07](#week-07) | Oct 20 | TigerVNC, remote desktops, and WebSocket |
| [Week 08](#week-08) | Oct 27 | Midterm and review of Chapters 5–7 |
| [Week 09](#week-09) | Nov 3 | AWS EC2, security groups, and Apache |
| [Week 10](#week-10) | Nov 10 | Flask, uv, LINE webhooks, and Gemini |
| [Week 11](#week-11) | Nov 17 | DNS, HTTPS, Cloudflare, and NFS |
| [Week 12](#week-12) | Nov 24 | LINE push messages, SMTP, and WireGuard |
| [Week 13](#week-13) | Dec 1 | FRP and Cloudflare Email Routing |
| [Week 14](#week-14) | Dec 8 | FRP practice and updating the EC2 address |
| [Final Exam](#final-exam) | Dec 15 and 22 | Weeks 15–16 practical exam, progress, and screenshots |

## Week 01

### September 8 — Linux lab setup and file operations

We reviewed basic Linux file operations. For the following class, we were asked to prepare WSL, VMware Workstation, and two Ubuntu virtual machines. WSL provides a Linux terminal on Windows. With two VMs, one can run a service while the other acts as a client.

| Command | Purpose |
| --- | --- |
| `pwd`, `ls -la` | Show the current directory and list files, including hidden entries |
| `ls -ld /tmp` | Inspect the directory itself. `ls -l /tmp` lists its contents |
| `stat /tmp` | Show permissions, UID, GID, and timestamps |
| `cat`, `more`, `less` | Print a file or read it one screen at a time |
| `head -n 5 FILE`, `tail -n 5 FILE` | Show the first or last five lines |
| `tail -f FILE` | Follow lines appended to a log |

Linux permissions are grouped into owner, group, and others. On a regular file, `r`, `w`, and `x` mean read, write, and execute. On a directory, `x` allows traversal. The final `t` in a mode such as `drwxrwxrwt` marks the sticky bit. In a shared directory like `/tmp`, it limits who can remove or rename entries.

| Descriptor | Stream | Redirection |
| --- | --- | --- |
| 0 | Standard input (stdin) | `< input.txt` |
| 1 | Standard output (stdout) | `> out.txt`, `>> out.txt` |
| 2 | Standard error (stderr) | `2> errors.txt` |

```bash
printf 'Linux\nUbuntu\n' > notes.txt
head -n 1 notes.txt
ls -l notes.txt missing.txt > out.txt 2> errors.txt
cat out.txt
cat errors.txt
```

A pipe, `|`, connects one command's stdout to the next command's stdin. Use `> combined.log 2>&1` to capture stdout and stderr in the same file. Bash applies redirections in order.

## Week 02

### September 15 — SSH remote login

We used two Ubuntu VMs as the client and server. Start with `hostname` on both machines to confirm which terminal belongs to which VM. Use `ip -br addr` to compare interfaces and addresses. SSH uses TCP port 22 by default. A listener on `0.0.0.0:22` is bound to all local IPv4 interfaces. Routing, firewall rules, and SSH login rules still determine who can connect.

```bash
# On the server
sudo apt install openssh-server
systemctl status ssh --no-pager
sudo ss -lntp

# On the client
ssh labuser@linux2
```

If the client cannot resolve `linux2`, test using the VM's private IP. For a timeout, check the address and whether traffic can reach the server. For `Connection refused`, check whether sshd is listening. For `Permission denied`, check the account and authentication method. The class also showed how server policy can restrict root login. A regular account can use `sudo` when it needs elevated privileges.

**Public and private keys.** The class used `id_rsa` and `id_rsa.pub` as examples. The public key goes into the remote account's `~/.ssh/authorized_keys`. The private key stays on the client. If a private key is exposed, remove the corresponding public key from machines that trust it, replace the key pair, and review login logs.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/linux2_lab
ssh-copy-id -i ~/.ssh/linux2_lab.pub labuser@linux2
ssh -i ~/.ssh/linux2_lab labuser@linux2
```

Verify the server's host-key fingerprint on the first connection. That fingerprint identifies the server. The user's SSH key authenticates the user to that server.

## Week 03

### September 22 — Switching users, sudo, mounts, and Apache

`id` shows the current account's UID, GID, and groups. `id tom` checks a specific account. `su - tom` opens tom's login environment and normally prompts for tom's password. Root can usually switch to an ordinary account without entering a password. `sudo` authorizes a command according to the sudoers rules. Use `sudo visudo` to edit the rules with syntax checking.

```bash
id
id tom
getent group sudo
sudo -l
```

`sudo gpasswd -d tom sudo` removes tom from the sudo group. An existing session may retain its old group membership, so sign in again and verify with `id`. Also check any other sudoers rules that grant the account access.

**Disks and filesystems.** A mount point can be a directory you create. The mounted filesystem covers the directory's original contents until it is unmounted.

```bash
lsblk -f
sudo mkdir -p /mnt/myiso
sudo mount -o loop,ro a.iso /mnt/myiso
findmnt /mnt/myiso
tree -L 2 /mnt/myiso
sudo umount /mnt/myiso
```

- `df -hT` shows filesystem capacity, type, and mount point.
- `du -xh --max-depth=1 /var | sort -hr | head` estimates directory sizes and lists the largest first. `-x` stays within one filesystem.
- `tree` shows the directory hierarchy. `sort -h` handles sizes with units such as K, M, and G.

**Apache check.** After installing `apache2`, use `systemctl status apache2` to check the service and `curl -I http://localhost/` to check HTTP. If localhost works but another VM cannot connect, check the listening address, network path, and firewall.

## Week 04

### September 29 — ngrok, hard links, symlinks, and chattr

ngrok forwards requests from a public HTTPS address to Apache on the VM. Test port 80 locally, start the tunnel, and open `/hi.htm` in a browser using the tunnel URL. A working homepage can still return 404 for a mistyped path or missing file.

```bash
printf '<h1>Linux 2</h1>\n' | sudo tee /var/www/html/hi.htm
curl -i http://localhost/hi.htm
ngrok http 80
```

The class also demonstrated Basic Auth for the test URL. The ngrok authtoken authenticates the agent. The Basic Auth username and password are what a visitor enters to open the test page. Stopping the tunnel ends forwarding to the lab service. We also looked at the GCP Console.

| Property | Hard link | Symbolic link |
| --- | --- | --- |
| Command | `ln a.txt hard.txt` | `ln -s a.txt soft.txt` |
| Points to | The same inode | A target path |
| Original name removed | The other hard link can still read the data | The symlink goes dangling if the target path disappears |
| Filesystems and directories | Usually limited to files on the same filesystem | Can cross filesystems and point to directories |
| Permissions | Both names share the inode's permissions | Access usually depends on the target's permissions |

```bash
printf 'hello\n' > a.txt
ln a.txt hard.txt
ln -s a.txt soft.txt
ls -li a.txt hard.txt soft.txt
rm a.txt
cat hard.txt
readlink soft.txt
```

On a supported filesystem, use `lsattr hard.txt` to inspect file attributes. After `sudo chattr +i hard.txt` sets the immutable attribute, run `sudo chattr -i hard.txt` before editing or deleting the file. If `ls -l` looks correct but an operation still returns `Operation not permitted`, check `lsattr` too.

## Week 05

### October 6 — LAMP and database queries

LAMP combines Linux, Apache, MySQL or MariaDB, and PHP. Apache handles HTTP requests, PHP runs application code, and MariaDB stores data. The classroom example used `mysqli` to connect to `testdb` and select the `name` and `phone` columns from `addrbook`.

```bash
sudo apt update
sudo apt install apache2 mariadb-server php libapache2-mod-php php-mysql
systemctl is-active apache2 mariadb
sudo mariadb
```

```sql
CREATE DATABASE testdb CHARACTER SET utf8mb4;
USE testdb;
CREATE TABLE addrbook (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    phone VARCHAR(30) NOT NULL
);
INSERT INTO addrbook (name, phone) VALUES ('Demo', '000-0000');
SELECT name, phone FROM addrbook;
```

The PHP program connects to the database, runs the query, and iterates over the results. Give the web application a database account with access to the tables it needs. Escape displayed values with `htmlspecialchars`. Use prepared statements when a query includes user input.

| Symptom | What to check |
| --- | --- |
| Apache homepage loads, PHP URL gives 404 | The file is under the virtual host's DocumentRoot |
| PHP cannot find the `mysqli` class | The PHP MySQL extension is installed and Apache has reloaded |
| Database returns Access denied | Account, password, client host, and grants |
| Query runs but nothing appears | Selected database, table contents, and output loop |

**Review.** `ls -ld DIR` shows the directory itself. `chown -R USER:GROUP DIR` changes ownership recursively, so confirm the path first. `id -nG tom` lists tom's groups. We also discussed the GRUB timeout. On Ubuntu, a change to `GRUB_TIMEOUT` in `/etc/default/grub` takes effect after rebuilding the configuration with `sudo update-grub`.

[Previous cohort's LAMP notes](https://github.com/stereomp3/note/blob/main/linux/111semester01/13-.md#lamp)

## Week 06

### October 13 — WebDAV and cloud VMs

WebDAV extends HTTP with file operations such as listing, uploading, copying, and moving files. In class, Apache served a `/webdav` endpoint. A second Linux VM mounted the endpoint with `davfs2`, and we checked whether `hi.txt` created by the client appeared in the server's shared directory.

1. Create the share directory on the server. Give Apache's service account the access it needs, including traversal through its parent directories.
2. Enable the Apache `dav` and `dav_fs` modules. Configure the URL mapping, `DAV On`, and authentication for the share.
3. Run `sudo apache2ctl configtest` and reload Apache after the configuration passes.
4. Install `davfs2` on the Linux client and mount the share on an empty directory. Use trusted HTTPS to protect credentials across the network.

```bash
sudo apt install davfs2
sudo mkdir -p /mywebdav
sudo mount -t davfs https://dav.example.org/webdav /mywebdav
findmnt /mywebdav
ls -la /mywebdav
sudo umount /mywebdav
```

For HTTP 401, check credentials. For 403, review Apache authorization and directory permissions. For 404, check the URL and Alias. The class also covered GCP Compute Engine basics, including VM type, region, disk, external IP, and inbound network rules.

## Week 07

### October 20 — TigerVNC and browser-based remote desktops

VNC sends desktop graphics and carries keyboard and mouse input. We used LXDE and tested a VNC client. Display `:2` usually uses TCP port `5902`. Check the server's listener to confirm. A browser-based client uses WebSocket, so `websockify-rs` bridges WebSocket traffic to the VNC TCP service.

`Browser VNC client → WebSocket bridge :8080 → TigerVNC :5902 → Remote desktop`

```bash
sudo ss -lntp
./websockify-rs localhost:5902 127.0.0.1:8080
```

We opened an ngrok tunnel to port 8080 in a separate terminal. Test VNC locally first, then the WebSocket bridge, then the tunnel. If the client shows a black screen, check the VNC session startup command, desktop packages, session logs, and whether the tool expects a separate X session or an existing Wayland/Xorg desktop.

The teacher identified Chapters 5–7 of the slides for the midterm. Practice by inspecting accounts, files, and processes on a VM.

## Week 08

### October 27 — Midterm

The exam date was announced on October 13. On October 20, the teacher specified Chapters 5–7 of the slides. These were my review questions and answers.

| Review question | Answer |
| --- | --- |
| How do I check alex's UID and groups? | Run `id alex`. For the account record, use `getent passwd alex` |
| What fields are in `/etc/passwd`? | Login name, password placeholder, UID, GID, description, home directory, and login shell. Shadow password hashes are generally stored in `/etc/shadow` |
| How do I change a password? | Run `passwd` for your own account. An administrator can use `sudo passwd alex` |
| What does `-r` mean for `useradd` and `userdel`? | `useradd -r` creates a system account. `userdel -r` removes an account, its home directory, and its mail spool |
| How do I check memory? | Use `free -h` and check the `available` value |
| How do I inspect PID 2468? | Run `ps -p 2468 -o pid,user,stat,cmd` |
| What are signals 15 and 9? | 15 is SIGTERM, which lets a process handle shutdown. 9 is SIGKILL, which forcibly stops it |
| How do I check whether a command succeeded? | Run `echo $?` immediately after it. An exit status of zero generally indicates success |

```bash
sleep 300 &
demo_pid=$!
ps -p "$demo_pid" -o pid,stat,cmd
kill -TERM "$demo_pid"
wait "$demo_pid"
```

`$!` is the PID of the most recently started background process. Use a process you started yourself, such as `sleep`, when practicing signals.

## Week 09

### November 3 — EC2, security groups, and Apache

We launched an Ubuntu EC2 instance and checked its region, instance state, public IPv4 address, and default login user before connecting with the key pair. We also looked at WinSCP and a DNS dashboard. WinSCP can upload files over SFTP using the SSH port and key.

```bash
chmod 400 ./linux2.pem
ssh -i ./linux2.pem ubuntu@ec2.example.org
sudo apt update
sudo apt install apache2
curl -I http://127.0.0.1/
```

| Traffic | Purpose | Test source |
| --- | --- | --- |
| TCP 22 | SSH and SFTP | The IP address used for administration |
| TCP 80 | HTTP | The intended demo audience |
| TCP 443 | HTTPS | The site's intended users |
| ICMP Echo | Ping | Allow as needed for diagnostics. Use curl to test HTTP directly |

If SSH times out, check the security group, the current public IP, and the subnet's route to an internet gateway. If SSH reaches the server but refuses authentication, check the Ubuntu username and the private key corresponding to the instance's key pair. Test Apache on localhost before testing the external address from another device.

## Week 10

### November 10 — uv, Flask, and the LINE Messaging API

We prepared a LINE Official Account and configured the Messaging API. We then created a Python project, tested Flask locally, and used ngrok to give the local service an HTTPS URL. The class also explored sending LINE messages to Gemini to generate replies.

```bash
uv init test-linebot --python 3.12
cd test-linebot
uv add flask line-bot-sdk python-dotenv
uv run flask --app app run --port 5000
```

Create the following `app.py` before running the Flask command.

```python
from flask import Flask

app = Flask(__name__)

@app.get("/")
def index():
    return "Hello, Flask!"

@app.get("/health")
def health():
    return {"status": "ok"}
```

```bash
curl -i http://127.0.0.1:5000/health
# Start the test tunnel in a separate terminal.
ngrok http 5000
```

| Term | Purpose |
| --- | --- |
| Webhook URL | The HTTPS address LINE sends events to, such as the Flask `/callback` route |
| Channel Secret | Verifies `X-Line-Signature` against the raw request body |
| Channel Access Token | Authorizes calls from the application to the LINE API |
| Reply token | Comes with an event and authorizes a reply to that event |
| Gemini API key | Authenticates calls to Gemini |

Start with an echo bot. Confirm that LINE sends a POST, Flask verifies its signature, the handler reads the event, and the bot replies. Then add Gemini. For a 404, check the endpoint path. For a 405, check the HTTP method. If signature verification fails, check that the Channel Secret matches the channel and that the request body was passed in without modification. [LINE webhook signature verification](https://developers.line.biz/en/docs/messaging-api/verify-webhook-signature/)

**My AWS practice.** I also ran Flask on EC2 and tested routing through an Application Load Balancer (ALB). The listener accepts incoming requests, and the target group identifies the backends. The health-check protocol, port, path, and expected status code must match the service. If the ALB connects to Flask on port 5000, the backend must listen on an interface the ALB can reach. Its security group can allow port 5000 from the ALB's security group. [AWS target group health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)

## Week 11

### November 17 — DNS, HTTPS, and NFS

We started Apache on EC2, worked with a domain and its certificate, and moved DNS hosting to Cloudflare. We also shared `/backup` between two Ubuntu VMs using NFS.

**DNS and HTTPS setup**

1. Create a domain or subdomain and point its A record to the public IPv4 address of the EC2 instance.
2. For Cloudflare DNS hosting, delegate the domain to the assigned nameservers. Check the zone status and record after the delegation takes effect.
3. Match Apache's virtual-host `ServerName` to the domain. Check DNS and make sure the intended ports, 80 or 443, are reachable.
4. Select an ACME validation method and request the certificate. Open the exact hostname used in the certificate and check validity, trust, and the page that loads. [Certbot](https://certbot.eff.org/)

```bash
dig +short NS example.org
dig +short A web.example.org
sudo apache2ctl -S
curl -I https://web.example.org/
```

**NFS share.** Install `nfs-kernel-server` on the server and `nfs-common` on the client. The example below uses two VMs on the same lab subnet. Use your lab's subnet and set the intended permissions on the shared directory before exporting it.

```text
# Example server entry in /etc/exports
/backup 192.168.56.0/24(rw,sync,no_subtree_check,root_squash)
```

```bash
# On the server, after creating /backup and editing /etc/exports
sudo exportfs -ra
sudo exportfs -v

# On the client
sudo mkdir -p /mnt/backup
sudo mount -t nfs 192.168.56.10:/backup /mnt/backup
findmnt /mnt/backup
ls -la /mnt/backup
```

Create `a.txt` from the client and look for it under `/backup` on the server. Create `b.txt` on the server and check from the client. If the mount works but writes fail, check `rw`, directory ownership and permissions, and how `root_squash` maps remote root requests. Both WebDAV and NFS can be mounted from a client. WebDAV extends HTTP, while NFS provides a network filesystem protocol.

## Week 12

### November 24 — LINE push messages, SMTP, and WireGuard

**LINE message modes.** Reply responds to a specific webhook event. Push sends a message to an eligible recipient. Broadcast sends a message to the official account's eligible followers. In class, we tested who received a message by using classmates' LINE bot accounts.

```text
# Example variable names in .env.example
LINE_TOKEN=
LINE_SECRET=
SMTP_USER=
SMTP_APP_PASSWORD=
```

Add the real `.env` to `.gitignore` and confirm the rule with `git check-ignore .env`. If credentials were committed, rotate them and address any copies in Git history.

**Python SMTP.** The classroom example used Gmail with SMTP over SSL on TCP 465 and an app password. Build the message, connect, authenticate, and send it. Then open the recipient inbox and check spam if the message is missing.

```python
from email.message import EmailMessage
import os
import smtplib
import ssl

message = EmailMessage()
message["From"] = os.environ["SMTP_USER"]
message["To"] = os.environ["SMTP_TO"]
message["Subject"] = "Linux 2 SMTP test"
message.set_content("Test email")

with smtplib.SMTP_SSL(
    "smtp.gmail.com", 465, context=ssl.create_default_context()
) as smtp:
    smtp.login(os.environ["SMTP_USER"], os.environ["SMTP_APP_PASSWORD"])
    smtp.send_message(message)
```

**WireGuard.** Configure the server on EC2 and the peer on your own machine, then exchange public keys. Allow the configured UDP port in the EC2 security group, such as 51820. Set the client endpoint to the public address and VPN port. `AllowedIPs` controls routing to a peer and which source addresses the peer can send. If traffic needs to reach other networks, check IP forwarding and the return route.

```bash
sudo wg show
ip -br addr
ip route
sysctl net.ipv4.ip_forward
```

Generate traffic from the client, then check the latest handshake and transfer counters. When a handshake succeeds but the destination stays unreachable, inspect `AllowedIPs`, routing, and forwarding. We also reviewed `tee`. For example, `ip route | tee routes.txt` displays the routes and writes them to a file. [WireGuard Quick Start](https://www.wireguard.com/quickstart/)

## Week 13

### December 1 — FRP reverse proxy and email forwarding

In the lab, `frps` ran on EC2 and `frpc` ran on a private Ubuntu machine. The client initiated the connection to EC2 so the proxy could forward requests to the Ubuntu test service. The classroom example used TCP 7000 for the FRP control connection. Requests to the test website went to a separate proxy port.

| Where | What to check |
| --- | --- |
| Ubuntu or WSL | The local web service is running and answers directly |
| EC2 | `frps` is listening and the security group allows TCP 7000 from the lab client |
| FRP settings | `serverAddr`, `serverPort`, the token, and the service's `localPort` |
| Proxy test | The client registers the proxy and EC2 gets the expected HTTP response from the proxy port |

```bash
# On the Ubuntu machine hosting HTTP
curl -i http://127.0.0.1:8000/

# On EC2, check the control and proxy ports
sudo ss -lntp | grep -E ':(7000|8082)\b'
curl -i http://127.0.0.1:8082/
```

Here, the local service uses 8000 and the remote proxy uses 8082. For an EC2-only test, bind the proxy port to loopback. Both FRP processes use the same lab authentication token. [FRP project documentation](https://github.com/fatedier/frp)

**Cloudflare Email Routing.** Create a routing rule that forwards mail for a custom-domain address to a verified inbox. Send a test message from a separate account and check its arrival. Forwarding controls where incoming mail goes. If a recipient replies directly from Gmail, the From address can still be their Gmail address until sending from the custom-domain address is configured separately.

## Week 14

### December 8 — FRP practice and updating the EC2 address

The class shared the FRP release and extraction commands again. We were also reminded to use the **current EC2 IP address**. If the instance receives a new public IP, an old `serverAddr` points frpc to the wrong host. A website using a DNS A record should also point to the current entry point.

```bash
# On EC2, check the listener
sudo ss -lntp | grep ':7000'

# On Ubuntu, substitute the current EC2 hostname or address
nc -vz ec2.example.org 7000
```

| Symptom | Next check |
| --- | --- |
| Connection timeout | Current EC2 IP, security group, routes, and firewalls |
| Connection refused | Whether `frps` is running, which config it loaded, and which port it is listening on |
| Token mismatch | The client reached `frps`. Compare the tokens in the configuration each process actually loaded |
| Proxy registered but HTTP fails | `localIP`, `localPort`, the local service, and the remote proxy's listening address |

Retest after each change and keep the output. Reaching TCP 7000 confirms the control endpoint is reachable. Getting the expected HTTP body back from the proxy port verifies the whole path for that request.

## Final Exam

### Weeks 15–16 · December 15 and 22

The final had **12 practical tasks**. On December 15, I completed **8 of 12**: **1–6, 8, and 10**. The remaining tasks after that session were 7, 9, 11, and 12. December 22 was the scheduled second session.

| No. | Task | My Week 15 progress |
| --- | --- | --- |
| 1 | Set up an Ubuntu VM and set its hostname | Completed |
| 2 | SSH and SCP | Completed |
| 3 | Apache2, PHP, and MySQL | Completed |
| 4 | ngrok | Completed |
| 5 | TigerVNC | Completed |
| 6 | NFS | Completed |
| 7 | AWS EC2 with HTTPS | In progress. Apache loaded, and the browser still showed a trust warning |
| 8 | FRP | Completed |
| 9 | LINE Bot | Pending |
| 10 | WebDAV | Completed |
| 11 | Send email with Python | Pending |
| 12 | VPN | Pending |

The screenshots below are from my prep and exam sessions. I hid my student ID and private connection details in the images.

### Ubuntu, SSH, and the local web stack

I set the hostname inside Ubuntu and checked it with `hostnamectl --static`. From Windows PowerShell, I tested SSH through the VM's forwarded port 2222. I ran `whoami` and `hostname` with both password and key authentication, then used `scp` to upload a test file. The transfer showed 100%.

<details>
<summary>Tasks 1–2 · Ubuntu hostname, SSH, and SCP</summary>

![Ubuntu terminal showing set-hostname and hostnamectl --static](assets/final-ubuntu-hostname.png)

![PowerShell showing password login, key login, and an SCP transfer at 100 percent](assets/final-ssh-and-scp.png)

</details>

For Apache, PHP, and MySQL, I first opened the PHP test page and saw PHP 8.3.6. I then opened `mysql-demo.php` and checked that it displayed my student record from MySQL.

<details>
<summary>Task 3 · PHP and the page that reads from MySQL</summary>

![Local PHP page showing PHP version 8.3.6](assets/final-php-version.png)

![The MySQL demo page displaying a student record](assets/final-mysql-page.png)

</details>

### ngrok, TigerVNC, and NFS

I used ngrok to open my local test page in a browser. For TigerVNC, I started display `:2` and checked the session list for port 5902. During NFS prep, I mounted the local export, checked the mount with `findmnt`, and read the test file from the mounted directory.

<details>
<summary>Tasks 4–6 · Browser page, VNC session, and NFS mount</summary>

![My ngrok test page in the browser](assets/final-ngrok-page.png)

![TigerVNC session listing display 2 on port 5902](assets/final-tigervnc-session.png)

![NFS mount check and the contents of the test file](assets/final-nfs-mount.png)

</details>

### AWS HTTPS and FRP

For task 7, I got the Apache page to load from EC2 over HTTPS. Chrome still marked the connection **Not secure**, so I left this task in progress. I still needed to check the actual hostname and certificate trust in a regular browser session.

<details>
<summary>Task 7 · Apache page and browser warning</summary>

![Apache test page on EC2 with Chrome showing Not secure](assets/https-browser-status.png)

</details>

Task 8 took a few tries. I saw `connection refused` first, so I checked the EC2 address and whether `frps` was listening on TCP 7000. The next attempt reached `frps` and reported a token mismatch. After correcting the FRP configuration, I ran this on EC2.

```bash
curl http://127.0.0.1:8082
```

The response was `FRP Tunnel Test Successful`. That was my check that the proxy was forwarding HTTP traffic back to the Ubuntu test service.

<details open>
<summary>Task 8 · Connection error, token mismatch, and the working tunnel</summary>

![The first FRP connection attempt returned connection refused](assets/final-frp-connection-refused.png)

![The next attempt reached frps and returned a token mismatch](assets/frp-token-mismatch.png)

![Curl on EC2 returned FRP Tunnel Test Successful](assets/frp-curl-success.png)

</details>

### WebDAV

During prep, I uploaded a text file to my WebDAV share with curl. Apache returned HTTP 201, and a second request read the same file back. I completed the WebDAV task in Week 15.

<details>
<summary>Task 10 · Upload and read-back check</summary>

![WebDAV returned HTTP 201 and the follow-up request displayed the uploaded file content](assets/final-webdav-upload.png)

</details>

## References

- Linux 2 class Telegram export, both HTML pages.
- [Linux Total course notes shared by the instructor](https://hackmd.io/@GWZ3Y5G0SeyBDB3eXq0Byw/BkB8HF8_p)
- [Linux course notes from a previous cohort](https://github.com/stereomp3/note/tree/main/linux/111semester01)
