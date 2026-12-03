# Hi, I'm Haoyuan Xu 👋

B.Sc. student in **Electrical Engineering and Information Technology at the Technical University of Munich**.

I’m interested in how circuits are designed, simulated and improved. Most of my current work is around **CMOS analog circuits** and **Python tools for automating LTspice workflows**. I also work with digital hardware and embedded systems as part of my engineering studies. 

I've always had a idea that whether the TRADE-OFF in Analog Circuit Design can be Automated. Since I‘ve never took a SINGLE Python class in my Uni before(I learned Python basically all by my self on BiliBili), I developed a software with my dear College SIR GPT that half Automates the Trade-off session in LTspice. The idea is all by me and Its not perfect but it worked. And Sometimes it helps. I'm still building the launcher on Mac right now. I'll keep it updated.

## Featured Projects

### 1. [CMOS Analog Circuit Studies](https://github.com/Marumo66/cmos-analog-circuit-studies)

A hands-on LTspice project covering current mirrors, amplifiers and a two-stage CMOS operational amplifier.

- Started with a basic NMOS current mirror and examined the effect of channel-length modulation.
- Compared a basic mirror with a self-biased cascode mirror using a generic 130-nm BSIM3 model.
- Built a common-source amplifier and a two-stage CMOS op-amp with Miller compensation.
- Kept schematics, simulation setups, measurements and engineering notes together so the results can be checked.

**One result:** in the documented 0.5–1.5 V output-voltage range, current variation in the cascode mirror was **0.96%**, compared with **7.03%** for the basic mirror.

[View schematics, measurements and notes →](https://github.com/Marumo66/cmos-analog-circuit-studies)

### 2. [LTspice Analog Tools](https://github.com/Marumo66/ltspice-analog-tools)

A Python toolkit for making existing LTspice simulation workflows more repeatable.

- Runs existing LTspice netlists in batch mode.
- Automates MOSFET W/L sweeps and extracts selected AC/DC performance metrics.
- Applies user-defined design constraints and ranks feasible candidates.
- Produces CSV, Markdown and JSON results for review.

The project has **109 unit tests** and a GitHub Actions test workflow covering Python 3.9 and 3.12. Its optimizer performs a finite one-dimensional parameter-grid search; it does not generate schematics or replace engineering review.

[Read the guided demo →](https://github.com/Marumo66/ltspice-analog-tools/blob/main/docs/DEMO.md) · [View v1.0.0 release →](https://github.com/Marumo66/ltspice-analog-tools/releases/tag/v1.0.0)

## Technical Background

- **Programming:** Python(basic), C, C++, MATLAB
- **Digital hardware:** VHDL
- **Embedded systems:** AVR microcontrollers, register-level programming, timers, interrupts and PWM
- **Circuit design and simulation:** LTspice, DC/AC/transient analysis, CMOS analog circuits
- **Development tools:** Git, GitHub and GitHub Actions

## Areas I'm Interested In

- Analog IC design and CMOS circuit design
- EDA and engineering automation
- Digital hardware design
- Embedded systems

I enjoy taking a circuit or engineering problem from the theory, building a working setup, and checking the results against measurements rather than stopping at a schematic.

---

*Electrical Engineering · TUM · Munich*
