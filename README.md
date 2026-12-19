<img width="1642" height="845" alt="image" src="https://github.com/user-attachments/assets/a5ecb959-31c3-43c2-8455-b6008b5664f5" />

# Vulkan 1.3 GPU-Driven Voxel Terrain Renderer

A real-time, **GPU-driven voxel terrain engine** built from scratch in C++ and Vulkan 1.3. This project moves procedural terrain generation, chunk streaming, visibility culling, and draw command submission off the CPU and onto the GPU—documenting every architectural trade-off, memory alignment bug, and performance benchmark across a 10-part engineering devlog.

> **Platform Status:** Developed and benchmarked on **Windows**. Linux / WSL2 builds are currently **unverified** (not yet tested for cross-platform parity).

---

## Performance & Engineering Highlights

| Metric / Milestone | Before | After | Key Technique |
| :--- | :--- | :--- | :--- |
| **Core Pipeline Throughput** | ~700 FPS (~1.43 ms) | **~1,400 FPS (~0.71 ms)** | Offloaded terrain generation to Compute Shaders + Indirect Draw (~50% frame time reduction) |
| **GPU Frustum Culling** *(22×22×22 grid)* | 1,331 Draw Calls | **256 Draw Calls** | Compute shader frustum culling + `vkCmdDrawIndexedIndirectCount` (**-80.8% draw calls**, **+100–150 FPS**) |
| **Chunk Streaming Stutter** *(17×17×17 grid)* | Single-frame hitch (~786K tris) | **Zero-stall streaming** | Time-sliced 3×3×3 batch dispatches (216 frames, ~0.1s) + Front/Back double-buffered swap |
| **Hardware Ray Query Shadows** *(Experimental)* | Rasterized baseline | ~50 FPS *(8×4×8 grid)* | `VK_KHR_ray_query` + indirect BLAS builds; documented as an experimental branch due to frame-time cost |

---

## Key Technical Decisions & Architectural Evolution

The engine went through multiple architectural iterations as requirements shifted from static/batch terrain rendering toward incremental chunk streaming and hardware ray tracing. Below separates the **current design** from earlier approaches that were **superseded or rejected**.

### 1. Current Architecture: Fixed-Slot 3D Buffer & `vkCmdDrawIndirect`
- **In-Place Incremental Streaming (`mod3D`):** Replaced full-volume terrain rebuilds with a 3D modulo (`mod3D`) spatial ring buffer and **Fixed-Slot VRAM allocation**. Each chunk owns a deterministic slot in `ChunkMetaData` tracked with `ACTIVE` / `DIRTY` state, allowing only newly entered chunks to be regenerated in place without stalls.
- **Move to Non-Indexed `vkCmdDrawIndirect`:** Switched from `vkCmdDrawIndexedIndirect` to `vkCmdDrawIndirect` (`VkDrawIndirectCommand` stored per chunk). Because Marching Cubes outputs unshared per-cell triangle geometry, dropping the redundant index buffer reduced memory overhead and simplified fixed-slot vertex addressing.

### 2. Superseded & Rejected Approaches (Why They Were Replaced)
- **Superseded — Time-Sliced Full Rebuilds & Front/Back Double Buffering (Part 6):**
  - *Original Problem:* Dispatching a `17×17×17` volume (~786,080 triangles) in one frame caused severe hitches. Splitting work into `3×3×3` batches across 216 frames into a Back Buffer and swapping (`std::swap`) with the Front Buffer eliminated stalls at the time, alongside replacing CPU readback (`vmaMapMemory` + `vmaInvalidateAllocation`) with a GPU-side `atomicAdd` offset allocator.
  - *Why Retired:* Rebuilding the entire volume on movement did not scale cleanly to incremental per-chunk updates or persistent per-chunk BLAS ownership, so it was replaced by the in-place Fixed-Slot Ring Buffer.
- **Rejected — Prefix Sum Compaction (Part 8):**
  - *Trade-Off:* Evaluated Prefix Sum compaction to eliminate VRAM padding inside fixed slots. However, shifting `firstVertex` offsets on every update invalidated already-generated `ACTIVE` chunks and introduced multi-pass scan / synchronization complexity. Fixed-Slot allocation was chosen for predictable, stall-free streaming.

### 3. GPU Frustum Culling & `std140` UBO Packing (Part 7)
- Implemented view-space bounding-sphere frustum culling in a Compute Shader using normalized frustum plane normals and `atomicAdd` draw compaction, cutting visible draw calls from **1,331 → 256** on a `22×22×22` chunk test scene (+100–150 FPS gain).
- Explicitly packed `std140` uniform structs to 16-byte boundaries to avoid GLSL layout/padding mismatches.

