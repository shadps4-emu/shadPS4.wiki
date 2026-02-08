(last updated 8/02)

## Core

* Automatically add missing hotkeys to the global input config
* Fixed in Settings:InternalScreenWidth would get internalScreenHeight instead of InternalScreenWidth
* Kernel.Pthreads: Remove unreachable in posix_pthread_mutex_timedlock
* Volume hotkey: show volume value, set game_specific arg correctly, clamp value
* Kernel.Process: Implement sceKernelGetModuleInfo2, sceKernelGetModuleList2
## Libraries

* Improved sceAudioOut and SDL3 backend 
* Implemented npWebApi library
* Added sceAudioOutGetSystemState