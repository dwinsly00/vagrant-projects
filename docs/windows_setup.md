# 🪟 Windows Setup Guide for VMEXMINILAB

This guide helps students and teammates run the Vagrant-based lab environment on **Windows hosts** with **VirtualBox** and **Vagrant**.

---

## ✅ Requirements

Install these **three** tools:

1. [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
   - Also install the **Extension Pack**
2. [Vagrant](https://developer.hashicorp.com/vagrant/downloads)
3. [Git for Windows](https://git-scm.com/download/win) (optional, gives you Git Bash)

---

## 📁 Folder Structure

Make sure your lab files are in a folder like this:

```
C:\Users\YourUsername\VMEXMINILAB
├── Vagrantfile
├── windows11_disk1.vdi  ← optional
├── synced\
│   └── windows11\
└── README.md
```

---

## 🧪 How to Run the Lab

1. Open **PowerShell** or **Git Bash**
2. Change to your lab folder:

```powershell
cd C:\Users\YourUsername\VMEXMINILAB
```

3. Start the VM:

```powershell
vagrant up windows11
```

---

## 🌐 Choose the Network Bridge

Vagrant will ask:

```
Which interface should the network bridge to?
```

Pick the number that corresponds to your active **Wi-Fi** or **Ethernet** connection.

---

## ⚙️ Optional: Customize RAM and CPU

Create a file named `.env` in the same folder as your Vagrantfile:

```ini
DEFAULT_CPUS=2
DEFAULT_RAM=4096
```

---

## 🧯 Common Fixes

### ❌ "Could not rename Windows guest"
- This happens if the hostname contains dots like `win11.vmex.us`
- Fixed in this lab — we now use `win11` (no dots)

### ❌ Box download is slow or fails
- Try again later
- Or ask the instructor to give you a `.box` file locally

---

## 🎉 Ready to Learn

Once booted, you can:

- Connect via Remote Desktop to `127.0.0.1:53389`
- See your shared folder inside the VM under `C:\srv\windows11`

Enjoy the lab! 🚀
