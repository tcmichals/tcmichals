## Hi 👋, I'm Tim Michals

**Embedded Linux, Kernel & FPGA engineer** — silicon → mainline kernel → deterministic real-time control.  
I bring up ARM64 SoCs on mainline Linux `PREEMPT_RT`, replace proprietary BSP blobs with upstreamable open-source drivers (NPU, Hardware ISP, VPU, RISC-V RemoteProc), and build FPGA/MCU real-time offload frameworks for autonomous flight systems.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tcmichals)
[![Blog](https://img.shields.io/badge/All_Things_Embedded-FF5722?style=for-the-badge&logo=blogger&logoColor=white)](https://allthingsembedded.blogspot.com/)
[![Hackster.io](https://img.shields.io/badge/Hackster.io-2E9FE6?style=for-the-badge)](https://github.com/tcmichals/HacksterIO)
[![Linux Kernel](https://img.shields.io/badge/Mainline_Linux-7.1_PREEMPT__RT-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://github.com/tcmichals/linux-cubie)
[![RISC-V](https://img.shields.io/badge/RISC--V-XuanTie_E906_%2F_E902-283272?style=for-the-badge)](https://github.com/tcmichals/RISCV_Linux_T527_A733)

---

## 🚀 Featured Open-Source Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/tcmichals/AbstractX"><img src="https://raw.githubusercontent.com/tcmichals/AbstractX/main/docs/media/end_to_end_walkthrough.gif" alt="AbstractX Co-Design & SpecTrace Studio Walkthrough" width="100%"></a>
      <b><a href="https://github.com/tcmichals/AbstractX">AbstractX</a></b> · <a href="https://github.com/tcmichals/AbstractX/blob/main/docs/SPECTRACE_GUIDE.md">SpecTrace Studio</a><br>
      High-speed hardware-software co-design framework: <b>C++20 coroutines</b>, zero dynamic heap, I/O accelerators own every sensor bus (XuanTie E906/E902, Pico 2, FPGA <code>pio2</code>/Wishbone) with <b>SpecTrace</b> observability & trace tooling. Silicon-measured on Cubie A5E: <b>~6 µs</b> DRDY→DMA, <b>~31 µs</b> edge→coroutine.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/tcmichals/cubie-a5e"><img src="https://raw.githubusercontent.com/tcmichals/cubie-a5e/main/docs/articles/media/a733_zero_copy_vision_npu_ve_pipeline.png" alt="Allwinner A733 Zero-Copy Vision, ISP 602, NPU & VPU Pipeline" width="100%"></a>
      <b><a href="https://github.com/tcmichals/cubie-a5e">cubie-a5e</a></b><br>
      Mainline Linux 7.1 <code>PREEMPT_RT</code> & Buildroot platform for <b>Radxa Cubie A5E</b> (T527) and unified <b>Cubie A7A / A7Z v2</b> (A733). Dual 4-lane IMX214 → Hardware ISP 602 → zero-copy Cedrus H.264/H.265 & 3.0 TOPS NPU.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/tcmichals/cubie-a5e/blob/main/docs/common/NPU_ACCELERATION_GUIDE.md"><img src="https://raw.githubusercontent.com/tcmichals/cubie-a5e/main/docs/articles/media/etnaviv_teflon_driver_ai_stack.png" alt="Mainline Etnaviv + Mesa Teflon Open-Source NPU Stack" width="100%"></a>
      <b><a href="https://github.com/tcmichals/cubie-a5e/blob/main/docs/common/NPU_ACCELERATION_GUIDE.md">Open-Source Allwinner VIP9000 NPU (etnaviv + Mesa Teflon)</a></b><br>
      100% open-source 3.0 TOPS NPU stack replacing closed <code>galcore</code>/VIPLite blobs on Linux 7.1: <b>203 FPS MobileNetV1</b> (4.92 ms), <b>186 FPS MobileNetV2</b>, PPU compute shaders (0.073 ms), and zero-copy V4L2 <code>dma-buf</code> PRIME.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/tcmichals/RISCV_Linux_T527_A733"><img src="https://raw.githubusercontent.com/tcmichals/cubie-a5e/main/docs/articles/media/a733_e902_system_topology.svg" alt="XuanTie E906 and E902 RemoteProc Topology" width="100%"></a>
      <b><a href="https://github.com/tcmichals/RISCV_Linux_T527_A733">RISCV_Linux_T527_A733</a> · <a href="https://github.com/tcmichals/rpmsg-neo">rpmsg-neo</a></b><br>
      Mainline Linux <code>sunxi_rproc</code> + <code>sun55i-msgbox</code> + VirtIO RPMsg IPC for Allwinner XuanTie E906 (T527) and E902 (A733) real-time RISC-V cores. <b>14.5 µs</b> UIO/SRAM RTT, <b>82.5 µs</b> SRAM RPMsg (25k msgs/s, 0 drops).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/tcmichals/pio2">pio2</a> · <a href="https://github.com/tcmichals/abstractx-fpga">abstractx-fpga</a> · <a href="https://github.com/tcmichals/abstractx-pico2-offload">abstractx-pico2-offload</a></b><br>
      <b>RP2040 / RP2350 PIO in SystemVerilog for FPGAs</b> — 4 state machines, shared 32-word instruction RAM, FIFOs, side-set, AXI4-Lite, bidirectional DShot600, ESC passthrough, cocotb/Verilator tests &amp; real-RTL single-step visual debugger, plus Wishbone/TLP FPGA &amp; Pico 2 offload companions.
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/tcmichals/flight">flight</a> · <a href="https://github.com/tcmichals/inav">INAV on AbstractX</a> · <a href="https://github.com/tcmichals/linux-cubie">linux-cubie</a> · <a href="https://github.com/tcmichals/python-imgui-esc-configurator">python-imgui-esc-configurator</a> · <a href="https://github.com/tcmichals/cyc1000">cyc1000</a></b><br>
      Next-gen <b>INAV</b> autonomous flight controller built on <b>AbstractX</b> (<code>repo</code> manifest uniting INAV, AbstractX, FPGA IP, PIO2, and mainline Linux 7.1 with CMake SITL &amp; SpecTrace), plus Python/ImGui ESC configurator and Cyclone 10 FPGA projects.
    </td>
  </tr>
</table>

---

## ⚡ Verified Silicon Highlights

| Subsystem | Platform | Verified Result |
| :--- | :--- | :--- |
| **3.0 TOPS NPU (`etnaviv` + Mesa Teflon)** | Cubie A7A / A7Z v2 (A733) | **203 FPS** MobileNetV1 (`4.92 ms`), **186 FPS** MobileNetV2, 6/6 bit-exact |
| **Zero-Copy Camera → ISP 602 → VPU** | Cubie A7A / A7Z v2 (A733) | **4-lane IMX214 ~47 FPS** RAW10 + NV12 ISP; **1080p30 H.264/H.265** @ <1.6% CPU |
| **RISC-V Co-Processor IPC** | Cubie A5E (E906) & A7A/A7Z (E902) | **14.5 µs** direct SRAM/UIO RTT; **82.5 µs** RPMsg (`20k/20k` 0 drops) |
| **Unified Multi-DTB Boot** | Cubie A7A (LPDDR5) & A7Z v2 (LPDDR4X) | Single `sdcard.img` auto-selecting DTB & board overlays via U-Boot `${fdtfile}` |

---

## 📝 Technical Write-Ups — [All Things Embedded Blog](https://allthingsembedded.blogspot.com/)

- [Freeing the Allwinner A733 3.0 TOPS NPU on Mainline Linux 7.1 (`etnaviv` + Mesa Teflon)](https://github.com/tcmichals/cubie-a5e/blob/main/docs/articles/hackster_a733_vip9000_npu_etnaviv_teflon.md)
- [203 FPS MobileNetV1 & the 10 Driver and Software Bugs We Solved](https://github.com/tcmichals/cubie-a5e/blob/main/docs/articles/part7_a733_npu_silicon_debugging_problems_solved.md)
- [NN Cores vs. PPU Shaders vs. ARM NEON vs. RISC-V E902 — When to Use Each](https://github.com/tcmichals/cubie-a5e/blob/main/docs/articles/part6_a733_npu_nn_vs_shaders_best_uses.md)
- [Allwinner A733 / T527 Camera, MIPI CSI-2 & Hardware ISP 602 Bring-Up Guide](https://github.com/tcmichals/cubie-a5e/blob/main/docs/common/CAMERA_V4L2_GUIDE.md)
- [Allwinner A733 Hardware Video Encoder Guide (Cedrus H.264 / H.265)](https://github.com/tcmichals/cubie-a5e/blob/main/docs/common/A733_VE_ENCODER_GUIDE.md)
