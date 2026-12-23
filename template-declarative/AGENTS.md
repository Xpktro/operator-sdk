# Notes for coding agents

This folder is a starting point for a mode whose settings the device draws as a parameter page.
The AGENTS.md at the root of the Operator SDK ([../AGENTS.md](../AGENTS.md) inside the SDK checkout) covers the device, the devcontainer every build runs in, the rules every mode follows, the build and test loop, and which guide answers which question.
A copy kept outside the checkout points the `include()` line in `CMakeLists.txt` and the toolchain path at the SDK checkout.
`process()` runs on the real-time core on every pass, so mode code is freestanding and bounded, with fixed-size memory, `float` or integer math, no C library calls, no 64-bit division, and nothing that waits or blocks.
