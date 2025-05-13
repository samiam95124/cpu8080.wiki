# Welcome to the cpu8080 wiki!

## What it is

cpu8080 is a verilog, or mostly verilog, implementation of the Intel 8080 CPU. It was originally placed on www.opencores.org, a great web site full of open source hardware designs that is still relivant today, and I thank the admins of that site for many years of hosting there.

The original 8080 CPU is still there, and will remain so. This is a continuation of that. The board used for it, and the FPGA, are getting old now and I want to use the project as the basis for new things. Thus the first order of business is to upgrade it from Xilinx ISE to Vivado and use the Artz A7 board as the basis. The old Xess board, which I still have, has a VGA port and a PS/2 mouse and keyboard port. The Artz A7 has neither, but then it does have PMOD extender boards that do this, and thus the port should be straightforward.

## Why it is

The first CPU I ever used, and the first one for a lot of programmers my age, was the 8080. I could quote you instruction codes by heart, and still can for many regular opcodes. It is a very simple CPU, and contains no multiplies or advanced instructions.

After doing it in Verilog as an introductory project, I realized that, even though the 8080 is long discontinued now, it has good reason to exist as a soft core CPU. It is so simple it can exist in a small part of a FPGA design, and thus serve as a supervisor for a simple SOC design. Plus, there is a lot of tooling still existing for it, including some I made, like a full assembler/linker. There are even compilers still existing for it, if you use CP/M as a host, which you can run on one of the many simulators out there.

