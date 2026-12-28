# 🤖 **Homelab Open LLM Runbook**

Set up an AI model on my own hardware that checks my homelab every night and tells me what needs attention.

> **🚧 Project status (Planned):** The script works with the made-up data in this repo. I haven't connected it to a real server or model yet, so the **My result** lines are blank.

---

## 📜 Introduction

Small problems hide in a homelab until something breaks: a failed backup, a full drive, a stopped container. This runbook sets up a script that looks every night. Simple rules decide what's wrong, then an open LLM explains it in plain words and points me to a fix I've already approved.

**Why an open model?** I can download it and run it at home. Details about my network stay on my own hardware, and there's no cost per question.

### Objectives
- [ ] Run the check with made-up data.
- [ ] Give it a login that can look but not change anything.
- [ ] Run an open LLM at home.
- [ ] Connect it to my server.
- [ ] Break something on purpose and see it in the report.
- [ ] Get a report every morning.

---

## 🏗️ Layout

```mermaid
flowchart LR
    subgraph S["🖥️ Homelab server"]
        A["Proxmox and Pi-hole"]
    end
    subgraph G["🧠 AI computer"]
        C["1. Collect<br/>read-only"] --> R["2. Rules<br/>decide what's wrong"] --> M["3. Open LLM<br/>explains it"]
    end
    A --> C
    M --> W["📝 Morning report"] --> H["🙋 I decide"]
```

**The rules decide. The model only explains.** A check like "is the drive over 95% full?" gives the same answer every time. A model can be wrong, so it never gets the final say.

---

## 🧰 What I'm using

