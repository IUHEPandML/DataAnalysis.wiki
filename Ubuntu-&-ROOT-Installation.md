### Installing Ubuntu on Windows

You have two options to install Ubuntu on your Windows computer:

1. **Install a Virtual Environment**: Use software like VirtualBox or VMware.
2. **Dual Boot**: Split your hard disk and install Ubuntu on the second partition.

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

  1. Open a terminal.
  2. Install the necessary dependencies:
     ```sh
     sudo apt update
     sudo apt upgrade
     sudo apt install dpkg-dev cmake g++ gcc binutils libx11-dev libxpm-dev libxft-dev libxext-dev
     sudo apt install python3 libssl-dev
     ```
  3. Download the ROOT source:
     ```sh
     sudo apt install git
     cd ~
     git clone https://github.com/root-project/root.git
     cd root
     ```
  4. Create a build directory:
     ```sh
     mkdir root_build
     cd root_build
     ```
  5. Configure and build ROOT:
     ```sh
     mkdir build
     cd build
     cmake .. -DCMAKE_INSTALL_PREFIX=~/root_install
     cmake --build .
     cmake --install .
     ```
  6. Set up the environment:
     ```sh
     echo 'source ~/root_install/bin/thisroot.sh' >> ~/.bashrc
     source ~/.bashrc
     ```
  7. Verify the installation by running a simple ROOT script.
* For mac: 
![This is a successful installation](https://github.com/user-attachments/assets/336e2c3d-72f5-45aa-a4c2-b63035f6e7d1)

* For windows:
https://private-user-images.githubusercontent.com/171614350/353804607-9294814a-af78-461f-abfb-7c4f2b70aa74.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjI0MjQ2NTYsIm5iZiI6MTcyMjQyNDM1NiwicGF0aCI6Ii8xNzE2MTQzNTAvMzUzODA0NjA3LTkyOTQ4MTRhLWFmNzgtNDYxZi1hYmZiLTdjNGYyYjcwYWE3NC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNzMxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDczMVQxMTEyMzZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02NTI4YTEwYjFlMTI4N2MyMjFkMzY2ZDgyYjQxMmVlOGNlMmYzNmRhNzkwNGEyOGFjYzRkNDM3MWQwYmM4YWVkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.EsqBZYl6OfpaXUXy9svVFKCv7o43i38YLJsqdYjbsUw


### Errors we encountered and their solutions
#### - For Mac
* Issue 1:
```sh
zsh: command not found: root
```
it was solved by: [Command not found error](https://stackoverflow.com/questions/18428374/in-mac-always-getting-zsh-command-not-found).
