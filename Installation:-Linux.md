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

### Step 3: Download ProPores2
Download this repository as a ZIP file and extract it to a location of your choice, or use Git to clone the repository.

### Step 4: Install ProPores2
The final step is to create the `propores` executable in the ProPores2 folder. If the `build/` directory already exists, remove it. Then execute the following commands in the ProPores2 directory:
```
mkdir build/
cmake -S . -B build/
cmake --build build/ --config Release --target install
chmod +x propores
```

### Step 5: Install Python 3 (Optional)
If you want to use the graphical user interface or use batch processing, install Python3 with the packages `tkinter` and `pyyaml`. To do so, run the following commands:
   ```
   sudo apt-get update
   sudo apt-get install python3
   sudo apt-get install python3-tk
   sudo apt-get install python3-pip
   pip3 install pyyaml
   ```