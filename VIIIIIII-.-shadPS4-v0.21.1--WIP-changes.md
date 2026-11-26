Up to 2026-11-15

## Core
* file_sys: Invalidate VFS cache and stream getdents
* file_sys: Keep mounts sorted for longest-prefix matching
* Make guest app initialization happen on a separate thread instead of blocking the main one
* file_format: Return false on empty files instead of asserting
* file_sys: Fix path length limits and POSIX errno 
* file_sys: Implement openat, creat, pipe and fpathconf/fstatfs 
* file_sys: Make descriptor replacement in dup2 atomic
* file_sys: let reads continue after EOF once the file grows 
* cpu_patches: Scale guest TSC and patch inline RDTSC
* core: Fix CarvePhysArea assertion on fragmented mappings
## Libraries

* kernel: Fix POSIX access, stat and chmod semantics
* kernel: Atomic rename and inode-based flock tracking
* system: Implement video codec activation state machine and system params
* jpeg: Implement libSceJpegDec
* jpegdec: Correct color space enum and populate image info fields
* user_service: Fix 0-based user color in sceUserServiceGetUserColor
* kernel: return ENOENT, ENOTDIR and EINVAL from rename instead of EIO
* ngs2: Implement system, rack and voice lifecycle foundation
* kernel: Implement fcntl, dup, and dup2 with Core::Net socket integration
* save_data: keep param.sfo of saves left mounted by an unclean exit
* save_data: don't rewrite param.sfo when unmounting a read-only mount
* Stubbed sceVrServiceDialog library
* save_data: Store backups outside mounted save directory
* userservice: Implement register and unregister event callbacks
* pad: Demote Invalid lightbar setting log from INFO to TRACE
* netctl: Implement unregister callbacks and filter redundant state events 
* ajm: Recreate the MP3 parser when resetting a decoder 
* Gamecustomdata dialog lib 
* libc_internal: Implement HLE mspace functions and __cxa_guard_* 
* save_data: Properly handle EVENT_BUSY in sceSaveDataGetEventResult 
* sceScore : ranking not found fix
* kernel: keep the access mode and O_APPEND when opening with O_TRUNC
* kernel: keep flock locks until the last descriptor is closed
* sceMatching : pause callbacks until function returns
* implementation of webapi2 pushevents
* np_web_api2: Fix missing unlock in DeletePushEventHandle
* Fix directory stat dates 
* kernel: Ensure flock cleanup occurs on the last descriptor close 
* np_entitlement: Implement libSceNpEntitlementAccess
* fixed sceNpMatching2GetRoomMemberDataInternal 

## Video Core
* texture_cache: clamp mip levels to the full mip chain
* Clamp blit MSAA sample count to host limits
* Refresh images stored right after a GPU-written image 
* texture_cache: Wait once for all pending image downloads
* vk_rasterizer: Add per-game setting to submit recorded work every N draws
* vk_rasterizer: Reject compute image clears with mismatched component counts
* Skip PopPendingOperations fast path when queue is empty
* shader_hle: remove merging 
* vulkan: Log expected buffer range clamping at debug level

## Shader Recompiler
* Preserve F32x2 values in SSA reconstruction 
* fix m_instruction in GcnDecodeContext to set dst[1] instead of dst[0] as expected by vector_alu.cpp 
* Correct upper-word indices in FindILsb64 
* Implement DS_MIN_F32 and DS_MAX_F32
* Add IR opcodes and deferred lowering for V_MOVREL
* Implement DB_ALPHA_TO_MASK and PA_SC_AA_MASK
* generalize append/mbcnt pattern 
* refactor shared memory into segments
* f32 minmax fallback and refactors
* vop3 format for V_CVT_F32_UBYTE's 
* implement V_LSHR_B64 
* Implement S_BFM_B64 


