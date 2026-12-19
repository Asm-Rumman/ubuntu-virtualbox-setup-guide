# Ubuntu on VirtualBox: developer setup guide

Run Ubuntu inside Windows to practise Linux, Python, Django and Git without touching your main system.

## 1. What you need
- A Windows PC with at least 8 GB RAM (give the VM 4 GB) and 30 GB free disk space
- [VirtualBox](https://www.virtualbox.org/) and an [Ubuntu Desktop LTS ISO](https://ubuntu.com/download/desktop)
- Virtualization enabled in BIOS/UEFI (Intel VT-x or AMD-V). Check in Task Manager > Performance > CPU > "Virtualization: Enabled"

## 2. Create the virtual machine
1. In VirtualBox click **New**. Name it <code>Ubuntu</code>, select the ISO, and tick **Skip unattended installation** if you prefer to choose your own username.
2. Memory: 4096 MB. CPUs: 2. Disk: 30 GB, dynamically allocated.
3. Under **Settings > Display**, set Video Memory to 128 MB.
4. Start the VM and follow the Ubuntu installer (choose "Install Ubuntu", then a normal installation).

## 3. After installation
~~~
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential dkms linux-headers-$(uname -r)
~~~
Then install **Guest Additions** from the VirtualBox menu: *Devices > Insert Guest Additions CD image*, run the installer, and reboot. This gives you a resizable screen and a shared clipboard (*Devices > Shared Clipboard > Bidirectional*).

## 4. Install the development tools
~~~
sudo apt install -y git python3 python3-pip python3-venv default-jdk g++ curl
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
python3 -m venv ~/venvs/dev && source ~/venvs/dev/bin/activate
pip install django
~~~

## 5. Share files with Windows
1. Create a folder on Windows, e.g. <code>C:\Shared</code>.
2. VirtualBox: **Settings > Shared Folders > Add**, choose the folder, tick **Auto-mount** and **Make Permanent**.
3. In Ubuntu: <code>sudo usermod -aG vboxsf $USER</code>, then log out and in. The folder appears under <code>/media/sf_Shared</code>.

## 6. Troubleshooting
| Problem | Fix |
|---|---|
| VM will not start, "VT-x is not available" | Enable virtualization in BIOS; on Windows turn off Hyper-V or "Virtual Machine Platform" if it conflicts |
| Screen stuck at a small size | Install Guest Additions (step 3) and reboot |
| No internet in the VM | Settings > Network: Adapter 1 should be **NAT** |
| Disk full | Increase the virtual disk size in *File > Tools > Virtual Media Manager*, then extend the partition with <code>gparted</code> |

## 7. Good habits
- Take a **snapshot** (Machine > Take Snapshot) before big changes so you can roll back.
- Keep your code in Git and push to GitHub regularly, so it survives if the VM is deleted.
