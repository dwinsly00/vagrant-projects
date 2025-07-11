# 🧪 VMEXMINILAB Vagrant Lab Stack

Welcome to **VMEXMINILAB** — a GitHub-ready, classroom-powered virtual lab for learning and hacking Linux, Oracle, and Windows in a sandboxed, snapshot-friendly environment.

---

## 📁 Structure Overview

```bash
VMEXMINILAB/
├── synced/                  # Shared folders for each box
│   ├── ubuntu/
│   ├── oraclelinux/
│   ├── redhat/
│   ├── centos/
│   └── windows11/
├── .env                     # Environment variables for box config
├── Vagrantfile              # Main Vagrant stack definition
├── README.md                # This file
└── docs/                    # Student-friendly markdown guides
```

---

## 📦 Boxes

- Ubuntu 20.04
- Oracle Linux 8 + 9
- Red Hat 8
- CentOS 8
- Fedora 38
- Debian Bullseye
- Windows 11 (with RDP/WinRM ports forwarded)

---

## ⚙️ .env Configuration (optional)

Create a `.env` file to customize global settings:

```env
DEFAULT_RAM=8192
DEFAULT_CPUS=4
```

---

## 🚀 Usage

```bash
# Boot entire stack
vagrant up

# Boot a single box
vagrant up ubuntu

# Destroy VM
vagrant destroy -f redhat

# Save snapshot
vagrant snapshot save oraclelinux base-setup

# Restore snapshot
vagrant snapshot restore oraclelinux base-setup
```

---

## 🧪 Classroom Features

- All boxes print IPs at boot
- Docker, Git, Cockpit, Fail2Ban preinstalled
- Students user: `students / solucion`
- Root password: `kikla`
- Shared folder: `/srv/<boxname>`

---

## 📚 Docs for Students

Located in the `docs/` folder:

- Getting Started with VMs
- Accessing the Lab
- Using Cockpit & SSH
- Running Containers

---

## 🛠️ Troubleshooting

**Storage Errors**: If you get a `SATA Controller already exists` error:

1. Run `vagrant destroy -f <box>`
2. Remove `.vagrant/machines/<box>`
3. Run `VBoxManage closemedium disk <path>.vdi --delete`

**Disk full?** Run:

```bash
df -h
```

---

## 📦 Export as .OVA

Use VirtualBox GUI or:

```bash
VBoxManage export <vmname> -o lab_box.ova
```

---

Happy hacking, **Winsly** 💻🐧

