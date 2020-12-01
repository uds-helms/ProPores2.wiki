### Step 1: Install C++
Install a C++17 compiler, or update an existing C++ compiler if necessary. If you are using the GCC compiler, you need GCC-9 (and G++9) or newer. 

Some older Ubuntu long-term support versions, e.g. Ubuntu 18.04 LTS, do not provide GCC-9 in their package manager. In that case, you can install GCC-9 as follows:
   ```
   sudo apt update
   sudo apt install build-essential
   sudo apt-get install manpages-dev
   sudo apt install software-properties-common
   sudo add-apt-repository ppa:ubuntu-toolchain-r/test
   sudo apt install gcc-9 g++-9
   sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 90 --slave /usr/bin/g++ g++ /usr/bin/g++-9 --slave /usr/bin/gcov gcov /usr/bin/gcov-9
   sudo update-alternatives --config gcc
   ```

### Step 2: Install CMake
Install CMake 3.13 or newer, or update an existing CMake if necessary. [CMake.org provides a guide for installing CMake on your computer.](https://cmake.org/install)

### Step 3: Download PROPORES
Download this repository as a ZIP file and extract it to a location of your choice, or use Git to clone the repository.

### Step 4: Install PROPORES
Open the PROPORES folder in the terminal and run 
   ```
   sh install_linux_macOS.sh
   ```
   This creates the executable `propores` in the PROPORES folder.

### Step 5: Install Python 3 (Optional)
If you want to use the user interface, install Python3 with the packages `tkinter` and `pyyaml`. Open the PROPORES folder in the terminal and run
   ```
   sh install_python_ubuntu_debian.sh
   ```
   or
   ```
   install_python_macOS.sh
   ```