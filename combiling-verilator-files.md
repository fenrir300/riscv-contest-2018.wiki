first step instal mimgw. make bat file to start far commander in mingw

`"C:\Program Files (x86)\Far Manager\far.exe"`

this is the srip for this next step star the bat file

open picorv32, then scripts after that csmith and you need to make bat file

`C:\tools\verilator\verilator.exe --exe -Wno-fatal --cc --top-module testbench testbench.v ../../picorv32.v testbench.cc`

to compile files from verilator to c
next sripts to compile c to .exe

`gcc -I .\obj_dir -I c:\tools\verilator\include testbench.cc`

dam error becaus it don't know what gxx but itsc++ compiler 
problem solvt ading at end -lstdc++ comand no erro ani more