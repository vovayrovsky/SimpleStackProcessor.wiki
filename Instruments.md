# Instruments

## txt2bin.exe

This program transforms text program into binary file. See [examples](https://github.com/vovayrovsky/SimpleStackProcessor/tree/master/Examples)

``` BATH
> txt2bin.exe filename [out_filename]

filename - input file filename
out_filename - output file filename
```

## bin2mem.exe

This program transforms binary files into .mem format for verilog $readmemh.

``` BATH
> bin2mem.exe filename [out_filename]

filename - input file filename
out_filename - output file filename
```

## ProgramSSP.exe

This program is virtual version of SSP Microcontroller

``` BATH
> txt2bin.exe filename

filename - input file filename
```

To start program executing press any key.

To do next step press **space**.

To view memory dump press **'d'**. (this feature works not very well)

To exit program press **'e'**.

# Using example

``` BATH
> txt2bin.exe mov.txt
Output filename: mom.bin

> ProgSSP.exe mov.bin

...                                              //Here starts program executing 

>
```