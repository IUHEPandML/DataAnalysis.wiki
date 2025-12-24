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

