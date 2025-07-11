# 🧪 Vagrant Projects

This repository contains modular, preconfigured Vagrant environments designed for virtualization, OS testing, and security experimentation in your homelab or training environment.

> Built and maintained by Winsly as part of the **VMEX** project suite.

---

## 📁 Project Structure

- `Vagrantfile` – Defines the virtual machines, networks, and synced folders
- `docs/` – Markdown-based lab instructions and setup guides
- `.env` – Optional config file for dynamic Vagrant variables (ignored from GitHub if sensitive)
- `.gitignore` – Prevents `.vagrant/`, `.vdi`, and other junk from polluting version control

---

## 🧰 Preloaded Systems

This lab supports:

- ✅ Oracle Linux
- ✅ Windows 11
- ✅ Fedora / CentOS / Ubuntu (customizable via `Vagrantfile`)

---

## 🚀 Quickstart

1. Clone the repository:

    ```bash
    git clone git@gitlab.vmex.us:dwinsly/vagrant-projects.git
    cd vagrant-projects
    ```

2. Start the virtual machines:

    ```bash
    vagrant up
    ```

3. Access a machine:

    ```bash
    vagrant ssh oraclelinux
    ```

4. Shut down all VMs:

    ```bash
    vagrant halt
    ```

---

## 🛡️ Git Hygiene

- `.vagrant/` is excluded from Git
- `.vdi` and `synced/` are ignored to prevent large files or shared folders from polluting the repo
- Committed files are clean, portable, and ready to use or clone on any system

---

## ✍️ Author

**Winsly Desmangue**  
Linux Instructor | Oracle DBA | Security Enthusiast  
📍 GitLab: [@dwinsly](http://gitlab.vmex.us/dwinsly)

---

## 📜 License

For educational and personal lab use only. Commercial redistribution is prohibited.

