Last updated 2026-10-04

## Core
* cpu_patches: Apply comprehensive SSE4a CPU patches on macOS 
* Shutdown NpHandler before restarting
* cpu_patches: Enable static patching on Linux

## Libraries
* kernel/time: Implement monotonic real-time network clock
* Camera code cleanup and fixes

## Video Core
* Renderer optimizations pt2 (texture cache edition) 
* Cover presentation waits and fragment texture reads
* texture_cache: scan only the first page in FindImageFromRange
* buffer_cache: allocate sparse backing with device address support
* buffer_cache: Remove duplicate SynchronizeMemoryFromImage

## Shader Recompiler
* shader_recompiler: Improve NaN handling

## UI
* Big picture: recursive folder scanning