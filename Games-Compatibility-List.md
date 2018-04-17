List of games tested with the nearest current build. Just for informations...

| Name | State | Issues | Screen |
|---|---|---|---|
| 1-2-Switch! | Shaders Error | `System.DivideByZeroException: Attempted to divide by zero at Ryujinx.Graphics.Gal OpenGL.OGLRasterizer.SetVertexArray (Int32 VbIndex, Int32 Stride, Byte[] Buffer, GalVertexAttrib[] Attribs)` | ![](https://i.imgur.com/F2zcSAL.png) |
| ARMS | Nothing | Loop of `IAudioRenderer: RequestUpdateAudioRenderer` | ![](https://i.imgur.com/F2zcSAL.png) |
| Cave Story+ | In Game | `SvcResetSignal - Tried to ResetSignal on invalid event handle 0x00000000!` and background of textboxes have alpha blending issues, goes in game but emulation is slow. | [![](https://i.imgur.com/3zkMbAnm.png)](https://i.imgur.com/3zkMbAn.png) |
| Cartoon Network: Battle Crashers | Unimplemented Services | `vi:m IApplicationDisplayService: 1000 (ListDisplays)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Disgaea 5 | Emulator Error | `SetTerminateResult > (Userland_Assert)2162-1` | ![](https://i.imgur.com/F2zcSAL.png) |
| DOOM | Unimplemented Services | `SVC GetInfo:16 (PersonalMmHeapSize)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Fire Emblem Warriors | Unimplemented Services | `dev/nvhost-as-gpu 4105 (#NVGPU_AS_IOCTL_UNMAP_BUFFER)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Flog | Nothing | `Thread 4` exit and ??. | ![](https://i.imgur.com/F2zcSAL.png) |
| Has Been Heroes | Nothing | `Thread 15` exits and ??. | ![](https://i.imgur.com/F2zcSAL.png) |
| Kirby Star Allies | Unimplemented Services | `SVC GetInfo:16 (PersonalMmHeapSize)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Mario + Rabbids Kingdom Battle | CPU Instruction Error | `The instruction at 0x00000000095b1128 (opcode 0x4ea1f403) is undefined!` | ![](https://i.imgur.com/F2zcSAL.png) |
| Mario Kart 8 | CPU Instruction Error | 32bit game not supported, `Tried to access unmapped address 0x00004287f2000006`. | ![](https://i.imgur.com/F2zcSAL.png) |
| Minecraft Story Mode | Nothing | `Thread 1` exit and ??. | ![](https://i.imgur.com/F2zcSAL.png) |
| Monster Hunter XX | CPU Instruction Error | 32bit game not supported. | ![](https://i.imgur.com/F2zcSAL.png) |
| Pokken Tournament DX | Unimplemented Services | `33 at Ryujinx.Graphics Gpu.TextureReader.Read (AMemory Memory, Texture Texture)` is unimplemented! | ![](https://i.imgur.com/F2zcSAL.png) |
| Puyo Puyo Tetris | Intro Screen / Shader Compiler Error | 19 | Show intro logos but nothing more after a fade out. / Creates NvMaps 1-19 and the game freezes. | [![](https://i.imgur.com/ds48lrMm.png)](https://i.imgur.com/ds48lrM.png) |
| Retro City Rampage DX | Emulator Error | `System.OverflowException: Arithmetic operation resulted in an overflow at ChocolArm64.Memory AMemoryHelper.ReadBytes (AMemory Memory, Int64 Position, Int64 Size)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Rocket League | Unimplemented Services | `SVC GetInfo:16 (PersonalMmHeapSize)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Soldam : Drop, Connect, Erase | SVC Error | Call `SvcSetThreadPriority 0x32` and `SvcGetThreadContext3 0x33` who are not documented. | ![](https://i.imgur.com/F2zcSAL.png) |
| Sonic Forces | Unimplemented Services | `/dev/nvhost-as-gpu 4105` | ![](https://i.imgur.com/F2zcSAL.png) |
| Splatoon 2 | Unimplemented Services | `appletOE::IAudioController:1 (GetSelfController)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Super Mario Odyssey | Unimplemented Services | `SVC GetInfo:16 (PersonalMmHeapSize)` | ![](https://i.imgur.com/F2zcSAL.png) |
| The Binding of Isaac : Afterbirth | In Game | `SvcResetSignal - Tried to ResetSignal on invalid event handle 0x00000000!` and goes in game but emulation is slow. | [![](https://i.imgur.com/5xHfUKXm.png)](https://i.imgur.com/5xHfUKX.png) |
| The Count Lucanor | Emulator Error | `Thread 2 Exit` and nothing after that. | ![](https://i.imgur.com/F2zcSAL.png) |
| The Elder Scrolls: Skyrim  | Unimplemented Services | `SVC GetInfo:16 (PersonalMmHeapSize)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Tiny Barbarian DX | In Game | goes in game but emulation is slow. | [![](https://i.imgur.com/JZ03INUm.png)](https://i.imgur.com/JZ03INU.png) |
| TLOZ: Breath of the Wild  | Nothing | `Thread 5` exit and ??. | ![](https://i.imgur.com/F2zcSAL.png) |
| Xenoblade Chronicles 2 | Unimplemented Services | `SVC GetInfo:16 (PersonalMmHeapSize)` | ![](https://i.imgur.com/F2zcSAL.png) |

If you have more feedback about games execution state, you feel free to contact us on our Discord Server. Thanks.