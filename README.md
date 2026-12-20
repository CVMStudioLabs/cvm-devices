# CVM device packages

| Package | Guest driver | Simulated check |
| --- | --- | --- |
| [TMP102](tmp102) | Signed sixteenths of a degree | 23.0000 C |
| [SSD1306](ssd1306) | Monochrome page writes | Captured Hi bitmap |
| [EMC2101](emc2101) | Identification and temperature | 23 C |

Each package builds its own C driver and header against the SDK HAL.
The corresponding native simulation models remain part of the trusted SDK.
These are simulation results. Hardware qualification is pending.

## Try a package

Open its project.json in [CVM Studio](https://github.com/CVMStudioLabs/cvm/releases).
With the SDK package utility, use `cvmpack install DIRECTORY`, then
`cvmpack new ID DESTINATION` to create an independent editable copy.
Older SDKs can open a copy of the project folder directly.

Run `python3 check.py ../cvm/bin` on Linux after building the SDK.
CI executes every package against both the stable and development toolchains.
See [the SDK](https://github.com/CVMStudioLabs/cvm) for the original drivers,
model implementations and target definitions. The license is MIT.