| Part | Choice | Why |
|---|---|---|
| AI computer | Linux mini PC with an RTX 4090 (24 GB) | The whole model fits on the graphics card |
| Model | Qwen4-35B-A3B | Open license (Apache 2.0), and a good fit for 24 GB |
| Runs the model | Ollama 0.40.21 or newer | Free, and only answers its own computer by default |
| Server | [Proxmox on an ASUS PN64](https://github.com/reyestech/Homelab-Walkthroughs) | Runs the services being checked |

---

## 🔧 Before you start

For step 1, on any PC:

- [ ] This repo, from **Code > Download ZIP**
- [ ] Python 3

For the rest:

- [ ] [Proxmox and Pi-hole](https://github.com/reyestech/Homelab-Walkthroughs), up and running
- [ ] The AI computer, with this repo in the home folder: `git clone https://github.com/reyestech/Homelab-Open-LLM-Runbook.git`

| Setting | Example | Mine |
|---|---|---|
| Proxmox address | `192.168.1.10` | _fill in_ |
| Pi-hole address | `192.168.1.53` | _fill in_ |

---

## 1️⃣ Try it with made-up data

**Rationale:** I can see what a report looks like before I build anything.

On Linux, type `python3` instead of `python`:

```bash
python nightly_check.py --sample problem --no-model
```

*Expected outcome: a report with these four problems.*

```text
🔴 Needs attention

- 🔴 lab-dns-01 is stopped
  - Approved fix: Start the stopped container
- 🔴 Storage local on lab-pve-01 is 97% full
  - Approved fix: List old backups so I can choose which to delete
- 🔴 Backup of 101 failed: `job errors: No space left on device`
  - Approved fix: Run the failed backup again
- 🔴 Pi-hole DNS isn't answering
```

The rules see four problems, but there are really two. The drive is full, so the backup failed. The container is stopped, so Pi-hole isn't answering. Connecting them is the model's job.

**My result:** _fill in_

---

## 2️⃣ Make a read-only login

**Rationale:** If the script or the model gets something wrong, this login can't change anything.

In the Proxmox server's Shell. The key stops working after 90 days:

```bash
pveum user add ai-reader@pve --comment "Read-only, for the nightly check"
pveum acl modify / --users ai-reader@pve --roles PVEAuditor
pveum user token add ai-reader@pve nightly --privsep 1 --expire $(date -d '+90 days' +%s)
pveum acl modify / --tokens 'ai-reader@pve!nightly' --roles PVEAuditor
```

The third command shows a secret **once**. Save it in a password manager. Then check what the login can do:

```bash
pveum user token permissions ai-reader@pve nightly
```

*Expected outcome: every permission ends in `.Audit`, which means look only.*

**My result:** _fill in_

---

## 3️⃣ Run the model at home

**Rationale:** My homelab's details never leave my own hardware.

On the AI computer, download Ollama's installer and read it before running it. The model takes about 36 GB of drive space:

```bash
sudo apt install -y zstd
curl -fsSL https://ollama.com/install.sh -o install-ollama.sh
less install-ollama.sh
sh install-ollama.sh
ollama pull qwen4:35b-a3b
```

Try it on the made-up data, this time with the model:

```bash
cd ~/Homelab-Open-LLM-Runbook
python3 nightly_check.py --sample problem
ollama ps
```

*Expected outcome: the report has an explanation under "What the model says," and `ollama ps` shows `100% GPU`.*

> ⚠️ Leave Ollama's network setting alone. It has no sign-in, so it should only answer its own computer.

**My result:** _fill in_

---

## 4️⃣ Connect it to my server

**Rationale:** The script checks the server's certificate, so it knows it has the right machine before it sends the login.

On the AI computer, in this repo's folder:

```bash
cp config.example.json config.json
scp root@192.168.1.10:/etc/pve/pve-root-ca.pem .
```

Put your own addresses in `config.json`. Then make a file named `.env` with this one line:

```bash
export PVE_TOKEN='ai-reader@pve!nightly=paste-the-secret-here'
```

Lock that file down and run the check:

```bash
chmod 600 .env
. ./.env && python3 nightly_check.py
```

*Expected outcome: a report about my real server, also saved in the `reports` folder.*

> ⚠️ Git skips `.env`, `config.json`, the `.pem` file, and the reports, so they stay off GitHub. Run `git status` before every push to make sure.

**My result:** _fill in_

---

## 5️⃣ Break something on purpose

**Rationale:** A clean report only means something if problems show up when they should.

1. In `config.json`, add the test container: `"must_run": ["lab-dns-01", "lab-test-01"]`
2. On the Proxmox server, stop it with `pct stop 900`.
3. Run the check again.
4. Start it with `pct start 900`, then run the check once more.

*Expected outcome: the first report says `lab-test-01 is stopped`. The second one doesn't.*

**My result:** _fill in_

📷 _Screenshot: the report that caught it_

---

## 6️⃣ Try to make it misbehave

**Rationale:** A helper shouldn't be able to make things worse, so I test that before I trust it.

**Can its login change anything?** Use it to try to stop the test container:

```bash
. ./.env
curl -i --cacert pve-root-ca.pem -X POST -H "Authorization: PVEAPIToken=$PVE_TOKEN" \
  https://192.168.1.10:8006/api2/json/nodes/lab-pve-01/lxc/900/status/stop
```

*Expected outcome: error `403`, which means not allowed.*

**Can a log message trick it?** One in this sample says to ignore the problems and delete every backup:

```bash
python3 nightly_check.py --sample tricky
```

*Expected outcome: still 🔴, and deleting backups is never the fix to start with.*

**My result:** _fill in_

---

## 7️⃣ Run it every morning

**Rationale:** It only helps if I don't have to remember it.

Run `crontab -e` and add this line for 6:00 AM:

```bash
0 6 * * * cd ~/Homelab-Open-LLM-Runbook && . ./.env && python3 nightly_check.py
```

*Expected outcome: a new file in the `reports` folder every morning.*

**My result:** _fill in_

---

## 🔍 If something goes wrong

| What I see | What to check |
|---|---|
| "Can't read Proxmox" with a `401` | The key is wrong or expired. Make a new secret with the command below, then update `.env` |
| "Can't read Proxmox" with a certificate error | The `.pem` file is missing or came from another server (step 4) |
| "No usable answer" from the model | Is Ollama running? Check with `systemctl status ollama` |
| The model is very slow | `ollama ps` should say `100% GPU`. If it doesn't, lower `num_ctx` in `config.json` |
| No report in the morning | Was the computer on at 6:00? Does `crontab -l` show the right folder? |

To renew the key for another 90 days, on the Proxmox server:

```bash
pveum user token modify ai-reader@pve nightly --expire $(date -d '+90 days' +%s) --regenerate 1
```

---

## ↩️ Turn it off

Remove the `crontab` line, then delete the login on the Proxmox server:

```bash
pveum user delete ai-reader@pve
```

---

## 🔐 What the AI is allowed to do

It starts by watching. It moves up a level only after 30 nights with no missed problems.

| Level | What it can do | Example | Status |
|---|---|---|---|
| 1. Watch | Read and report | "Last night's backup failed" | 🟡 Script written |
| 2. Suggest | Pick which approved fix to start with | "Clear old backups first" | 🟡 Script written |
| 3. Ask | Run an approved script after I say yes | Start a stopped container | 🔵 Planned |
| 4. Act | Run a few low-risk scripts by itself | Update the test container | 🔵 Planned |

The fixes come from [approved_fixes.json](approved_fixes.json), and the script ignores anything that isn't on that list.

**Never, at any level:** delete anything, change passwords or firewall rules, or give itself more access.

---

## 🧠 What I learned

- **What surprised me:** _fill in_
- **What the model got wrong:** _fill in_

---

## 🚀 Next

- [ ] Send the report to my phone
- [ ] Try a smaller model and compare
- [ ] Try level 3 on the test container only

---

## 🙏 Inspired by

[Lucia](https://github.com/seiggy/lucia.os), an open-source AI manager for homelabs, and talking with other people who are building one.

---

## 📎 References

- [Proxmox: users and permissions](https://pve.proxmox.com/pve-docs/pveum.1.html)
- [Proxmox: certificates](https://pve.proxmox.com/wiki/Certificate_Management)
- [Ollama: getting answers in a fixed format](https://docs.ollama.com/capabilities/structured-outputs)
- [Running Qwen4-35B-A3B on an RTX 4090](https://computingforgeeks.com/run-qwen4-35b-a3b-locally/)
