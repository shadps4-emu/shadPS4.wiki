Last Updated 2026-10-15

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

## Video Core
* Garbage Collector part 2
* vk_runtime: Copy every mip level in CopyImageWithBuffer

## Shader Recompiler 
* Emit undefined 64-bit integers