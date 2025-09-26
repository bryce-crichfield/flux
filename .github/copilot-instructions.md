# Copilot Instructions for Flux Audio Effects Pedal

## Project Overview

Flux is an advanced digital audio effects pedal built on the Daisy Seed microcontroller platform. The project combines embedded firmware development, DSP (Digital Signal Processing), hardware design, and audio simulation.

### Repository Structure

- `firmware/` - Main embedded C++ code for the Daisy Seed microcontroller
  - `src/` - Source code including DSP effects, hardware abstractions, and utilities
  - `CMakeLists.txt` - CMake build configuration
  - `Makefile` - Alternative make-based build system
- `hardware/` - KiCad PCB design files and fabrication outputs
- `simulator/` - Desktop audio simulation using PortAudio
- `libDaisy/` - Git submodule for Daisy hardware abstraction layer
- `DaisySP/` - Git submodule for Daisy Signal Processing library

## Development Context

### Technology Stack
- **Language**: C++ (firmware), C (DSP kernels)
- **Platform**: Daisy Seed (ARM Cortex-M7)
- **Audio Libraries**: DaisySP, libDaisy
- **Build System**: CMake and Make
- **Hardware**: Custom PCB with audio I/O, potentiometers, switches, LEDs

### Key Concepts
- **Real-time Audio Processing**: All audio code must be real-time safe (no malloc, minimal stack usage)
- **Fixed-point vs Floating-point**: Consider performance implications on embedded hardware
- **Buffer Management**: Audio processed in blocks (typically 48-64 samples)
- **Hardware Abstraction**: Platform-specific code isolated in platform/ directory

## Coding Guidelines

### Audio DSP Code
- Prioritize performance and deterministic execution
- Use const correctness for audio parameters
- Avoid dynamic memory allocation in audio callbacks
- Consider SIMD optimizations where applicable
- Follow real-time audio best practices (avoid blocking operations)

### Embedded Development
- Mind memory constraints (192KB RAM, 512KB Flash on Daisy Seed)
- Use appropriate data types (prefer float for audio, uint32_t for counters)
- Consider power consumption in design decisions
- Validate hardware pin assignments against schematic

### Code Organization
- Keep DSP algorithms and effects in `src/dsp/` directory
- Hardware-specific abstractions in `src/hardware/` and `src/platform/`
- Utility classes in `src/utils/`
- Application logic in `src/app/`

### Code Style and Formatting
- **Formatting**: Project uses clang-format with Google style base (see `firmware/.clang-format`)
  - 4-space indentation
  - 100 character line limit
  - Specific brace and function formatting rules
- **Naming Conventions**:
  - Use descriptive names for audio parameters (e.g., `delayTimeMs`, `feedbackGain`)
  - C-style structs with `_t` suffix (e.g., `delay_t`, `biquad_t`)
  - C++ classes use CamelCase
  - Functions use snake_case (e.g., `delay_init`, `biquad_process`)
  - Hardware registers and constants in UPPERCASE
  - Audio buffer variables often named `in`, `out`, `left`, `right`

### Code Patterns
- **DSP Structures**: Use C-style structs with init/process function pairs
  ```c
  typedef struct {
      float* buffer;
      int write_head;
      // ... other members
  } delay_t;
  
  void delay_init(delay_t* d, int buffer_size);
  float delay_process(delay_t* d, float input);
  ```
- **Hardware Abstractions**: Use C++ classes for hardware interfaces
- **Memory Management**: Custom allocator in `platform/memory.h`

## Build and Testing

### Building Firmware
```bash
cd firmware
# Using CMake (preferred)
mkdir build && cd build
cmake ..
make

# Using Make (legacy)
make
```

### Code Formatting
```bash
# Format code according to project standards
cd firmware
clang-format -i src/**/*.cpp src/**/*.h
```

### Testing
- Use the simulator in `simulator/` for rapid prototyping
- Hardware-in-the-loop testing on actual Daisy Seed
- Audio quality testing with test signals and oscilloscope

### Building Simulator
```bash
cd simulator
# Requires: portaudio, gtk4, fftw3f libraries
./build_pa.sh
./test_pa
```

### Dependencies
- Ensure git submodules are initialized: `git submodule update --init --recursive`
- libDaisy and DaisySP must be properly linked
- For simulator: PortAudio library required

## Common Tasks

### Adding New Effects
1. Create effect class in `src/dsp/` directory
2. Implement `Process(float input)` method for audio processing
3. Add parameter controls in main audio callback
4. Update hardware mappings for potentiometers/switches
5. Test in simulator first, then deploy to hardware

### Hardware Modifications
1. Update pin definitions in hardware headers
2. Modify initialization code in platform-specific files
3. Update CMakeLists.txt if new source files added
4. Verify changes don't exceed memory constraints

### Performance Optimization
- Profile using audio callback timing measurements
- Consider lookup tables for expensive math operations
- Optimize inner loops in DSP processing
- Balance between code clarity and performance

## Audio Engineering Notes

### Sample Rate and Timing
- Default sample rate: 48kHz (configurable)
- Audio block size: 48-64 samples typical
- Consider Nyquist frequency for filter design
- Account for processing latency in delay effects

### Effect Categories Implemented
- **Delay**: Multi-tap delays with feedback control
- **Modulation**: Vibrato, Chorus effects
- **Harmonization**: Pitch shifting and harmonizer
- **Filtering**: Biquad filters, SVF (State Variable Filter)
- **Dynamics**: Overdrive, compression

### Audio Quality Considerations
- Avoid aliasing in modulation effects
- Use appropriate filter slopes for audio band limiting
- Consider headroom and clipping in gain stages
- Test with various input signals (sine, square, real instruments)

## Troubleshooting

### Common Issues
- **Build Failures**: Check submodule status and dependencies
- **Audio Dropouts**: Review real-time safety in audio callback
- **Memory Issues**: Monitor stack and heap usage
- **Hardware Issues**: Verify pin assignments and electrical connections

### Debugging
- Use hardware debugger for firmware issues
- Audio scope for signal analysis
- Serial output for runtime debugging (avoid in audio callback)
- Simulator for algorithm development and testing

## Integration Notes

When working on this codebase:
- Understand the real-time constraints of audio processing
- Test changes both in simulator and on hardware
- Consider the user experience (knob feel, LED feedback, audio quality)
- Maintain compatibility with existing hardware design
- Document any new effects or significant algorithm changes