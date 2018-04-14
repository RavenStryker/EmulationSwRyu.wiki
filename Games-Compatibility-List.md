List of games tested with the nearest current build. Just for informations...

| Name | State | Issues | Screen |
|---|---|---|---|
| 1-2-Switch! | CPU Instruction Error | `Opcode 0x6ea1d865 (FRSQRTE V5.4S, V3.4S) is undefined.` | ![](https://i.imgur.com/F2zcSAL.png) |
| ARMS | CPU Instruction Error | `Opcode 0x6ea1d865 (FRSQRTE V5.4S, V3.4S) is undefined.` | ![](https://i.imgur.com/F2zcSAL.png) |
| Cave Story+ | In Game | `SvcResetSignal - Tried to ResetSignal on invalid event handle 0x00000000!` and textures are sometimes Flipped and Upside Down, emulation is slow. | [![](https://i.imgur.com/3zkMbAnm.png)](https://i.imgur.com/3zkMbAn.png) |
| DOOM | Unimplemented Services | `NIFM (Nintendo Network):IStaticService 5 (CreateGeneralService)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Fire Emblem Warriors | Unimplemented Services | `dev/nvhost-as-gpu 4105 (#NVGPU_AS_IOCTL_UNMAP_BUFFER)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Flog | Nothing | Stuck on a `SvcArbitrateLock` loop. | ![](https://i.imgur.com/F2zcSAL.png) |
| Has Been Heroes | Nothing | `ShaderException (error C0000) at OGLShader.CheckCompilation(); EndOfStreamException at NvFlinger.GbpPreallocBuffer() [ReadInt64()]`. | ![](https://i.imgur.com/F2zcSAL.png) |
| The Binding of Isaac : Afterbirth | In Game | `SvcResetSignal - Tried to ResetSignal on invalid event handle 0x00000000!` and textures are sometimes Flipped and Upside Down, emulation is slow. | [![](https://i.imgur.com/5xHfUKXm.png)](https://i.imgur.com/5xHfUKX.png) |
| Mario + Rabbids Kingdom Battle | CPU Instruction Error | `Opcode 0x2ea0c841 (FCMGE V1.2S, V2.2S, #0.0) is undefined.` | ![](https://i.imgur.com/F2zcSAL.png) |
| Mario Kart 8 | CPU Instruction Error | 32bit game not supported, `Tried to access unmapped address 0x00004287f2000006`. | ![](https://i.imgur.com/F2zcSAL.png) |
| Minecraft Story Mode | Shader Compiler Error  | Creates NvMaps 1-9 and thread 1 exits due to a uncorrectable shader error. | ![](https://i.imgur.com/F2zcSAL.png) |
| Pokken Tournament DX | CPU Instruction Error | `Opcode 0x6ea1d802 (FRSQRTE V2.4S, V0.4S) is undefined.` | ![](https://i.imgur.com/F2zcSAL.png) |
| Puyo Puyo Tetris | Intro Screen / Shader Compiler Error | Show intro logos but nothing more after a fade out. / Creates NvMaps 1-19 and the game freezes. | [![](https://i.imgur.com/ds48lrMm.png)](https://i.imgur.com/ds48lrM.png) |
| Rocket League | Unimplemented Services | `time:u, time:a, time:s ITimeZoneService 0 (GetDeviceLocationName)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Soldam : Drop, Connect, Erase | SVC Error | Call `SvcSetThreadPriority 0x32` and `SvcGetThreadContext3 0x33` who are not documented. | ![](https://i.imgur.com/F2zcSAL.png) |
| Splatoon 2 | CPU Instruction Error | `Opcode 0x6ea1d865 (FRSQRTE V5.4S, V3.4S) is undefined.` | ![](https://i.imgur.com/F2zcSAL.png) |
| Super Mario Odyssey | Unimplemented Services | `INfcService 0 (?)` | ![](https://i.imgur.com/F2zcSAL.png) |
| The Count Lucanor | Emulator Error | `Thread 2 Exit` and nothing after that. | ![](https://i.imgur.com/F2zcSAL.png) |
| TLOZ: Breath of the Wild  | Shader Compiler Error  | Creates NvMaps 1-8 and thread 5 exits due to a uncorrectable shader error. | ![](https://i.imgur.com/F2zcSAL.png) |
| Xenoblade Chronicles 2 | Coding Error | `Unhandled Exception: System.InvalidOperationException: Operation is not valid due to the current state of the object. at Ryujinx.Core.OsHle.Process.GetFreeTlsSlot (AThread Thread) in Ryujinx.Core\OsHle\Process.cs:line 285` | ![](https://i.imgur.com/F2zcSAL.png) |

If you have more feedback about games execution state, you feel free to contact us on our Discord Server. Thanks.