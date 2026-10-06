Last updated 2026-10-04

## Core
* cpu_patches: Apply comprehensive SSE4a CPU patches on macOS 
* Shutdown NpHandler before restarting
* cpu_patches: Enable static patching on Linux

## Libraries
* kernel/time: Implement monotonic real-time network clock
* Camera code cleanup and fixes
* ajm: Fix MP3 parser OOB and support Xing/VBRI headers 
* sysmodule : Fixed incorrect validateModuleId return.

## Video Core
* Renderer optimizations pt2 (texture cache edition) 
* Cover presentation waits and fragment texture reads
* texture_cache: scan only the first page in FindImageFromRange
* buffer_cache: allocate sparse backing with device address support
* buffer_cache: Remove duplicate SynchronizeMemoryFromImage
* vk_runtime: Use buffer copies to copy between D32 and D32S
* vk_rasterizer: Track vertex, index and indirect buffers properly
* vk_rasterizer: Restore image copy fast path
* region_manager: Add lock free bypass check when no state update is required
* liverpool: free the frames of nested indirect buffer tasks
* texture_cache: initialize added depth-overlap subresources
* video_core: Emulate zero/one MIN/MAX blend factors

## Shader Recompiler
* shader_recompiler: Improve NaN handling
* translate: Apply unbiasing to all instance id uses
* Enable early fragment testing when configured
* Allow step rates with base instance

## UI
* Big picture: recursive folder scanning