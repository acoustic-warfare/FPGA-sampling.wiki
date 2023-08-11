A summerized setup of the microphone arrays and their corresponding cables with the Zybo. 

# Microphone arrays
To run the program with 4 arrays they need to be placed adjacent to each other with the PMOD pins facing to the left. The arrays are then connected as follows to the Zybo's PMOD ports from right to left (with view of back side of arrays) with the set amount of PMOD cables: 
* Array nr 1 (PCBA 2 DEFECTIVE) to JE, 1 cable
* Array nr 2 (PCBA 1) to JB, 1 cable 
* Array nr 3 (PCBA 2) to JC, 2 cables
* Array nr 4 (Version 1) to JD, 3 cables

See images bellow for reference. 
<p align="center">
  <img width="1176" height="512" src="https://github.com/acoustic-warfare/FPGA-sampling/blob/main/doc/pictures/complete_setup.jpg">
</p>  

# Camera 
The camera should be placed on top and right in the middle of the arrays. 

# Ethernet and power
The Ethernet cable and the 5V power supply is connected in their respective ports. 

# Switches
If no debugging is necessary then all the switches should be off. 

<p align="center">
  <img width="803" height="604" src="https://github.com/acoustic-warfare/FPGA-sampling/blob/main/doc/pictures/zybo_setup.jpg">
</p>  

# Startup procedure using SD-card
The SD-card have to be flashed and a TFTP server have to be set up on the computer which can be found in the [zybo-rt-sampler](https://github.com/acoustic-warfare/zybo-rt-sampler#tftp-server) repository. Then two files have to be copied from the project to the /data/tftp/ folder the first is the bitstream using the following command:
``` Shell
cp /home/USER_NAME/PROJECT_LOCATION/FPGA-sampling/pl/vivado_files/acoustic_warfare.runs/impl_1/aw_top.bit bitstream
```
The we also have to copy over a file containing the C program (the UDP transmitter) which can be done using:
``` Shell
cp /home/USER_NAME/PROJECT_LOCATION/FPGA-sampling/pl/vivado_files/acoustic_warfare.sdk/SDK_PROJECT_NAME/Debug/SDK_PROJECT_NAME.elf ps.elf
```
It is important that the bitstream file have the name "bitstream" and the PS file "ps.elf" for this to work. After doing this simply plug in  the FPGA and turn it on, after a few seconds the FPGA should program using the files in the /data/tftp/ folder and start sending data. The ACT LED will blink rapidly. 

***
The FPGA is now programmed and running ready for the receiver to be used. 