<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="Yanbing Xu — GPU Systems & Real-Time Graphics Engineer" src="./assets/hero-dark.svg" width="100%" />
  </picture>
</p>

## Full-Stack GPU Focus

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/stack-light.svg" />
    <img alt="Full-Stack GPU Engineering Architecture" src="./assets/stack-dark.svg" width="100%" />
  </picture>
</p>

> *Most of my GPU user-mode driver, telemetry/validation, and cloud-native GPU infrastructure work lives in private/proprietary repositories. Below are selected public personal projects.*

---

## Selected Public Projects

### [Cassette (`cassette-ios`)](https://github.com/YanbingXu/cassette-ios)

<p>
  <img src="https://img.shields.io/badge/Swift_6-161B22?style=flat-square&logo=swift&logoColor=F05138" alt="Swift 6" />
  <img src="https://img.shields.io/badge/Metal_PBR_%2F_IBL-161B22?style=flat-square&logo=apple&logoColor=FFFFFF" alt="Metal PBR / IBL" />
  <img src="https://img.shields.io/badge/Live_Stereo_Tape_DSP-161B22?style=flat-square&color=EA580C" alt="Live Stereo Tape DSP" />
  <img src="https://img.shields.io/badge/XPBD_Physics-161B22?style=flat-square&color=0284C7" alt="XPBD Physics" />
  <img src="https://img.shields.io/badge/License-MIT-161B22?style=flat-square" alt="MIT License" />
</p>

Open-source 3D virtual cassette player for iOS & iPadOS — anisotropic brushed-aluminum PBR chassis with Khronos Neutral tone mapping, translucent 3-gear mechanical drive train, direct 3D physical key interaction, live stereo `AVAudioSourceNode` analog tape DSP, and XPBD loose-tape jam physics.

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="https://github.com/YanbingXu/cassette-ios">
        <img src="https://raw.githubusercontent.com/YanbingXu/cassette-ios/main/evidence/V1.6/themes/t01-silver.png" alt="T-01 Classic Silver PBR" />
      </a>
      <br />
      <sub><b>T-01 Classic Silver</b> · Metal PBR &amp; IBL</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/YanbingXu/cassette-ios">
        <img src="https://raw.githubusercontent.com/YanbingXu/cassette-ios/main/evidence/V1.6/themes/c03-transparent.png" alt="C-03 Clear Edition" />
      </a>
      <br />
      <sub><b>C-03 Clear Edition</b> · 3-Gear Drive Train</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/YanbingXu/cassette-ios">
        <img src="https://raw.githubusercontent.com/YanbingXu/cassette-ios/main/evidence/V1.6/simulator/ipad-pro-v16-workbench.png" alt="iPad Pro Studio Workbench" />
      </a>
      <br />
      <sub><b>iPad Pro Workbench</b> · Dual-Column Studio</sub>
    </td>
  </tr>
</table>

<br />

<table>
  <tr>
    <td valign="top" width="50%">
      <h3><a href="https://github.com/YanbingXu/RTR_Metal">RTR Metal</a></h3>
      <p>
        <img src="https://img.shields.io/badge/C%2B%2B20-161B22?style=flat-square&logo=cplusplus&logoColor=00599C" alt="C++20" />
        <img src="https://img.shields.io/badge/Metal_Ray_Tracing-161B22?style=flat-square&logo=apple&logoColor=FFFFFF" alt="Metal RT" />
        <img src="https://img.shields.io/badge/CMake_%2B_CTest-161B22?style=flat-square&logo=cmake&logoColor=064F8C" alt="CMake" />
      </p>
      <p>Hardware-accelerated real-time ray tracing engine built for Apple Silicon.</p>
      <ul>
        <li>Reusable <code>RTRMetalEngine</code> static library with CLI &amp; macOS on-screen demos</li>
        <li>Integrated Metal shader compilation &amp; GPU image-hash regression suite</li>
      </ul>
    </td>
    <td valign="top" width="50%">
      <h3><a href="https://github.com/YanbingXu/chatgpt-navigator">ChatGPT Navigator</a></h3>
      <p>
        <img src="https://img.shields.io/badge/TypeScript-161B22?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" />
        <img src="https://img.shields.io/badge/Chrome_Extension-161B22?style=flat-square&logo=googlechrome&logoColor=4285F4" alt="Chrome Extension" />
      </p>
      <p>Lightweight browser extension bringing structured navigation to long ChatGPT workflows.</p>
      <ul>
        <li>Dynamic vertical turn-by-turn timeline with smooth jump-to-message</li>
        <li>Native-feeling local session folders with drag-and-drop &amp; dark/light parity</li>
      </ul>
    </td>
  </tr>
</table>

---

## Core Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Languages** | ![C++20](https://img.shields.io/badge/C%2B%2B20-161B22?style=flat-square&logo=cplusplus&logoColor=00599C) ![C](https://img.shields.io/badge/C-161B22?style=flat-square&logo=c&logoColor=A8B9CC) ![Go](https://img.shields.io/badge/Go-161B22?style=flat-square&logo=go&logoColor=00ADD8) ![Swift 6](https://img.shields.io/badge/Swift_6-161B22?style=flat-square&logo=swift&logoColor=F05138) ![Python](https://img.shields.io/badge/Python-161B22?style=flat-square&logo=python&logoColor=3776AB) ![TypeScript](https://img.shields.io/badge/TypeScript-161B22?style=flat-square&logo=typescript&logoColor=3178C6) |
| **GPU & Graphics** | ![Metal](https://img.shields.io/badge/Apple_Metal-161B22?style=flat-square&logo=apple&logoColor=FFFFFF) ![Vulkan](https://img.shields.io/badge/Vulkan-161B22?style=flat-square&logo=vulkan&logoColor=AC162C) ![DXR](https://img.shields.io/badge/DirectX_%2F_DXR-161B22?style=flat-square) ![Compute Runtime](https://img.shields.io/badge/UMD_%2F_Compute_Runtime-161B22?style=flat-square&logo=nvidia&logoColor=76B900) ![OpenUSD](https://img.shields.io/badge/OpenUSD_%2F_Hydra-161B22?style=flat-square) ![PhysX](https://img.shields.io/badge/PhysX-161B22?style=flat-square) |
| **Systems & Infra** | ![Linux](https://img.shields.io/badge/Linux-161B22?style=flat-square&logo=linux&logoColor=FCC624) ![Docker](https://img.shields.io/badge/Container_Runtime-161B22?style=flat-square&logo=docker&logoColor=2496ED) ![Kubernetes](https://img.shields.io/badge/Kubernetes_Device_Plugin-161B22?style=flat-square&logo=kubernetes&logoColor=326CE5) ![CMake](https://img.shields.io/badge/CMake-161B22?style=flat-square&logo=cmake&logoColor=064F8C) ![Profiling](https://img.shields.io/badge/GPU_Profiling_%26_SMI-161B22?style=flat-square) |

---

<p align="center">
  <a href="mailto:edithxu1025@gmail.com">
    <img src="https://img.shields.io/badge/Email-edithxu1025%40gmail.com-161B22?style=flat-square&logo=gmail&logoColor=EA4335" alt="Email" />
  </a>
  &nbsp;
  <a href="https://github.com/YanbingXu">
    <img src="https://img.shields.io/badge/GitHub-%40YanbingXu-161B22?style=flat-square&logo=github&logoColor=FFFFFF" alt="GitHub" />
  </a>
</p>
