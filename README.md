# 3-Tap Moving-Average FIR in SystemVerilog

[Open the interactive lab](https://thinh-2149.github.io/systemverilog-3-tap-fir/)

Each enabled rising edge accepts an unsigned byte. The registered output is floor((current + previous + second previous)/3). Reset supplies zero history. Disabled cycles hold the output and history.

## Reproduce

Run from this project directory. Fixtures contain 158 input and expected-output cases.

```sh
iverilog -g2012 -s test -o simulation rtl.sv test.sv
vvp simulation
yosys -p 'read_verilog -sv rtl.sv; synth -top circuit; check -assert; stat'
```

The testbench produces trace.vcd and trace.tsv. Run the simulator first, then run `node build.cjs` and open `dist/index.html` to view the lab with its recorded RTL samples. Opening `lab.html` directly enables the browser model for local use.
