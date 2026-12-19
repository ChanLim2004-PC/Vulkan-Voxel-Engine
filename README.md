<img width="1642" height="845" alt="image" src="https://github.com/user-attachments/assets/a5ecb959-31c3-43c2-8455-b6008b5664f5" />

# Vulkan 1.3 GPU-Driven Voxel Terrain Engine

[![C++](https://img.shields.io/badge/C++-17/20-blue.svg)](https://isocpp.org/)
[![Vulkan](https://img.shields.io/badge/Vulkan-1.3-red.svg)](https://www.vulkan.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20(WSL2)-lightgrey.svg)]()

A real-time, **GPU-driven voxel terrain engine** built from scratch in C++ and Vulkan 1.3. Designed to explore modern graphics architectures, this project shifts terrain generation, chunk management, culling, and draw command submission off the CPU and onto the GPU using Compute Shaders, Buffer Device Address (BDA), Multi-Draw Indirect (MDI), and Ray Tracing.

> **Performance Highlight:** Offloading terrain generation and rendering pipelines to the GPU improved performance from **700 FPS (1.43 ms)** to **1,400 FPS (0.71 ms)**—a **2x speedup / ~50% frame time reduction** on identical terrain chunk workloads.

---

## 🎯 Key Features & Technical Highlights

* **GPU-Driven Rendering Pipeline:**
  * **Compute Shader Terrain Generation:** Procedural 3D Perlin Noise and Marching Cubes surface extraction executed directly on the GPU.
  * **Multi-Draw Indirect (MDI):** Single `vkCmdDrawIndexedIndirect` call per pass to eliminate CPU draw-call overhead.
  * **Buffer Device Address (BDA):** Direct GPU pointer passing via Push Constants for flexible, bindless-style SSBO access.
* **Memory & Synchronization Management:**
  * **Fine-Grained Synchronization:** Utilizes `vkCmdPipelineBarrier2` (Vulkan 1.3 Sync2) on unified graphics/compute queues to avoid unnecessary semaphore overhead.
  * **Spatial Ring-Buffer Chunk Mapping:** 3D modulo (`mod3D`) chunk-to-slot mapping with `ACTIVE | DIRTY` bitflag states for dynamic infinite-terrain streaming.
  * **Fixed Memory vs. Prefix Sum Trade-Off:** Evaluated GPU Prefix Sum compaction vs. fixed-slot allocation; opted for fixed-slot memory to eliminate CPU-GPU sync stalls and offset invalidation during active chunk updates.
* **Culling & Visuals:**
  * **Frustum & Occlusion Culling:** GPU-side visibility culling against chunk AABBs stored in metadata buffers.
  * **Texturing & Ray Tracing Exploration:** Triplanar/terrain texturing pipeline and foundational hardware Ray Tracing integration (Parts 9–10).
* **Debugging & Profiling:**
  * Verified shader stage inputs/outputs, Push Constant alignment (`alignas(16)`), and indirect command arguments using **RenderDoc**.

---

## 🏗️ Architecture Overview

```text
[CPU] Update Camera & World Chunk Coords
  │
  ▼ (Push Constants + BDA Pointers)
[GPU Compute Pass 1] Chunk Validation & Dirty Flagging (mod3D slot mapping)
  │
  ▼ (vkCmdPipelineBarrier2)
[GPU Compute Pass 2] Perlin Noise & Marching Cubes Generation ──► Vertex/Index SSBOs
  │
  ▼ (vkCmdPipelineBarrier2)
[GPU Compute Pass 3] Frustum & Occlusion Culling ──► VkDrawIndexedIndirectCommand Buffer
  │
  ▼ (vkCmdPipelineBarrier2)
[GPU Graphics Pass] Multi-Draw Indirect (MDI) Rendering + Texturing
```

---

## 📊 Performance Benchmarks

| Optimization Milestone | FPS | Frame Time (ms) | Notes |
| :--- | :---: | :---: | :--- |
| Baseline Terrain Pipeline | ~700 FPS | ~1.43 ms | Prior to full GPU-driven culling & indirect submission |
| **GPU-Driven + Compute + MDI** | **~1,400 FPS** | **~0.71 ms** | **~50% reduction in frame time** (identical terrain workload) |

---


## 🛠️ Tech Stack & Tools

* **Languages:** C++ (17/20), GLSL
* **Graphics API:** Vulkan 1.3 (Compute, Sync2, BDA, MDI, Ray Tracing)
* **Debugging & Profiling:** RenderDoc, Vulkan Validation Layers
* **Build & Environment:** CMake, Windows / Linux (WSL2 Ubuntu)

---

## 🚀 Future Roadmap

* **Lightweight Flight Simulation Mode:** Adding 3-DOF/6-DOF flight controls, real-time AGL (Above Ground Level) terrain height queries, and collision detection for dynamic high-speed chunk streaming tests.
* **GPU Timestamp Profiling:** Adding automated per-pass GPU duration readouts via Vulkan Timestamp Queries.

---

## 👤 Author

**Chan Lim** — B.S. Computer Science Student @ Dankook University  
* GitHub: [@ChanLim2004-PC](https://github.com/ChanLim2004-PC)
* Technical Blog: [Velog Devlog](https://velog.io/@lim73011968/posts)
