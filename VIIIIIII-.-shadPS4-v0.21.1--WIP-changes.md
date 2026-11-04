Up to 2026-11-03

## Core
* file_sys: Invalidate VFS cache and stream getdents
* file_sys: Keep mounts sorted for longest-prefix matching

## Libraries

* kernel: Fix POSIX access, stat and chmod semantics
* kernel: Atomic rename and inode-based flock tracking
* system: Implement video codec activation state machine and system params
* jpeg: Implement libSceJpegDec
* jpegdec: Correct color space enum and populate image info fields
* user_service: Fix 0-based user color in sceUserServiceGetUserColor
* kernel: return ENOENT, ENOTDIR and EINVAL from rename instead of EIO
* ngs2: Implement system, rack and voice lifecycle foundation

## Video Core
* texture_cache: clamp mip levels to the full mip chain
* Clamp blit MSAA sample count to host limits
* Refresh images stored right after a GPU-written image 
* texture_cache: Wait once for all pending image downloads
* vk_rasterizer: Add per-game setting to submit recorded work every N draws
* vk_rasterizer: Reject compute image clears with mismatched component counts
* Skip PopPendingOperations fast path when queue is empty
