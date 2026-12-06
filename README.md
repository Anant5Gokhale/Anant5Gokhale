



<div align="center">

# Hi, I'm Anant 👋

**Graduate student at Rice University** · bioelectronics · electrochemical sensing · neural tissue engineering
ECE background, with training in quantum physics and computer engineering

![Chip design](https://img.shields.io/badge/Chip%20design-SystemVerilog-1f6feb?style=flat-square)
![Simulation](https://img.shields.io/badge/Simulation-Questa-2da44e?style=flat-square)
![FPGA](https://img.shields.io/badge/FPGA%20prototype-AMD%20Xilinx%20(planned)-d29922?style=flat-square)
![Verification](https://img.shields.io/badge/Verification-open%20to%20discuss-8250df?style=flat-square)

[**Projects**](#-what-im-working-on) · [**Open RTL questions**](#-open-rtl-questions) · [**Roadmap**](#-roadmap) · [**Toolbox**](#-toolbox) · [**Talk to me**](#-lets-talk)

</div>

---

## 🔧 What I'm working on

Chip design, simulation and FPGA prototype verification, built around the open-source CORE-V Wally RISC-V core.

<details open>
<summary><b>1. Chip design</b>: an N-agent arbiter with an elastic buffer, based on Wally</summary>

<br>

Widening Wally's two-input AHB-Lite arbiter (instruction fetch and load/store) to N agents, first round-robin, then weighted round-robin. The load/store and instruction-fetch datapaths stay untouched.

</details>

<details open>
<summary><b>2. Simulation</b>: cycle-accurate control testbed in Questa</summary>

<br>

I started from a proposed signal table, then worked on several aspects of the control and carried out timing analysis. The testbed exercises pipeline control (branches, flushes, stalls) and the atomic load-reserved/store-conditional path, with a Python reference model and pytest checks.

[wally-release-policy-testbed](https://github.com/<your-username>/wally-release-policy-testbed)

</details>

<details open>
<summary><b>3. FPGA prototype verification</b>: AMD Xilinx board, for VLSI</summary>

<br>

Planned: prototype the arbiter on an AMD Xilinx FPGA board as a step toward VLSI. The verification target is **TRL-3** (experimental proof of concept). **I'm open to discussing the verification approach with others.**

</details>

---

## ❓ Open RTL questions

Click to expand. These are the questions I'd most like input on.

<details>
<summary><b>How should grant state advance in an N-agent arbiter?</b></summary>

<br>

In Wally's arbiter, a burst beat counter that restarts on the final beat while the bus is waiting causes every collision to wait for the counter to wrap. My working rule: any arbiter state (round-robin pointer, credit counter, beat counter) advances only on a completed transfer, qualified by `HREADY`. Does that hold for every case you know of?

</details>

<details>
<summary><b>Should the grant be registered?</b></summary>

<br>

Currently the grant is combinational. Registering it shortens the path after the flop but adds one cycle to every grant. Latency matters more than bandwidth here, so I keep it unregistered unless timing fails at the target clock.

</details>

<details>
<summary><b>How big should the elastic buffer be, and where does it sit?</b></summary>

<br>

Open. The buffer has to absorb bursts without adding wait cycles for the other agents, and I'd like to compare sizes against the worst-case arbitration wait for N = 2, 4 and 8.

</details>

<details>
<summary><b>How do bursts and error responses interact with the grant?</b></summary>

<br>

Currently bursts and errors are flushed: the arbiter routes `HRESP` to the owning agent, and a master may cancel the rest of a burst after the two-cycle ERROR by driving IDLE.

</details>

---

## 🗺️ Roadmap

| Stage | Status |
|---|---|
| Proposed signal table | ✅ done |
| Control aspects and timing analysis | ✅ done |
| Two-input arbiter measured in Questa | 🔄 in progress |
| N-agent round-robin arbiter | 🔄 in progress |
| Weighted round-robin | ⏳ next |
| AMD Xilinx FPGA prototype | ⏳ planned |
| TRL-3 verification discussion | 💬 open |

---

## 🧰 Toolbox

`SystemVerilog` · `Questa` · `RISC-V assembly` · `Python` · `pytest` · `Cyclic voltammetry / amperometry`

---

## 💬 Let's talk

I'm open to discussing verification, arbiter design and FPGA prototyping.

- 🐛 [Open an issue on the testbed](https://github.com/<your-username>/wally-release-policy-testbed/issues/new) with a question or a case I should test
- 💡 [Start a discussion](https://github.com/<your-username>/wally-release-policy-testbed/discussions) (turn on Discussions in the repo settings)
- ✉️ anantrgokhale@gmail.com
- 👀 I’m interested in Open Source programming
---

<sub>Results in my repos carry a status (measured, analytic, upstream-reported, to-measure), so you can see what I ran and what I did not.</sub>


<!---
Anant5Gokhale/Anant5Gokhale is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
