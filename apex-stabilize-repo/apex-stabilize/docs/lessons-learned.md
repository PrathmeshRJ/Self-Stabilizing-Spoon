# Lessons learned

- **Tremor separation is the core firmware problem.** Naively leveling the spoon fights intentional movement. Low-pass the hand angle to get the slow baseline and correct only the residual.
- **Cutoff tuning matters.** 2.5 Hz leaked slow motion into the tremor channel; 4.0 Hz was meaningfully better.
- **Dataset analysis is stress-testing, not clinical validation.**
- **DRC/ERC passing does not mean the board works.** It only checks connectivity and design rules.
- **Do not command servos faster than they can move.** Filter and deadband the output.
- **Freeze the design before PCB planning.** Changing components mid-way caused rework.
- **Sourcing shapes the design.** Many gimbal motors are unavailable in India; plan around AliExpress (prototype) and Alibaba (production).
- **Check the mechanics early.** A CAD review catches problems like an undriven pivot before parts are made.
