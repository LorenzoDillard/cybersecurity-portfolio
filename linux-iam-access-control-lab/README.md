# Linux IAM Access Control Lab

A hands-on lab demonstrating **identity and access management (IAM) at the Linux operating-system level**: creating role-based users and groups, enforcing least-privilege access to a protected resource, validating both *allowed* and *denied* access, and performing clean **revocation** and **offboarding** — with evidence captured at each step.

> Built from scratch on an Ubuntu Server 26.04.1 LTS virtual machine (VirtualBox).

---

## 1. Non-technical summary

I built a small, controlled Linux server to model how a company controls who can see sensitive files. I created a "finance" team, gave one employee (Maya) access to the finance files and confirmed a non-finance employee (Jordan) was blocked. I then simulated the two situations every access-control program has to handle: an employee changing roles (removing just their finance access) and an employee leaving the company (disabling their account entirely). At each step I proved — with real terminal output — that access worked exactly as intended, including that the *right* people were kept out.

## 2. Technical summary

A least-privilege access-control model implemented with standard Linux IAM primitives:

- A **`finance` group** governs access to a protected resource.
- Two users model the policy: **`maya`** (finance member, authorized) and **`jordan`** (non-member, unauthorized).
- The resource `/srv/iam-lab/finance/budget-demo.txt` is owned **`root:finance`** with **POSIX permissions `750`** on the directory and **`640`** on the file — so only the owner (root) and the `finance` group have access, and "others" have none.
- Access is **validated in both directions**: a positive test (authorized read succeeds) and a negative test (unauthorized read is denied).
- **Revocation** (group removal) and **offboarding** (account lock + expiration) are performed and re-tested to prove access is cut.

## 3. Key concepts covered

- Linux **users vs. groups** (`useradd`, `groupadd`, `usermod -aG`)
- **Group-based RBAC** (role-based access control) via group ownership
- **POSIX permission bits** and numeric modes (`chmod 750` / `640`)
- The **principle of least privilege** (`others = 0`)
- **Access validation** — testing *allow* **and** *deny*, not just setup
- Difference between **revocation** (remove from a group) and **offboarding** (disable the whole account)
- Running commands as another identity for testing (`sudo -u`), and account lifecycle controls (`usermod -L`, `chage -E`)

## 4. Access matrix

| Identity | In `finance`? | Read `budget-demo.txt` | Result | Why |
|---|---|---|---|---|
| `root` | owner | ✅ Allowed | read/write | File owner (admin) |
| `maya` (initial) | ✅ Yes | ✅ Allowed | read | Group `finance` has `r--` |
| `jordan` | ❌ No | ⛔ Denied | `Permission denied` | "Others" have `---` (no access) |
| `maya` (after revocation) | ❌ Removed | ⛔ Denied | `Permission denied` | No longer in `finance` |
| `maya` (after offboarding) | — | ⛔ No login | `account has expired` | Account locked + expired |

## 5. Phases & evidence

> Screenshots are stored in `./screenshots/`.

### Environment
Ubuntu Server 26.04.1 LTS running in VirtualBox; hostname `iam-lab`; admin user `lorenzo`.

![Working Ubuntu server](screenshots/00-environment.png)

### Phase 1 — Build
Created the `finance` group, users `maya` (added to finance) and `jordan` (not), the protected folder and file, and set ownership and permissions.

```bash
sudo groupadd finance
sudo useradd -m -s /bin/bash maya
sudo usermod -aG finance maya
sudo useradd -m -s /bin/bash jordan
sudo mkdir -p /srv/iam-lab/finance
echo "Confidential finance budget - demo data only" | sudo tee /srv/iam-lab/finance/budget-demo.txt
sudo chown -R root:finance /srv/iam-lab/finance
sudo chmod 750 /srv/iam-lab/finance
sudo chmod 640 /srv/iam-lab/finance/budget-demo.txt
```

Verification:
```
$ sudo ls -ld /srv/iam-lab/finance
drwxr-x--- 2 root finance 4096 ... /srv/iam-lab/finance
$ sudo ls -l /srv/iam-lab/finance
-rw-r----- 1 root finance 45 ... budget-demo.txt
```
Identities (`id maya` shows `finance`; `id jordan` does not):

![Users and groups](screenshots/01-identities.png)
![Permissions and ownership](screenshots/01-permissions.png)

