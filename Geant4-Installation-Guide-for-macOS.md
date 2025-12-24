# Geant4 Installation Guide for macOS

Geant4 is a toolkit for the simulation of the passage of particles through matter.

### Official Download Source
You can download the latest source code from the CERN official website:
[https://geant4.web.cern.ch/download](https://geant4.web.cern.ch/download)

### Installation Versions
Please select your processor type from the sidebar to see specific installation instructions:

* ### Apple Silicon M1 / M2 / M3

**Target System:** macOS Sonoma/Sequoia (Apple Silicon M1/M2/M3)
**Geant4 Version:** 11.3+
* **Key Fixes:** Solves `Qt5/OpenGL gl.h not found` and `PART70000 (Missing Data)` errors.

This guide provides a step-by-step procedure to install Geant4 with a working GUI (Qt6) and visualization drivers.

---

* **1. Prerequisites & System Cleanup**
Before installing Geant4, we must ensure the development tools are correctly linked and dependencies are installed.

1.  **Reset Command Line Tools:**
    macOS updates often break header paths (`gl.h`). Run these commands to fix them:
    ```bash
    sudo rm -rf /Library/Developer/CommandLineTools
    xcode-select --install
    ```
    *(Wait for the installation popup to finish).*

2.  **Install CMake and Qt6 via Homebrew:**
    We use Qt6 because Qt5 has compatibility issues with Apple Silicon graphics headers.
    ```bash
    brew update
    brew install cmake qt@6
    ```

---

* **2. Directory Setup:**
Create a clean workspace in your home directory to keep source and build files organized.

1.  **Create Folders:**
    ```bash
    cd ~
    mkdir Geant4_Setup
    cd Geant4_Setup
    ```

2.  **Download and Extract Source:**
    (Assuming you have the `geant4-v11.3.2.tar.bz2` file in Downloads)
    ```bash
    cp ~/Downloads/geant4-v11.3.2.tar.bz2 .
    tar -xjf geant4-v11.3.2.tar.bz2
    ```

3.  **Create Build and Install Directories:**
    ```bash
    mkdir geant4-build
    mkdir geant4-install
    ```

---

* **3. Configuration (CMake):**
This is the critical step where we link the correct SDK and Qt version.

1.  **Enter Build Directory:**
    ```bash
    cd geant4-build
    ```

2.  **Clean Previous Attempts (Safety Step):**
    ```bash
    rm -rf *
    ```

3.  **Run CMake Command:**
    Copy and paste this entire block. It forces **Qt6**, sets the **SDK path**, and enables **Data Installation**.
    ```bash
    cmake -DCMAKE_INSTALL_PREFIX=../geant4-install \
          -DCMAKE_PREFIX_PATH="/opt/homebrew/opt/qt@6" \
          -DCMAKE_OSX_SYSROOT=$(xcrun --show-sdk-path) \
          -DGEANT4_USE_QT=ON \
          -DGEANT4_USE_QT_QT6=ON \
          -DGEANT4_INSTALL_DATA=ON \
          ../geant4-v11.3.2
    ```
    * `-DGEANT4_USE_QT_QT6=ON`: Fixes the OpenGL/gl.h error.
    * `-DGEANT4_INSTALL_DATA=ON`: Fixes the "PART70000" crash by downloading datasets.

---

* **4. Compilation and Installation:**
Once CMake finishes configuration successfully:

1.  **Compile the Code:**
    (Using 4 cores for speed. Adjust `-j4` if needed).
    ```bash
    make -j4
    ```

2.  **Install to Destination:**
    ```bash
    make install
    ```

---

* **5. Environment Setup:**
To run Geant4 from any terminal window, you must source the setup script.

1.  **Add to Zsh Configuration:**
    This command appends the setup script to your `.zshrc` file so it loads automatically.
    ```bash
    echo 'source ~/Geant4_Setup/geant4-install/bin/geant4.sh' >> ~/.zshrc
    ```

2.  **Refresh Terminal:**
    ```bash
    source ~/.zshrc
    ```

---

* **6. Verification (Testing the GUI):**
Let's verify the installation by running the standard `B1` example.

1.  **Prepare the Example:**
    ```bash
    mkdir -p ~/Geant4_Work
    cd ~/Geant4_Work
    cp -r ~/Geant4_Setup/geant4-install/share/Geant4/examples/basic/B1 .
    ```

2.  **Build the Example:**
    ```bash
    cd B1
    mkdir build
    cd build
    cmake ..
    make
    ```

3.  **Run the Simulation:**
    ```bash
    ./exampleB1
    ```
    * A GUI window with a blue detector should appear.
    * In the "Session" bar at the bottom, type: `/run/beamOn 10`
    * You should see green particle tracks.

**Success! Geant4 is now fully operational on Apple Silicon.**


* ## Apple Silicon M4

* **Target System:** macOS (Intel/Apple Silicon)
* **Geant4 Version:** 11.2.1
* **Interface:** Qt5 (Preferred for stability)
This guide will help you install Geant4 step-by-step with a working GUI (Qt5) and
the necessary datasets.
---
* **1. Prerequisites & System Cleanup**
Before starting the installation, we must ensure that the build tools and
dependencies are installed correctly.

**A) Install Xcode Command Line Tools:**
Required for the compiler infrastructure.
```bash
xcode-select --install
```
**B) Install CMake and Qt5 via Homebrew:**
We prefer Qt5 as it is the most stable interface library for this version of Geant4.
```bash
brew update
brew install cmake qt@5
```
---
* **2. Directory Setup**
We will create a clean workspace to keep source files and build outputs organized.

