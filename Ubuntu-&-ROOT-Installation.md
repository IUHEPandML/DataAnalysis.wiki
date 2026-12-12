### Installing Ubuntu on Windows
 
You have three options to install Ubuntu on your Windows computer:
 
1. **Install a Virtual Environment**: Use software like VirtualBox or VMware.
2. **Dual Boot**: Split your hard disk and install Ubuntu on the second partition.
3. **WSL (Windows Subsystem for Linux)**: Run Ubuntu directly inside Windows, without a virtual machine or a second partition. This is the lightest and quickest option.
 
#### - Ubuntu Installation for windows
 
  1. Download the Ubuntu ISO file from the [official website](https://ubuntu.com/download).
  2. Create a bootable USB drive using software like Rufus.
  3. Boot from the USB drive and follow the installation instructions.
 
#### - Virtual Machine Installation
 
* **VirtualBox**:
 
  1. Download and install VirtualBox from the [official website](https://www.virtualbox.org/).
  2. Download the Ubuntu ISO file from the [official website](https://ubuntu.com/download).
  3. Open VirtualBox and create a new virtual machine.
  4. Follow the prompts to configure the virtual machine, selecting the downloaded Ubuntu ISO as the startup disk.
  5. Start the virtual machine and follow the Ubuntu installation instructions.
 
* **VMware**:
 
  1. Download and install VMware Workstation Player from the [official website](https://www.vmware.com/products/workstation-player.html).
  2. Download the Ubuntu ISO file from the [official website](https://ubuntu.com/download).
  3. Open VMware and create a new virtual machine.
  4. Follow the prompts to configure the virtual machine, selecting the downloaded Ubuntu ISO as the startup disk.
  5. Start the virtual machine and follow the Ubuntu installation instructions.
 
#### - WSL Installation (Ubuntu + ROOT)
 
**Requirements:** Windows 11, or Windows 10 version 2004 (build 19041) or later. Virtualization must be enabled in BIOS/UEFI.
 
Everything below is done from the terminal (PowerShell and the Ubuntu shell).
 
1. Open **PowerShell as Administrator**. Check that virtualization is enabled (it should print `True`):
 
```powershell
(Get-CimInstance Win32_Processor).VirtualizationFirmwareEnabled
```
 
   Then install WSL:
 
```powershell
wsl --install
```
 
   This installs WSL together with Ubuntu. To choose a specific version:
 
```powershell
wsl --list --online
wsl --install -d Ubuntu-24.04
```
 
2. Restart your computer:
 
```powershell
shutdown /r /t 0
```
 
3. Start Ubuntu from PowerShell. On first launch, create a username and password (this password is used for `sudo`):
 
```powershell
wsl -d Ubuntu-24.04
```
 
   (If you installed with plain `wsl --install`, just run `wsl`.)
4. Make sure you are on WSL 2 (the `VERSION` column should show `2`). This runs in PowerShell: first type `exit` to leave Ubuntu (or open a new PowerShell window), then run:
 
```powershell
wsl -l -v
```
 
5. Update Ubuntu and install the ROOT dependencies:
 
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git dpkg-dev cmake g++ gcc binutils \
  libx11-dev libxpm-dev libxft-dev libxext-dev python3 python3-dev libssl-dev
```
 
6. Build and install ROOT from source:
 
   > **Important:** Build inside the Linux file system (`~/`), **not** under `/mnt/c/...`. Accessing the Windows disk from WSL is very slow.
 
```bash
cd ~
git clone --branch latest-stable --depth=1 https://github.com/root-project/root.git root_src
mkdir root_build root_install
cd root_build
cmake -DCMAKE_INSTALL_PREFIX=$HOME/root_install ../root_src
cmake --build . --target install -j$(nproc)
```
 
7. Set up the environment and make it permanent:
 
```bash
source ~/root_install/bin/thisroot.sh
echo 'source ~/root_install/bin/thisroot.sh' >> ~/.bashrc
```
 
8. Verify the installation:
 
```bash
root
```
 
   Graphics windows (`TBrowser`, `TCanvas`) work out of the box on Windows 11 and up-to-date WSL (WSLg). If they don't open, update and restart WSL from PowerShell:
 
```powershell
wsl --update
wsl --shutdown
wsl
```
 
### ROOT Installation
 
For installing ROOT, follow the instructions provided on the official CERN ROOT website:
 
* [ROOT Installation Guide](https://root.cern/install/)
 
#### - Windows
 
  1. Download the appropriate ROOT version for Windows from the [official website](https://root.cern/install/).
  2. Follow the step-by-step installation instructions provided in the guide.
  3. Verify the installation by running a simple ROOT script.
 
#### - Mac
 
  
  1. Download the appropriate ROOT version for Mac from the [official website](https://root.cern/install/).
  2. Follow the step-by-step installation instructions provided in the guide.
  3. Verify the installation by running a simple ROOT script.
 
 
#### - Linux
 
  1. Download the appropriate ROOT version for Linux from the [official website](https://root.cern/install/).
  2. Follow the step-by-step installation instructions provided in the guide.
  3. Verify the installation by running a simple ROOT script.
 
 
* For mac: 
![This is a successful installation](https://github.com/user-attachments/assets/336e2c3d-72f5-45aa-a4c2-b63035f6e7d1)
 
* For windows:
![image](https://github.com/user-attachments/assets/9294814a-af78-461f-abfb-7c4f2b70aa74)
 
### Errors we encountered and their solutions
#### - For Mac
* Issue 1:
```sh
zsh: command not found: root
```
You can visit this post to see how it was solved: [Command not found error](https://stackoverflow.com/questions/18428374/in-mac-always-getting-zsh-command-not-found).
#### -Cloning ROOT Repository Error
Cloning the ROOT repository from GitHub may fail if you are connected to a shared network, such as eduroam. If you encounter this issue, disconnect from the shared network and try again using a different, non-shared network.
 
#### - For WSL
 
* Issue 1: The build stops with a `Killed` message.
 
  WSL ran out of memory. Use fewer parallel jobs:
 
```bash
cmake --build . --target install -j2
```
 
  Or give WSL more memory. In PowerShell, create the `.wslconfig` file and restart WSL:
 
```powershell
Set-Content -Path "$env:USERPROFILE\.wslconfig" -Value "[wsl2]`nmemory=8GB`nswap=8GB"
wsl --shutdown
wsl
```
 
* Issue 2: Accessing files between Windows and Ubuntu.
 
  Windows drives appear under `/mnt/c/`, `/mnt/d/` inside Ubuntu. To open the current Ubuntu folder in Windows File Explorer, run this from the Ubuntu shell:
 
```bash
explorer.exe .
```
 