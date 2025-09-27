
# VLSI System Design (VSD): India RISCV Chip Tapeout Program Group 1

As a part of VSDIAT **week 0** task is focused towards installing the required open-source tools for chip design and to set up the development environment.

## Minimum System Requirements

| Systems | Specification |
|:---------------:|:---------------:|
| Operating System | Ubuntu 20.04+ |
| RAM | 6 GB |
| Storage | 50 GB |
| vCPUs | 4 |

## Open-Source Tools Used

| **Logo** | **Tool** | **Role in Project** |
| :--: | :---: | :--- |
| <a href="https://github.com/steveicarus/iverilog"><img src="./media/icarus-verilog-logo.png" width="60" alt="Icarus Verilog"></a> | **Icarus Verilog** | Our trusty Verilog simulator for running initial tests and debugging our RTL code. |
| <a href="https://github.com/YosysHQ/yosys"><img src="./media/yosys-logo.webp" width="50" alt="Yosys"></a> | **Yosys** | The synthesis powerhouse. Yosys transforms our human-readable Verilog into a netlist of logic gates. |
| <a href="https://github.com/gtkwave/gtkwave"><img src="./media/gtkwave-logo.jpeg" width="50" alt="GTKWave"></a> | **GTKWave** | The go-to wave viewer to visualize simulation outputs and dive deep into the processor's signals. |
| <a href="https://ngspice.sourceforge.io/"><img src="./media/ngspice-logo.jpg" width="60" alt="NGSpice"></a> | **NGSpice** | Open-source SPICE circuit simulator for analog and mixed-signal analysis, essential for transistor-level verification. |
| <a href="https://github.com/RTimothyEdwards/magic"><img src="./media/magic-logo.jpeg" width="50" alt="Magic"></a> | **Magic** | The legendary VLSI layout editor for creating and editing physical IC layouts with DRC and LVS capabilities. |
| <a href="https://www.docker.com/"><img src="./media/docker-logo.png" width="50" alt="Docker"></a> | **Docker** | Containerization platform ensuring consistent development environments across all team members and CI/CD pipelines. |
| <a href="https://github.com/The-OpenROAD-Project/OpenLane"><img src="./media/openlane-logo.png" width="50" alt="OpenLane"></a> | **OpenLane** | Complete RTL-to-GDSII flow orchestrating the entire chip design process from synthesis to final layout generation. |

## Installation

> **Note**: This is a true and honest copy of my original work following the VSDIAT coursework, the name of my linux machine "riscv" reflects the work done by myself, Sreeram R.

### Icarus Verilog
Steps to install iverilog:

```bash
# Update your local package index before running any installation
$ sudo apt update
$ sudo apt install iverilog
```

| Updating the local package index | Installing Icarus Verilog |
|:---------------:|:---------------:|
| <img src="./media/iverilog-update.png" width="400"> | <img src="./media/iverilog-install.png" width="400"> |

---

### Yosys
Steps to install yosys:

```bash
# Clone and cd into yosys
$ sudo apt update
$ git clone https://github.com/YosysHQ/yosys.git
$ cd yosys

# Install all the dependencies
$ sudo apt install make # If make is not installed please install it
$ sudo apt install build-essential clang bison flex \ libreadline-dev gawk tcl-dev libffi-dev git \ graphviz dot pkg-config python3 libboost-system-dev \ libboost-python-dev libboost-filesystem-dev zlib 1g-dev

# Build yosys by running make
$ make config-gcc 
$ make
$ sudo make install
```

| Yosys Dependencies Installation | Yosys Build Successful | Running Yosys |
|:--------------:|:--------------:|:--------------:|
| <img src="./media/yosys-dependencies.png" width="400"> | <img src="./media/yosys-install.png" width="400"> | <img src="./media/yosys-setup.png" width="460"> |

---

### GTKWave
Steps to install gtkwave:

```bash
# Update local package index and run installation
$ sudo apt update
$ sudo apt install gtkwave
```

| GTKWave Installation Successful |
|:------------:|
| <img src="./media/gtkwave-install.png" width="400"> |

---

### NGSpice
Download the [tarball](https://sourceforge.net/projects/ngspice/files/) to a local directory, unpack and install it using the following steps:

```bash
$ tar -zxvf ngspice-37.tar.gz # Use the respective tarball file name
$ cd ngspice-37
$ mkdir release
$ cd release
$ ../configure --with-x --with-readline=yes --disable-debug
$ make
$ sudo make install
```

| NGSpice Installation Successful |
|:-------------:|
| <img src="./media/ngspice-install.png" width="400"> |

---

### Magic
Steps to install and setup magic:

```bash
# Install all the dependencies
$ sudo apt install m4 && sudo apt install tcsh && sudo apt install csh && sudo apt install libx11-dev && sudo apt install tcl-dev tk-dev && sudo apt install libcairo2-dev && sudo apt install mesa-common-dev libglu1-mesa-dev && sudo apt install libncurses-dev

# Clone into magic and build using the make file
$ git clone https://github.com/RTimothyEdwards/magic
$ cd magic
$ ./configure
$ make
$ make install
```
| Magic Dependencies Installation | Magic Installation Successful |
|:--------------------:|:--------------------:|
| <img src="./media/magic-dependencies.png" width="400"> | <img src="./media/magic-install.png" width="400"> |

---

### Docker
Steps to install and setup docker:

```bash
# Update the local package index and install all the dependencies for docker
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install -y build-essential python3 python3-venv python3-pip make git
$ sudo apt install apt-transport-https ca-certificates curl software-properties-common

# Download Docker's official GPG key to verify the integrity of downloaded packages
# The key is de-armored (converted to binary) and stored where apt can use it
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Echoing the architecture and the place the key is stored onto special list to let our package manager know, hiding the messages using '/dev/null'
$ echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Installing Docker
$ sudo apt update
$ sudo apt install docker-ce docker-ce-cli containerd.io

# Verifying Docker installation
$ sudo docker run hello-world

# Giving the necessary permissions to the user logged in
$ sudo groupadd docker
$ sudo usermod -aG docker $USER
$ sudo reboot

# Verifying post permission docker installation validation test
$ docker run hello-world
```
| Docker GPG Key Setup | Verifying Successful Installation |
|:--------------------:|:--------------------:|
| <img src="./media/docker-install.png" width="400"> | <img src="./media/docker-hello-world.png" width="400"> |

---

### OpenLane
Steps to install and setup OpenLane

```bash
# Check your dependencies
$ git --version
$ docker --version
$ python3 --version
$ python3 -m pip --version
$ make --version
$ python3 -m venv -h

# Clone into OpenLane repository
$ git clone https://github.com/The-OpenROAD-Project/OpenLane
$ cd OpenLane

# Source the virtual environment and check if volare is installed
$ source venv/bin/activate
$ which volare

# Edit the Makefile to include the following at the beginning
PDK_VERSION ?= <stable-version-of-sky130-pdk>

# The list of stable versions can be found out by the command
$ ./venv/bin/volare ls-remote --pdk sky130

# Edit the line 114
.PHONY: pdk
pdk: venv/manifest.txt
	./venv/bin/volare enable $(PDK_VERSION)

# Build using the make file
$ make
$ make test
```

| Test Passed on Successful Installation |
|:--------------------------------------:|
| <img src="./media/openlane-install.png" width="400"> |

---

## Acknowledgements

 - [VLSI System Design](https://www.vlsisystemdesign.com/)
 - [Google Skywater](https://skywater-pdk.readthedocs.io/en/main/)
 - [OpenRoad Documentation](https://openroad.readthedocs.io/en/latest/)
