<p align="center">
  <img src="te2350-vst/Source/Assets/te2350_logo_custom.svg" width="160" alt="TE-2350 Antigravity logo">
</p>

# TE-2350 / Antigravity

**Bend time. Shape the atmosphere. Escape gravity.**

TE-2350 Antigravity is an experimental ambient delay and spatial effects instrument built around a compact fixed-point C DSP engine. It blends modulated delay, all-pass diffusion, pitch-shifted feedback and an atmospheric feedback delay network into a playable space between echoes, reverb and evolving textures.

Originally developed for the Raspberry Pi Pico 2 / RP2350, Antigravity now also has a native JUCE plugin and a browser-based WebAssembly port. Its identity is shaped by the constraints of embedded audio rather than by emulating a particular commercial pedal.

[![Plugin validation](https://github.com/ovelhaaa/te2350/actions/workflows/build-plugin.yml/badge.svg)](https://github.com/ovelhaaa/te2350/actions/workflows/build-plugin.yml)
[![Web port](https://github.com/ovelhaaa/te2350/actions/workflows/deploy-web.yml/badge.svg)](https://github.com/ovelhaaa/te2350/actions/workflows/deploy-web.yml)
![Q31](https://img.shields.io/badge/DSP-Q31-555555)
![RP2350](https://img.shields.io/badge/target-RP2350-e87524)
![JUCE](https://img.shields.io/badge/JUCE-8-555555)
![WASM](https://img.shields.io/badge/audio-WebAssembly-654ff0)

**[Play Antigravity in your browser](https://ovelhaaa.github.io/te2350/)** ·
[Desktop plugin builds](https://github.com/ovelhaaa/te2350/actions/workflows/build-plugin.yml) ·
[Plugin documentation](te2350-vst/README.md) ·
[Installation guide](te2350-vst/Packaging/INSTALL.md)

> **Development status:** active DSP and embedded instrument project. The desktop build identifies itself as version 0.2.0, with an rc1 distribution channel and subsequent preset/workflow development. Firmware, web and plugin share the core, but their memory budgets, controls and integration differ. Physical RP2350 qualification and subjective listening across instruments and hosts remain separate tasks.

---

## A space-texture instrument

Antigravity is designed for guitar, bass, synthesizers and experimental sound design. A note can remain recognizable as an echo, dissolve into a diffuse wash or become the excitation for an evolving harmonic field.

| Musical territory | What shapes the sound |
| --- | --- |
| **Orbiting echoes** | Main delay, smoothed time changes, feedback tone and soft modulation. |
| **Atmospheric bloom** | Multi-stage all-pass diffusion, late taps and an optional four-line Atmos FDN. |
| **Harmonic trails** | Shimmer and separately conditioned pitch-feedback paths. |
| **Unstable textures** | Random walk, wobble and chaos introduce slow drift and rhythmic irregularity. |
| **Frozen fields** | A dedicated retention path sustains the captured delay field with Atmos FDN on or off. |
| **Dry-forward ambience** | Envelope-aware ducking, presence and tone let the source remain clear as the tail grows behind it. |

Internally, the core's *space gravity* behavior couples perceived time, diffusion, stereo width, late-cloud density and instability using existing parameters. The desktop macro layer extends this musical interaction without replacing raw parameter automation.

## Three gestures, many dimensions

The plugin's performance surface centers on three smoothed macro controls:

| Macro | Musical direction |
| --- | --- |
| **SPACE** | Expands time, diffusion and spatial width. |
| **WILD** | Introduces movement, instability and a progressively more animated field. |
| **BLOOM** | Extends and enriches the tail through feedback and diffusion. |

Macro values act as offsets over the underlying parameters. When all three are zero, the target values retain manual authority; safe feedback limits still apply inside the engine. The BLOOM calibration uses a measured six-point feedback curve approximating a 0.5–60 second RT60 range at a 500 ms reference loop, rather than promising a fixed decay time for every setting.

[Macro calibration](docs/M9/M9-Macro-Calibration.md) · [Manual authority and preservation](docs/M91/M91-Manual-Authority.md)

## Antigravity on desktop

The JUCE 8 implementation provides VST3 and Standalone targets, plus AU on Apple platforms. Its PERFORM view emphasizes immediate musical gestures; SCULPT exposes the deeper engine controls. Gravity Field visualizes effective parameter snapshots rather than pretending to be a measured acoustic simulation.

### Hardware and Studio modes

| Mode | Processing |
| --- | --- |
| **Hardware** | Shared Q31 fixed-point core, with an expanded desktop delay allocation. |
| **Studio** | The same core with a 2× oversampled floating-point harmonic finishing stage. |

Both modes use fixed reported host latency and a 20 ms mode-transition crossfade. The Hardware label describes the processing path, not an exact emulation of ADC/DAC behavior, embedded memory capacity or physical latency.

The plugin also implements host BPM sync, wet-only stereo width, wet filtering, Kill Dry, momentary/latching Freeze, three modulation shapes, I/O trims and automatable raw parameters.

### A library for musical exploration

The desktop plugin has **20 categorized factory presets**, versioned user preset files, explicit overwrite confirmation, import/export, Undo/Redo, A/B comparison and protected Mutate actions. User preset state is embedded in DAW projects so recall does not depend on the original local preset file.

Selected starting points:

| Preset | Musical intent |
| --- | --- |
| Long Shadow | Deep, dry-forward trailing space |
| Afterimage | Ducking-aware space released after a phrase |
| Diffuse Halo | Airy, diffuse octave texture |
| Fifth Nebula | Slow harmonic extension at a fifth |
| Submerged Choir | Dark octave-down cloud |
| Prism Drift | Irregular moving pitch fragments |
| Ghost Room | Subtle neutral-dark ambience |

The seven additions preserve the original 13 factory program identities and indices. Freeze presets require live excitation and capture: preset files save parameters, not stored audio or reverb tails.

[Factory voicing study](docs/M10/M10-Preset-Voicing.md) · [20-preset expansion](docs/M11/M11-Preset-Expansion.md) · [Preset browser and persistence](docs/M12/M12-Preset-Browser.md)

## Try it without installing anything

**[Open the live WebAssembly demo](https://ovelhaaa.github.io/te2350/)**

Use the file playback path or start the microphone input, adjust the main controls, enable Atmos FDN and explore Freeze. Use headphones when testing a live input to avoid acoustic feedback.

The web interface runs the portable C DSP compiled through Emscripten inside an AudioWorklet. It includes parameter controls, file/microphone sources and diagnostic status/bypass facilities. It is a core-level experimentation environment, not the full JUCE plugin feature set.

Browser audio depends on a successful Pages deployment, secure context and supported browser permissions.

## Engineering the atmosphere

### One engine, multiple hosts

```mermaid
flowchart TB
    CORE["TE-2350 portable C · Q31 DSP"]
    CORE --> MCU["RP2350 firmware"]
    CORE --> WEB["WebAssembly"]
    CORE --> VST["JUCE plugin"]
    CORE --> TEST["Native validation tools"]
    MCU --> IO["PIO / DMA full-duplex audio"]
    WEB --> AW["AudioWorklet / web UI"]
    VST --> HW["Hardware mode"]
    VST --> ST["Studio mode / 2× finishing"]
    TEST --> WAV["WAV / golden / metrics"]
```

The shared engine lives in [src/te2350.c](src/te2350.c) and the portable DSP modules. The firmware, browser and plugin link that source rather than maintaining separate effect implementations. The desktop host adds its own macro, state, stereo dry-mix and finishing behavior.

### Conceptual DSP flow

```mermaid
flowchart LR
    IN["Mono excitation"] --> DEL["Modulated main delay"]
    DEL --> DIFF["All-pass diffusion / late taps"]
    DIFF --> WET["Stereo wet field"]
    DIFF --> FDN["Optional Atmos FDN"]
    FDN --> WET
    DEL --> PITCH["Shimmer / pitch feedback"]
    PITCH --> WET
    DEL --> FB["Tone / conditioning / feedback"]
    PITCH --> FB
    FB --> DEL
    DEL --> FREEZE["Freeze retention"]
    FREEZE --> DEL
    WET --> OUT["Dry / wet stereo output"]
    IN --> OUT
```

*Conceptual representation, not the literal sample-by-sample execution graph. The plugin wrapper preserves the stereo dry path while the core uses mono excitation.*

### Atmos FDN

The optional late field uses four power-of-two delay buffers, prime-spaced read taps at 48 kHz, a normalized 4×4 Hadamard mixer with pre-matrix headroom, independent phase modulation and high/low-pass absorption inside the feedback loop.

Its output extends the main delay's spatial field rather than replacing it. Fixed-point saturation, feedback bounds and conditioning are designed to control the recirculating energy. Freeze retention works independently of this optional network.

See [FDN source](src/dsp_fdn.c), [pitch source](src/dsp_pitch.c), [fixed-point utilities](include/dsp_math.h) and [main DSP](src/te2350.c).

## Embedded target — RP2350

| Property | Reference configuration |
| --- | --- |
| MCU / board | Raspberry Pi Pico 2 / RP2350 |
| Firmware | C11, Pico SDK 2.2.0 reference configuration |
| Clock | Firmware requests 200 MHz; physical operation requires validation |
| Audio | 48 kHz, 128 stereo frames per block |
| Transport | Custom full-duplex PIO and DMA double buffering |
| Core | Mono input excitation, stereo wet output, Q31 |
| Default main delay allocation | 32,768 samples |

The main delay allocation is compile-time configurable and **must be a power of two** in the current CMake build. At 48 kHz, nominal buffer capacities are approximately 0.34 s (16,384 samples), 0.68 s (32,768 samples) and 1.37 s (65,536 samples). Usable read times may be shorter because the algorithm needs interpolation and modulation headroom. The larger configuration increases SRAM pressure and is not a qualified default.

The plugin allocates 524,288 samples by default to cover its two-second manual range through 192 kHz. Its memory and timing are therefore not equivalent to the Pico build.

The current driver source defines BCLK=GPIO0, LRCK=GPIO1, DOUT=GPIO2 and DIN=GPIO3. Older header comments describe a different pin assignment; consult [the driver implementation](src/audio_driver.c) and verify the external codec/interface clock requirements before wiring. No universal codec or board pinout is implied.

The firmware includes USB serial parameter controls, LED/WS2812 feedback and an optional generative melody source for bench testing.

<details>
<summary>Firmware serial controls</summary>

### Serial commands

- `q / w` → time down / up
- `a / s` → feedback down / up
- `z / x` → mix down / up
- `e / r` → shimmer down / up
- `t / y` → tone down / up
- `d / f` → diffusion down / up
- `g / h` → chaos down / up
- `j / l` → ducking down / up
- `v / V` → wobble down / up
- `[ / ]` → presence down / up
- `1 / 2` → mod rate down / up
- `3 / 4` → mod depth down / up
- `c` → toggle freeze
- `F` → toggle atmospheric FDN mode
- `m` → toggle internal melody generator
- `k` → toggle melody-only mode
- `n / b` → melody volume down / up
- `5 / 6` → melody density down / up
- `7 / 8` → melody decay down / up
- `o` → toggle octave-feedback mode
- `i / u` → octave-feedback amount down / up
- `p` → print current values

</details>

## Evidence and validation

Antigravity's development includes controlled renders, regression fixtures, host integration tests and explicit checks on feedback, Freeze, macros and state recall.

| Documented experiment | Reported result |
| --- | --- |
| **Freeze independence** | 48 deterministic 30-second renders across Atmos OFF/ON, pitch intervals, shimmer, regen and bloom. Normal processing preserved a bit-identical 384,000-byte reference against the M8 baseline. [M8.1](te2350-vst/Docs/M81_FREEZE_VALIDATION.md) |
| **Shimmer conditioning** | In the tested high-regeneration settings, late high-frequency energy above 8 kHz fell by approximately 93% for fifth and 96% for octave-up shimmer. [M8](docs/M8-Shimmer-Ducking.md) |
| **Preset expansion** | 486 primary float renders, with maximum peak 0.437428 under that specific stimulus matrix. The original 13 factory programs were preserved bitwise. [M11](docs/M11/M11-Preset-Expansion.md) |
| **Desktop regression** | 15/15 CTest passes in the documented M12 Windows Release run, including preset workflow, VST3 loading, calibration and Freeze consistency. [M12](docs/M12/M12-Preset-Browser.md) |
| **Realtime discipline** | Zero tracked callback allocations in the documented Freeze/Atmos and bypass regression. [M8.1](te2350-vst/Docs/M81_FREEZE_VALIDATION.md) |

These are results from identified revisions and test workloads, not a fresh test of the current HEAD or proof of every possible input and host. The preset studies use synthetic musical proxies and unnormalised renders; human listening approval and RP2350 hardware deadline measurements are not inferred from them.

CI is configured to build Windows and macOS plugin variants, execute CTest and run pluginval at strictness level 5 before artifact upload. See [build workflow](.github/workflows/build-plugin.yml). Linux VST3/Standalone targets are available in the build configuration, but Linux and Raspberry Pi host performance are not established by that CI matrix.

## Build and experiment

```bash
git clone https://github.com/ovelhaaa/te2350.git
cd te2350
```

### 1. Desktop plugin

Requires CMake 3.22+, a supported C/C++ toolchain and JUCE 8 with the appropriate platform dependencies.

```bash
cmake -S te2350-vst -B build/te2350-vst -DCMAKE_BUILD_TYPE=Release -DTE2350_FETCH_JUCE=ON -DTE2350_BUILD_GOLDEN_TESTS=ON
cmake --build build/te2350-vst --config Release --parallel 4
ctest --test-dir build/te2350-vst --build-config Release --output-on-failure
```

Alternatively set `TE2350_JUCE_PATH` to a local JUCE checkout. Build the optional VST3 release-candidate package:

```bash
cmake --build build/te2350-vst --config Release --target TE2350PackageBeta
```

Packages, manifests and SHA-256 checksums are written to `build/te2350-vst/Packages`. Local RC packages are unsigned/not notarized. Standalone and AU remain separate build artifacts. See [installation](te2350-vst/Packaging/INSTALL.md) and [plugin documentation](te2350-vst/README.md) for details.

### 2. RP2350 firmware

Install the Pico SDK and a compatible embedded toolchain, then configure the Pico 2 target:

```bash
cmake -S . -B build-pico -DPICO_BOARD=pico2
cmake --build build-pico --parallel 4
```

The target produces standard Pico build artifacts including UF2, ELF and BIN. Use the Pico 2 flashing workflow only after confirming clocking, board configuration and audio wiring. A successful build does not establish sustained physical audio stability.

### 3. WebAssembly

Activate the Emscripten SDK, then:

```bash
cd src/web
make clean all
python -m http.server 8000
```

Open `http://localhost:8000/`. The build generates `te2350.js`, `te2350.wasm` and `te2350-worklet.bundle.js`. Do not launch via file://. To change the main delay size, use `make clean all TE_MAIN_DELAY_SIZE=32768` or another suitable power of two.

### 4. Native listening and regression tools

The top-level Makefile builds an independent C host with GCC:

```bash
make test
```

It renders stereo WAVs for impulse, sine burst, staccato, sustained chord, Freeze and parameter A/B cases. The earlier [raw impulse renderer](src/web/offline_host.c) remains available for aligned golden comparisons.

The JUCE test suite also includes the host compatibility, plugin loading, macro calibration, preset voicing, Freeze consistency and UI layout targets. See [test and render commands](te2350-vst/README.md). Listening indexes and CSV reports are documented under [docs](docs); generated WAVs may need to be regenerated locally.

## Repository map

| Location | Purpose |
| --- | --- |
| [src](src) / [include](include) | Shared fixed-point core, embedded firmware and PIO audio driver |
| [src/web](src/web) | Browser UI, WASM wrapper and raw validation renderer |
| [te2350-vst](te2350-vst) | Native plugin, tests, packaging and interface |
| [docs](docs) | Macro, voicing, feedback and preset research |
| [.github/workflows](.github/workflows) | Plugin validation and Pages deployment |

## Direction

Further musical audition, clean cross-platform distribution, physical RP2350 qualification, and practical hands-on control are the next priorities. The shared core makes these paths complementary rather than forcing a separate DSP rewrite for each platform.

## License

No project-wide license file is currently present. Public access to this repository does not by itself grant permission to redistribute or reuse the code. An explicit project license is a remaining decision for the author; third-party components retain their own terms.

---

**TE-2350 Antigravity** is an independent audio DSP project by [Alexandre Lunelli da Silva](https://github.com/ovelhaaa), Brazil.

Built for exploring the boundary between delay, reverb and an instrument's own evolving atmosphere. Technical discussion and feedback are welcome through [GitHub Issues](https://github.com/ovelhaaa/te2350/issues).
