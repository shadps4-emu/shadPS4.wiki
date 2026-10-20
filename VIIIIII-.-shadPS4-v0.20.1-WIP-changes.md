Last Updated 2026-10-19

## Core
* Properly check where an input came from for digital->analog input smoothing
* cpu_patches: Work around Rosetta 2 mistranslating negated scalar compares 

## Libraries
* kernel: Implement I/O event queue APIs with Core::Net integration
* kernel: fail rmdir on non-empty directories with ENOTEMPTY
* app_content: Implement sceAppContentTemporaryDataMount
* kernel: Try lock without wait in timed mutex if deadline has passed
* usbd: Implement libSceUsbStorage HLE for virtual USB media access 
* http: allowing headers with surrounding whitespace
* kernel, rtc: Fix timezone and DST calculation
* music: Implement libSceMusicPlayerService HLE 
* videodec2: Drain pending frames and wrap in RAII 
* usbstorage: Correct OrbisUsbStorageDeviceInfo layout and population
* app_content: Implement sceAppContentAddcontUnmount
* app_content: Implement TemporaryData mount and unmount 
* np_auth rewrite 
* Ajm: Auto-detect and safely parse RIFF headers for ATRAC9 
* libSceVoice: stub a disconnected microphone to fix BO2 and BO3 hangs
* net: report recv_queue_length in sceNetGetSockInfo 

## Video Core
* Garbage Collector part 2
* vk_runtime: Copy every mip level in CopyImageWithBuffer
* Support stencil-only depth targets and decouple stencil sizing
* Fix CE/DE counter synchronization in PM4 packets 
* texture_cache: keep subresource data when its parent image is first created

## Shader Recompiler 
* Emit undefined 64-bit integers
* Preserve CFG fallthrough edges 
* Stabilize phi deduplication order 
* Account for singleton dimensions in LDS barrier analysis 
* Exclude GetUserData from Phi folding 