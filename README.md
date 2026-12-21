# Experiment 5
# Design and Verification of D Flip-Flop and T Flip-Flop

## Aim

To design a D flip-flop and a T flip-flop and verify their functionality using Synopsys VCS and DVE.

## Software Required

- Synopsys VCS
- Synopsys DVE
- Linux Terminal
- Verilog HDL

## Files Used

| File | Description |
|------|-------------|
| `dff.v` | D flip-flop design file |
| `tb_dff.v` | D flip-flop testbench |
| `tff.v` | T flip-flop design file |
| `tb_tff.v` | T flip-flop testbench |
| `dff.vcd`, `tff.vcd` | Waveform dumps generated during simulation |

## D Flip-Flop

### 1. Verilog Design File

```verilog
// gedit dff.v
module d_flipflop (
    input D,
    input clk,
    output reg Q
);

always @(posedge clk)
begin
    Q <= D;
end

endmodule
```

### 2. Testbench

```verilog
// gedit tb_dff.v
module tb_d_flipflop;

reg D, clk;
wire Q;

d_flipflop uut (
    .D(D),
    .clk(clk),
    .Q(Q)
);

initial begin
    $dumpfile("dff.vcd");
    $dumpvars(0, tb_d_flipflop);
end

initial begin
    clk = 0;
    forever #5 clk = ~clk;
end

initial begin
    D = 0;
    #10 D = 1;
    #10 D = 0;
    #10 D = 1;
    #20 $finish;
end

endmodule
```

### 3. Truth Table

| Clock | D | Q (Next State) |
|:-----:|:-:|:--------------:|
| ↑ (Rising Edge) | 0 | 0 |
| ↑ (Rising Edge) | 1 | 1 |
| No Rising Edge | X | Previous Q |

**Key Point:** A D flip-flop stores the input value at the rising edge of the clock.

## T Flip-Flop

### 1. Verilog Design File

```verilog
// gedit tff.v
module t_flipflop (
    input T,
    input clk,
    input reset,
    output reg Q
);

always @(posedge clk or posedge reset)
begin
    if (reset)
        Q <= 1'b0;
    else if (T == 1'b1)
        Q <= ~Q;
    else
        Q <= Q;
end

endmodule
```

### 2. Testbench

```verilog
// gedit tb_tff.v
module tb_t_flipflop;

reg T;
reg clk;
reg reset;
wire Q;

t_flipflop uut (
    .T(T),
    .clk(clk),
    .reset(reset),
    .Q(Q)
);

initial begin
    $dumpfile("tff.vcd");
    $dumpvars(0, tb_t_flipflop);
end

initial begin
    clk = 0;
    forever #5 clk = ~clk;
end

initial begin
    reset = 1;
    T = 0;
    #10 reset = 0;
    #10 T = 1;
    #20 T = 0;
    #10 T = 1;
    #20 T = 0;
    #10 T = 1;
    #20 $finish;
end

endmodule
```

### 3. Truth Table

| Clock | T | Present Q | Next Q |
|:-----:|:-:|:---------:|:------:|
| ↑ (Rising Edge) | 0 | 0 | 0 |
| ↑ (Rising Edge) | 0 | 1 | 1 |
| ↑ (Rising Edge) | 1 | 0 | 1 |
| ↑ (Rising Edge) | 1 | 1 | 0 |

**Key Point:**
- When T = 0, the output remains the same.
- When T = 1, the output toggles.

**Characteristic Equation:** Q<sub>next</sub> = T ⊕ Q

## 4. Simulation Procedure

**Step 1 – Open Terminal**

Open a terminal in the experiment folder.

```bash
bash
```

**Step 2 – Load Synopsys Environment**

```bash
source /synopsys/start.sh
```

**Step 3 – Compile Using VCS**

```bash
# D flip-flop
vcs dff.v tb_dff.v -full64 -debug_access+all
```

If compilation is successful, VCS generates the simulation executable `simv`.

**Step 4 – Run Simulation**

```bash
./simv
```

A VCD waveform file is also generated (`dff.vcd`).

For the T flip-flop, repeat Steps 3 and 4:

```bash
vcs tff.v tb_tff.v -full64 -debug_access+all
./simv
```

**Step 5 – Open DVE**

```bash
dve -full64 &
```

## 5. Expected Result

The D flip-flop output Q follows input D at every rising clock edge. The T flip-flop output Q toggles at a rising clock edge when T = 1 and holds its value when T = 0.

## Output

<img width="763" height="522" alt="image" src="https://github.com/user-attachments/assets/3a368c1e-4335-4c02-b360-c55c75356f7e" />


## Result

Thus, the D flip-flop and T flip-flop were designed and their functionality was verified using Synopsys VCS and DVE.
