
# VLSI System Design (VSD): India RISCV Chip Tapeout Program Group 1

As a part of VSDIAT **week 0** task is focused towards installing the required open-source tools for chip design and to set up the development environment.

## Minimum System Requirements

| System | Specification |
|:---------------:|:---------------:|
| Operating System | Ubuntu 20.04+ |
| RAM | 6 GB |
| Storage | 50 GB |
| vCPUs | 4 |

## Open-Source Tools Used

| **Logo** | **Tool** | **Role in Project** |
| :--: | :--- | :--- |
| <a href="https://github.com/steveicarus/iverilog"><img src="./media/icarus-verilog-logo.png" width="60" alt="Icarus Verilog"></a> | **Icarus Verilog** | Our trusty Verilog simulator for running initial tests and debugging our RTL code. |
| <a href="https://github.com/gtkwave/gtkwave"><img src="./media/gtkwave-logo.jpeg" width="50" alt="GTKWave"></a> | **GTKWave** | The go-to wave viewer to visualize simulation outputs and dive deep into the processor's signals. |
| <a href="https://github.com/YosysHQ/yosys"><img src="./media/yosys-logo.webp" width="50" alt="Yosys"></a> | **Yosys** | The synthesis powerhouse. Yosys transforms our human-readable Verilog into a netlist of logic gates. |

## Installation

### Icarus Verilog
Steps to install iverilog:

```shell
$ sudo apt-get update
$ sudo apt-get install iverilog
```

| Updation | Installation |
|:---------------:|:---------------:
| <img src="./media/iverilog-update.png" width="400"> | <img src="./media/iverilog-install.png" width="400"> |

### Yosys
Steps to install yosys:

```shell
$ sudo apt-get update
$ git clone https://github.com/YosysHQ/yosys.git
$ cd yosys
$ sudo apt install make # If make is not installed please install it
$ sudo apt-get install build-essential clang bison flex \ libreadline-dev gawk tcl-dev libffi-dev git \ graphviz dot pkg-config python3 libboost-system-dev \ libboost-python-dev libboost-filesystem-dev zlib 1g-dev
$ make config-gcc 
$ make
$ sudo make install
```

| Dependencies | Install | Setup |
|:--------------:|:---------------:|:---------------:|
| <img src="./media/yosys-dependencies.png" width="400"> | <img src="./media/yosys-install.png" width="400"> | <img src="./media/yosys-setup.png" width="400"> |

### GTKWave
Steps to install gtkwave:

```shell
$ sudo apt-get update
$ sudo apt-get install gtkwave
```
| Installation |
|:------------:|
| <img src="./media/gtkwave-install.png" width="400"> |

## Acknowledgements

 - [VLSI System Design](https://www.vlsisystemdesign.com/)

