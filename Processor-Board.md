# Processor Board
This board contains the main CPU for the entire system, as well as all logic for control of the disk drive(s). The board can support up to two floppy drives, and indeed some models of Wangwriter came equipped with two floppy drives. This particular model, however, is a single floppy model. The CPU is a Z80 made by MOSTEK. It is accompanied by a Z80 CTC and PIO as well. An Intel P8272 handles communication with the floppy drive(s), and a CDP1854 UART handles communication with the keyboard. The D2716 EPROM on this board is the primary bootstrap ROM that initializes the CRT as well as the floppy drive and then starts looking for executable data on the floppy at address 0x0200.

![](https://github.com/Nakazoto/WangWriter5503/blob/main/PCBs/CPU_Top.jpg)

![](https://github.com/Nakazoto/WangWriter5503/blob/main/PCBs/CPU_Bot.jpg)

# Schematics
These are the official Wang schematics, provided by the [awesome Rich](https://ricapar.net/wang-writer-5503/).

All schematics are [available here in PDF format](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/Wang%20Writer%20Model%205503%20-%20Schematics.pdf).

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/CPU1.png)

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/CPU2.png)

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/CPU3.png)

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/CPU4.png)

![](https://github.com/Nakazoto/WangWriter5503/blob/main/Schematics/CPU5.png)

# ROM Backup
[D2716 - Bootstrap ROM](https://github.com/Nakazoto/WangWriter5503/blob/main/ROM/D2716.BIN)
