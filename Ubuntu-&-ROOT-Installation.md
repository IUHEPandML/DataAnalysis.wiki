### Installing Ubuntu on Windows

You have two options to install Ubuntu on your Windows computer:

1. **Install a Virtual Environment**: Use software like VirtualBox or VMware.
2. **Dual Boot**: Split your hard disk and install Ubuntu on the second partition.

#### - Ubuntu Installation

* **Windows**:

  1. Download the Ubuntu ISO file from the [official website](https://ubuntu.com/download).
  2. Create a bootable USB drive using software like Rufus.
  3. Boot from the USB drive and follow the installation instructions.

* **Mac**:

  1. Download the Ubuntu ISO file from the [official website](https://ubuntu.com/download).
  2. Create a bootable USB drive using software like Etcher.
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
     sudo apt-get update
     sudo apt-get install -y dpkg-dev cmake g++ gcc binutils libx11-dev libxpm-dev libxft-dev libxext-dev
     sudo apt-get install -y python libssl-dev
     sudo apt-get install -y gfortran libpcre3-dev
     sudo apt-get install -y xlibmesa-glu-dev libglew1.5-dev libftgl-dev
     sudo apt-get install -y libmysqlclient-dev libfftw3-dev cfitsio-dev
     sudo apt-get install -y graphviz-dev libavahi-compat-libdnssd-dev
     sudo apt-get install -y libldap2-dev python-dev libxml2-dev libkrb5-dev
     sudo apt-get install -y libgsl0-dev libqt4-dev
     ```
  3. Download the ROOT source:
     ```sh
     git clone https://github.com/root-project/root.git root_src
     cd root_src
     ```
  4. Create a build directory:
     ```sh
     mkdir root_build
     cd root_build
     ```
  5. Configure and build ROOT:
     ```sh
     cmake ../root_src
     cmake --build . -- -j4
     ```
  6. Set up the environment:
     ```sh
     source ./bin/thisroot.sh
     ```
  7. Verify the installation by running a simple ROOT script.
* For mac: 
![This is a successful installation](https://github.com/user-attachments/assets/336e2c3d-72f5-45aa-a4c2-b63035f6e7d1)

* For windows:



### Errors we encountered and their solutions
#### - For Mac
* Issue 1:
```sh
zsh: command not found: root
```
it was solved by: [Command not found error](https://stackoverflow.com/questions/18428374/in-mac-always-getting-zsh-command-not-found).
