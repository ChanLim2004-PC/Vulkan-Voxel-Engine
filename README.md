<img width="1642" height="845" alt="image" src="https://github.com/user-attachments/assets/a5ecb959-31c3-43c2-8455-b6008b5664f5" />

# Vulkan 1.3 GPU-Driven Voxel Terrain Engine

A real-time **GPU-driven voxel terrain engine** built from scratch in C++ and Vulkan 1.3.  
Procedural terrain generation, chunk streaming, visibility culling, and draw command submission all run on the GPU using Compute Shaders and Indirect Drawing.

> **Platform Status:** Developed and tested on **Windows** (NVIDIA RTX 5070). Linux / WSL2 builds have not been tested yet.

---

## Measured Performance

Benchmarked via C++ `std::chrono` frame-time logs and verified in RenderDoc.

| Feature / Test Case | Grid Size | Before | After | Key Optimization |
| :--- | :--- | :--- | :--- | :--- |
| **Incremental Chunk Streaming** *(Current)* | `22×8×22` (3,872 chunks) | Rebuilding full volume on movement | **1,289–1,468 FPS** *(0.68–0.78 ms)* | Fixed-Slot 3D ring buffer (`safeMod3D`) regenerates only newly entered chunks |
| **GPU Frustum Culling** | `22×22×22` | 650–825 FPS *(1.21–1.54 ms)*, **1,331 draw calls** | **945–974 FPS** *(1.03–1.06 ms)*, **256 draw calls** | Compute frustum culling + `vkCmdDrawIndexedIndirectCount` (**-80.8% draw calls**) |
| **Time-Sliced Batching** *(Earlier Prototype)* | `17×17×17` (~786K tris) | Single-frame stutter on movement | **Stutter-free streaming** *(1,700–1,800 FPS, ~0.1s per full rebuild)* | Split rebuilds into 216 `3×3×3` batches with Front/Back double buffers |
| **Inline Ray Query Shadows** *(Experimental)* | `8×4×8` | Rasterized baseline | **~50 FPS** | Per-chunk indirect BLAS + TLAS + `rayQueryEXT` shadows |

---

## Current Architecture

1. **GPU Procedural Generation:**  
   Compute shaders (`8×8×8` workgroups, each thread looping `4×4×4` to cover a `32³` chunk) evaluate **2D multi-octave Perlin Noise (fBm)** into a 3D density field (`surfaceY - pos.y`) and extract mesh geometry with **Marching Cubes**. Height-based terrain colors (ground, grass, rock, snow) are blended in the fragment shader using `smoothstep` and `mix`.
2. **Fixed-Slot 3D Ring Buffer:**  
   Each chunk maps to a fixed VRAM region (`firstVertex = chunkID * 25000`) using a negative-safe 3D modulo (`safeMod3D`). A `prevCordBuffer` stores each slot's last world coordinate so unchanged chunks return early and only newly entered chunks rebuild in place.
3. **Non-Indexed `vkCmdDrawIndirect` & `ChunkMetaData`:**  
   Each chunk owns a `ChunkMetaData` entry holding its `VkDrawIndirectCommand`, AABB bounds, `chunkID`, and `ACTIVE (1u) | DIRTY (2u)` bitflags. Because Marching Cubes outputs unshared triangles, switching from indexed drawing to `vkCmdDrawIndirect` eliminates the redundant index buffer and simplifies fixed-slot addressing.
4. **Modern Vulkan 1.3 Pipeline:**  
   Uses **Buffer Device Address (BDA)** via Push Constants instead of heavy descriptor bindings, **Dynamic Rendering** (`vkCmdBeginRendering`), and **Synchronization2** (`vkCmdPipelineBarrier2`) to synchronize Compute-to-Graphics stages on a shared queue.

---

## Engineering Trade-Offs & Architectural Evolution

The engine went through multiple iterations as requirements shifted from static batch rendering toward incremental chunk streaming and hardware ray tracing.

### 1. Cutting `atomicAdd` Contention with Shared Memory
- **Problem:** Executing a global `atomicAdd` on the indirect command buffer per voxel caused threads to stall waiting on each other.
- **Solution:** Accumulated triangle counts per workgroup inside `shared uint groupTriangleCount`, then executed **a single global `atomicAdd` per workgroup** from `gl_LocalInvocationIndex == 0`.

### 2. Moving from Front/Back Double Buffering to a Fixed-Slot Ring Buffer
- **Earlier Design:** Rebuilding a `17×17×17` grid (~786,080 triangles) in one frame caused severe hitches. Splitting work into 216 `3×3×3` batches into a Back Buffer and swapping (`std::swap`) with the Front Buffer eliminated stuttering, and replacing CPU readback (`vmaMapMemory` + `vmaInvalidateAllocation`) with a GPU-side `atomicAdd` offset allocator removed CPU stalls.
- **Why Replaced:** Appending all chunks into one shared buffer via `atomicAdd` interleaved vertices in arbitrary thread completion order, losing per-chunk ownership. That blocked per-chunk incremental updates and per-chunk Ray Tracing BLAS builds, leading to the current **Fixed-Slot 3D Ring Buffer**.