**A) Create the Work Directory:**
```bash
mkdir ~/geant4_calisma
cd ~/geant4_calisma
```
**B) Download and Extract Source Code:**
We are pulling version 11.2.1 from the CERN servers.
```bash
curl -L -O [https://geant4-data.web.cern.ch/releases/geant4-v11.2.1.tar.gz](https://
geant4-data.web.cern.ch/releases/geant4-v11.2.1.tar.gz)
tar -xzvf geant4-v11.2.1.tar.gz
```
**C) Prepare the Build Directory:**
```bash
mkdir geant4-build
cd geant4-build
```
---
* **3. CMake Configuration**
This step configures Geant4 according to your system and links it with the
necessary libraries (Qt5, ZLIB).
Copy and paste the following command block into your terminal:
```bash
cmake -DCMAKE_INSTALL_PREFIX=~/geant4_calisma/geant4-install \
-DGEANT4_INSTALL_DATA=ON \
-DGEANT4_USE_QT=ON \
-DGEANT4_USE_SYSTEM_ZLIB=ON \
-DCMAKE_PREFIX_PATH=$(brew --prefix qt@5) \
../geant4-v11.2.1
```
* **Note: The -DGEANT4_USE_SYSTEM_ZLIB=ON flag prevents the "fdopen" error
commonly found on macOS.
---
* **4. Critical Bug Fix**
A typo in the g4tools library within Geant4 v11.2.1 prevents compilation.
Run the following command to fix the code (This automatically corrects the word
m_barnch to m_branch):
```bash
sed -i '' 's/m_barnch/m_branch/g' ~/geant4_calisma/geant4-v11.2.1/source/
externals/g4tools/include/tools/wroot/columns.icc
```
---
* **5. Compilation and Installation**
If the configuration finished without errors, we can now compile and install the
code.

**A) Compile the Code:**
(Uses 4 cores to speed up the process)
```bash
make -j4
```
**B) Install the Files:**
```bash
make install
```
---
* **6. Environment Setup**
We need to introduce the source file to your terminal so it recognizes Geant4
commands.

**A) Add to Zsh Configuration:**
This command ensures that Geant4 settings are loaded automatically every time
you open a terminal.
```bash
echo 'source ~/geant4_calisma/geant4-install/bin/geant4.sh' >> ~/.zshrc
```
**B) Refresh the Terminal:**
```bash
source ~/.zshrc
```
---
* **7. Verification (Test: Example B1)**
Let's test the success of the installation with the standard B1 example.

**A) Go to the Example Directory:**
```bash
cd $(find ~/geant4_calisma/geant4-install -type d -name "B1" -print -quit)
```
**B) Compile the Example:**
```bash
mkdir build
cd build
cmake ..
make
```
**C) Start the Simulation:**
```bash
./exampleB1
```
**Expected Result:**
A GUI window displaying a blue detector should open. Once the window is open,
you can visualize particle tracks by typing /run/beamOn 10 into the command
line at the bottom.