### 4. Experimental Study: Hardware Ray Tracing & Inline Ray Query (Part 9–10)
- Enabled `VK_KHR_acceleration_structure`, `VK_KHR_ray_query`, and `VK_KHR_deferred_host_operations`.
- Built per-dirty-chunk **BLAS** structures using `vkCmdBuildAccelerationStructuresIndirectKHR` (handling Vulkan's 256-byte scratch buffer alignment via `(rawScratch + 255ULL) & ~255ULL`) and assembled a world **TLAS** referencing per-chunk BLAS device addresses.
- Implemented inline fragment-shader shadow rays (`rayQueryEXT`). Profiling showed performance dropping to ~50 FPS on an `8×4×8` grid, so ray tracing is documented as an experimental study rather than the default rendering path.

### 5. Debugging & Verification
- Used **RenderDoc** frame captures to diagnose Push Constant alignment bugs (`alignas(16)`), inspect SSBO/BDA memory, and verify indirect draw command buffers.
- Tracked frame-time and FPS changes across iterations using high-resolution C++ `std::chrono` terminal benchmarks.


---

## Engineering Devlog (10-Part Series)

Full implementation details, RenderDoc captures, and troubleshooting notes are documented chronologically on Velog:

(Velog Language: Korean)

1. [Part 1: Marching Cubes Algorithm Implementation](https://velog.io/@lim73011968/Vulkan-Terrain-Engine-Part1-Marching-Cube-algorithm-implementation) — Core iso-surface extraction from scalar density fields.
2. [Part 2: Perlin Noise Implementation](https://velog.io/@lim73011968/Vulkan-Terrain-Engine-Part-2-Perlin-Noise-implementation) — 3D procedural noise for natural voxel terrain.
3. [Part 3: Compute Shader Set Up](https://velog.io/@lim73011968/Vulkan-Terrain-Engine-Part-3-Compute-Shader-Set-Up) — Vulkan 1.3 BDA, Push Constants, `vkCmdPipelineBarrier2`, RenderDoc alignment debugging, and initial Indirect Draw.
4. [Part 4: Compute Shader Chunking](https://velog.io/@lim73011968/Vulkan-Terrain-Engine-Part-4-Compute-Shader-Chunking) — Parallelizing terrain chunk generation across GPU workgroups.
5. [Part 5: Texturing / Vertex Color Interpolation](https://velog.io/@lim73011968/Vulkan-Terrain-Engine-Part-5Texturing) — Height-based shading and surface color blending.
6. [Part 6: Multi-Draw Indirect (MDI)](https://velog.io/@lim73011968/Vulkan-Terrain-Engine-Part-6-Multi-Draw-Indirect) — Stutter elimination via time-sliced batching, front/back buffer swapping, and GPU-side dynamic `firstIndex` allocation.
7. [Part 7: Frustum Culling](https://velog.io/@lim73011968/Vulkan-Terrain-Engine-Part-7-Frustum-and-Occlusion-Culling) — GPU-side frustum culling, `vkCmdDrawIndexedIndirectCount` compaction (1,331 → 256 draw calls), and `std140` alignment.
8. [Part 8: Prefix Sum, Fixed Memory, and Individual Chunk](https://velog.io/@lim73011968/Vulkan-Terrain-Engine-Part-8-Prefix-Sum-and-Individual-Chunk) — Trade-off analysis between GPU Prefix Sum and `mod3D` fixed-slot ring-buffer streaming.
9. [Part 9: Ray Tracing (Part 1)](https://velog.io/@lim73011968/Vulkan-Terrain-Engine-Part-9-Ray-Tracing-Part1) — BLAS/TLAS architecture, Vulkan extension setup, and 256-byte scratch buffer alignment debugging.
10. [Part 10: Ray Tracing (Part 2)](https://velog.io/@lim73011968/Vulkan-Terrain-Engine-Part-10-Ray-Tracing-Part2) — Indirect BLAS updates for dirty chunks, `rayQueryEXT` inline shadows, and performance post-mortem.

---

## Tech Stack & Dependencies

* **Languages:** C++, GLSL
* **Graphics API:** Vulkan 1.3 (Compute Shaders, Synchronization2, Buffer Device Address, Multi-Draw Indirect Count, Ray Query / Acceleration Structures)
* **Libraries:** `vk-bootstrap`, Vulkan Memory Allocator (`VMA`), `SDL`, `GLM`, `fmt`
* **Tools:** RenderDoc, Vulkan Validation Layers, NVIM

---

## Planned Next Steps

* **Lightweight Flight Simulation Mode:** Adding flight controls, real-time AGL (Above Ground Level) terrain height queries, and collision detection to stress-test high-speed chunk streaming.
* **Cross-Platform Verification:** Auditing CMake paths, shader compilation, and Vulkan extension fallbacks for Linux builds.

---

## Author

**Chan Lim** — B.S. Computer Science Student @ Dankook University
* **GitHub:** [@ChanLim2004-PC](https://github.com/ChanLim2004-PC)
* **Devlog:** [Velog (@lim73011968)](https://velog.io/@lim73011968/posts)