### 3. Why Prefix Sum Compaction Was Prototyped and Dropped
- **Goal:** Fixed-Slot memory leaves unused VRAM when a chunk has few or zero triangles. I prototyped tight vertex packing using Prefix Sum (`voxel_count.comp` → Prefix Sum → vertex write).
- **What Was Built:** Implemented both a **CPU Prefix Sum** pass and a **GPU shared-memory Prefix Sum** (`shared uint temp[1024]` parallel scan).
- **Why Dropped:**
  1. **Broke incremental streaming:** Whenever one chunk changed vertex count, packed `firstVertex` offsets shifted for subsequent chunks—corrupting untouched chunks that were skipped.
  2. **Disproportionate complexity:** The CPU pass introduced CPU-GPU sync stalls, while scaling the GPU scan beyond the 1,024-thread single-workgroup limit required multiple additional scan shaders and barriers. Fixed-Slot memory delivered much higher stability and frame rates.

### 4. GPU Frustum Culling & `std140` Packing
- Tested chunk bounding spheres against normalized view-space frustum plane normals in a Compute Shader and compacted visible draw commands via `atomicAdd` into `vkCmdDrawIndexedIndirectCount`.
- Reduced visible draw calls from **1,331 → 256** on a `22×22×22` scene (+100–150 FPS) and explicitly grouped `std140` UBO fields into 16-byte rows to avoid GLSL padding bugs.

| Without Culling (1,331 Draw Calls) | With Culling (256 Draw Calls) |
| :---: | :---: |
| <img height="286" alt="Without Culling - 1,331 Draw Calls" src="https://github.com/user-attachments/assets/c2108f0c-3674-4e21-9585-9a90ff95e19a" /> | <img height="286" alt="With Culling - 256 Draw Calls" src="https://github.com/user-attachments/assets/de0128a3-f8b3-4547-8eef-9619d46e1d04" /> |

### 5. Experimental Hardware Ray Tracing
- Enabled `VK_KHR_acceleration_structure`, `VK_KHR_ray_query`, and `VK_KHR_deferred_host_operations`.
- Built per-dirty-chunk **BLAS** structures indirectly (`vkCmdBuildAccelerationStructuresIndirectKHR`), assembled a world **TLAS**, and traced inline shadow rays in the fragment shader (`rayQueryEXT`).
- **Outcome:** Shadows functioned accurately, but frame rate dropped to ~50 FPS on an `8×4×8` grid. Kept as an experimental study rather than the default path pending further BVH update optimization.

---

## Some Low-Level Debugging Highlights

- **Push Constant Alignment Corruption (RenderDoc):** Passing an unaligned struct produced `nan` matrix values and invalid buffer addresses (`0x0000000000000001`). Inspected the raw Push Constant byte layout in RenderDoc, fixed alignment (`alignas(16)`), and split Compute and Graphics Push Constants into separate minimal structs.

- **Negative Modulo Bug in GLSL (`safeMod3D`):** Computing ring-buffer IDs with `((v % m) + m) % m` broke on negative chunk coordinates (e.g., `-1` implicitly converted against unsigned `22u` yielded `4,294,967,295 % 22 = 9` instead of `21`). Fixed with float-based Euclidean modulo: `ivec3(c - d * floor(c / d))`.
- **256-Byte Ray Tracing Scratch Buffer Alignment:** Hit Vulkan Validation Layer error `VUID-vkCmdBuildAccelerationStructuresKHR-pInfos-03718` (`0x305d33a04` not 256-byte aligned). Resolved by padding scratch allocation by `+256` bytes and aligning the device address via `(rawScratch + 255ULL) & ~255ULL`.
- **Host-to-GPU Cache Visibility:** Flushed initial CPU-side writes to `prevCordBuffer` and `ChunkMetaData` explicitly with `vmaFlushAllocation` and synchronized with a `VK_PIPELINE_STAGE_HOST_BIT` → `VK_PIPELINE_STAGE_COMPUTE_SHADER_BIT` pipeline barrier.

---

## Tech Stack

- **Languages:** C++, GLSL
- **Graphics API:** Vulkan 1.3 (Dynamic Rendering, Compute Shaders, Synchronization2, Buffer Device Address, Indirect / Indirect Count Draw, Ray Query & Acceleration Structures)
- **Libraries:** `vk-bootstrap`, Vulkan Memory Allocator (`VMA`), `SDL`, `GLM`, `Dear ImGui`, `fmt`
- **Tools:** RenderDoc, Vulkan Validation Layers, CMake, Neovim

---

## Planned Next Steps

- **Lightweight Flight Simulation Mode:** Adding flight controls, real-time AGL (Above Ground Level) terrain height queries, and collision detection to stress-test high-speed chunk streaming.
- **Linux Build Verification:** Auditing CMake paths, shader loading, and Vulkan extension fallbacks on Linux.

---

## Author

**Chan Lim** — B.S. Computer Science Student @ Dankook University  
**GitHub:** [@ChanLim2004-PC](https://github.com/ChanLim2004-PC)