### Phase 2 — Validate allowed access
```
$ sudo -u maya cat /srv/iam-lab/finance/budget-demo.txt
Confidential finance budget - demo data only
```
Maya, as a finance member, reads the file successfully. (The screenshot below also captures Phase 3's denied read, directly beneath it.)

![Authorized read succeeds (maya) and unauthorized read denied (jordan)](screenshots/02-03-allow-deny.png)

### Phase 3 — Validate denied access
```
$ sudo -u jordan cat /srv/iam-lab/finance/budget-demo.txt
cat: /srv/iam-lab/finance/budget-demo.txt: Permission denied
```
Jordan, outside finance, is blocked. **Proving the control keeps the wrong people out is the most important result.**

_(Shown in the screenshot above — Jordan's `Permission denied` result appears directly under Maya's successful read.)_

### Phase 4 — Revocation (role change)
```
$ sudo gpasswd -d maya finance
Removing user maya from group finance
$ id maya
uid=1001(maya) gid=1002(maya) groups=1002(maya)      # finance gone
$ sudo -u maya cat /srv/iam-lab/finance/budget-demo.txt
cat: /srv/iam-lab/finance/budget-demo.txt: Permission denied
```
The *same* read that worked in Phase 2 is now denied — access cut immediately upon group removal.

![Revocation: access removed](screenshots/04-revocation.png)

### Phase 5 — Offboarding (employee departure)
```
$ sudo usermod -L maya        # lock the password
$ sudo chage -E 0 maya        # expire the account
$ sudo passwd -S maya
maya L 2026-12-11 0 99999 7   # "L" = account Locked
$ sudo su - maya
Your account has expired; please contact your system administrator.
su: Authentication failure
```
Distinct from revocation: the **entire account** is disabled, so no login is possible at all. The account is **disabled, not deleted**, preserving it for audit/forensics.

![Offboarding: login refused](screenshots/05-offboarding.png)

### Phase 6 — Troubleshooting (real debugging)
Two real issues were diagnosed and fixed during the build:
1. **VM hard-freezing during install.** The VM locked up repeatedly in VirtualBox's software-emulation mode. Root cause: on a Windows 11 / AMD host, the OS hypervisor (Hyper-V / VBS) held the CPU's virtualization feature (AMD-V), forcing VirtualBox into slow emulation. **Fix (no security changes needed):** raised the VM to 4 GB RAM, set the graphics controller to VMSVGA with 128 MB video memory, and confirmed Nested Paging — after which the install ran smoothly.
2. **Command typo.** `sudo gpasswd -maya finance` returned `invalid option -- 'm'`; corrected to `sudo gpasswd -d maya finance`. A reminder to read error output carefully.

## 6. Why it matters (SOC / security relevance)

Every action in this lab maps to a routine security-operations or IAM task:

- **Least-privilege enforcement** — the core control auditors check for first.
- **Positive *and* negative access testing** — how you *prove* a control works, not just assert it.
- **Access reviews / recertification** — Phase 4 is a role-change deprovisioning.
- **Joiner-Mover-Leaver (JML) lifecycle** — Phases 1, 4, and 5 are the "Joiner," "Mover," and "Leaver" events.
- **Offboarding with retention** — disabling rather than deleting accounts preserves audit trails, matching real IR/compliance practice.
- **Evidence collection** — every control is backed by captured output, the way you'd document a finding or a control test.

## 7. Skills demonstrated

- Linux user/group administration and **role-based access control (RBAC)**
- **POSIX permissions** and least-privilege design
- **Access validation** (allow/deny testing) and **deprovisioning** (revocation + offboarding)
- Account lifecycle management (`usermod`, `chage`, account lock/expiry)
- Building and troubleshooting a **virtualized lab environment** from scratch
- Clear **technical documentation** and evidence capture

## 8. Lab environment details

- **Host:** Windows 11 desktop (AMD)
- **Hypervisor:** Oracle VirtualBox 7.2.22
- **Guest:** Ubuntu Server 26.04.1 LTS — 4 GB RAM, 2 vCPU, 25 GB disk
- **Resource under test:** `/srv/iam-lab/finance/budget-demo.txt`

> All IP addresses in screenshots are private/internal (VirtualBox NAT, `10.0.2.x`) and safe to publish.
