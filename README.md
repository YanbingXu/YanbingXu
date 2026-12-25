# Yanbing Xu

**GPU Systems & Real-Time Graphics Engineer**  
Building across the GPU stack — from user-mode drivers, telemetry & cloud-native GPU infrastructure to hardware ray tracing and interactive 3D graphics.

---

## Focus Areas

| Domain | What I Work On |
| :--- | :--- |
| **GPU Systems & Runtime** | User-Mode Driver (UMD) & compute runtime architecture, execution/memory semantics, hardware-software co-design |
| **Observability & Validation** | GPU management & diagnostics (SMI), telemetry exporters, stress/validation suites, system-level profiling |
| **Cloud-Native GPU Infra** | GPU container runtime/toolkit integration, Kubernetes Device Plugin, multi-GPU resource scheduling |
| **Real-Time Graphics & Sim** | Real-time ray tracing (Metal / Vulkan / DXR), PBR/IBL & global illumination, OpenUSD / Hydra simulation pipelines |

> *Most of my GPU driver, diagnostics, and cloud-native infrastructure work lives in private/proprietary repositories. Below are selected public personal projects.*

---

## Selected Public Projects

### [Cassette (`cassette-ios`)](https://github.com/YanbingXu/cassette-ios)
**Open-source 3D Metal virtual cassette player for iOS & iPadOS**  
`Swift 6` · `Metal PBR / IBL` · `Live Stereo Tape DSP` · `XPBD Physics`

- Forward PBR chassis rendering with anisotropic brushed aluminum, Khronos Neutral tone mapping, attitude-driven studio IBL, and translucent 3-gear drive train
- Direct 3D physical key interaction, live stereo `AVAudioSourceNode` analog tape DSP, and XPBD loose-tape jam winding physics

<p align="center">
  <img src="https://raw.githubusercontent.com/YanbingXu/cassette-ios/main/evidence/V1.6/themes/t01-silver.png" width="32%" alt="T-01 Classic Silver PBR" />
  <img src="https://raw.githubusercontent.com/YanbingXu/cassette-ios/main/evidence/V1.6/themes/c03-transparent.png" width="32%" alt="C-03 Clear Edition" />
  <img src="https://raw.githubusercontent.com/YanbingXu/cassette-ios/main/evidence/V1.6/simulator/ipad-pro-v16-workbench.png" width="32%" alt="iPad Pro Studio Workbench" />
</p>

### [RTR Metal](https://github.com/YanbingXu/RTR_Metal)
**Hardware-accelerated real-time ray tracing engine for Apple Silicon**  
`C++20` · `Metal Ray Tracing` · `CMake` · `GoogleTest`

- Modular static library (`RTRMetalEngine`) with CLI and interactive macOS on-screen demos
- Integrated Metal shader compilation pipeline and GPU image-hash regression testing via CTest

### [ChatGPT Navigator](https://github.com/YanbingXu/chatgpt-navigator)
**Browser extension adding timeline navigation & local folder management to ChatGPT**  
`TypeScript` · `Chrome Extension`

- Dynamic turn-by-turn vertical timeline bar for long conversations and native-style sidebar session folders

---

## Core Tech Stack

- **Languages**: C++ (C++20), C, Go, Swift 6, Python, TypeScript
- **GPU & Graphics**: Metal, Vulkan, DXR / DirectX, CUDA-like Compute Runtimes, OpenUSD / Hydra, PhysX
- **Systems & Infra**: Linux, Docker / Container Runtime, Kubernetes Device Plugin, CMake, Profiling & Diagnostics

---

## Contact

- Email: [edithxu1025@gmail.com](mailto:edithxu1025@gmail.com)
- GitHub: [@YanbingXu](https://github.com/YanbingXu)
