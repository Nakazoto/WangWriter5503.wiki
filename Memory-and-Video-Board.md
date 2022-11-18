# Memory and Video Board
This PCB contains the main system memory as well as the video control circuit. The main memory is composed of AM9016 DRAM chips, totaling 96k of memory. The video circuit contains it's own, separate 16k of DRAM built from D2114 chips. The video circuit also contains a the character generator ROM as well as a TMS9927 CRT controller chip for interfacing with the monitor. 

![](https://github.com/Nakazoto/WangWriter5503/blob/main/PCBs/MEM_Top.jpg)

![](https://github.com/Nakazoto/WangWriter5503/blob/main/PCBs/MEM_Bot.jpg)

# Memory Map
The Memory is split up into four primary sections. From 8000 - BFFF is the paged memory area, this is where the expanded memory lies, and how they are achieving 96k of memory with only a 16-bit address bus.

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/MEM_Addr.png)

# MMIO Ports
Below are the I/O Addresses and what their function is.

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/MMIO1.png)

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/MMIO2.png)

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/MMIO3.png)

# Schematics
These are the official Wang schematics, provided by the [awesome Rich](https://ricapar.net/wang-writer-5503/).

All schematics are [available here in PDF format](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/Wang%20Writer%20Model%205503%20-%20Schematics.pdf).

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/MEM1.png)

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/MEM2.png)

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/MEM3.png)

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/MEM4.png)

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/MEM5.png)

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/MEM6.png)

# ROM Backup
[MCM2708 - Character Generator ROM](https://github.com/Nakazoto/WangWriter5503/blob/main/ROM/MM2708C.BIN)
