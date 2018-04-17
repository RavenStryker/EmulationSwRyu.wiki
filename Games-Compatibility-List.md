List of games tested with the nearest current build. Just for informations...

| Name | State | NvMaps | Issues | Screen |
|---|---|---|---|---|
| 1-2-Switch! | Shaders Error | 36 | `System.DivideByZeroException: Attempted to divide by zero at Ryujinx.Graphics.Gal OpenGL.OGLRasterizer.SetVertexArray (Int32 VbIndex, Int32 Stride, Byte[] Buffer, GalVertexAttrib[] Attribs)` | ![](https://i.imgur.com/F2zcSAL.png) |
| ARMS | Nothing | 171 | Loop of `IAudioRenderer: RequestUpdateAudioRenderer` | ![](https://i.imgur.com/F2zcSAL.png) |
| Cave Story+ | In Game | 15 | `SvcResetSignal - Tried to ResetSignal on invalid event handle 0x00000000!` and background of textboxes have alpha blending issues, goes in game but emulation is slow. | [![](https://i.imgur.com/3zkMbAnm.png)](https://i.imgur.com/3zkMbAn.png) |
| Cartoon Network: Battle Crashers | Unimplemented Services | ? | `vi:m IApplicationDisplayService: 1000 (ListDisplays)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Disgaea 5 | Emulator Error | 0 | `SetTerminateResult > (Userland_Assert)2162-1` | ![](https://i.imgur.com/F2zcSAL.png) |
| DOOM | Unimplemented Services | 0 | `SVC GetInfo:16 (PersonalMmHeapSize)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Fire Emblem Warriors | Unimplemented Services | 18 | `dev/nvhost-as-gpu 4105 (#NVGPU_AS_IOCTL_UNMAP_BUFFER)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Flog | Nothing | 18 | `Thread 4` exits. | ![](https://i.imgur.com/F2zcSAL.png) |
| Has Been Heroes | Nothing | 14 | `Thread 15` exits. | ![](https://i.imgur.com/F2zcSAL.png) |
| Kirby Star Allies | Unimplemented Services | 0 | `SVC GetInfo:16 (PersonalMmHeapSize)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Mario + Rabbids Kingdom Battle | CPU Instruction Error | 14 | `The instruction at 0x00000000095b1128 (opcode 0x4ea1f403) is undefined!` | ![](https://i.imgur.com/F2zcSAL.png) |
| Mario Kart 8 | CPU Instruction Error | 0 | 32bit game not supported, `Tried to access unmapped address 0x00004287f2000006`. | ![](https://i.imgur.com/F2zcSAL.png) |
| Minecraft Story Mode | Nothing | 9 | `Thread 1` exits. | ![](https://i.imgur.com/F2zcSAL.png) |
| Monster Hunter XX | CPU Instruction Error | 0 | 32bit game not supported. | ![](https://i.imgur.com/F2zcSAL.png) |
| Pokken Tournament DX | Unimplemented Services | 11 | `33 at Ryujinx.Graphics Gpu.TextureReader.Read (AMemory Memory, Texture Texture)` is unimplemented! | ![](https://i.imgur.com/F2zcSAL.png) |
| Puyo Puyo Tetris | Intro Screen / Shader Compiler Error | 19 | Show intro logos but nothing more after a fade out. / Creates NvMaps 1-19 and the game freezes. | [![](https://i.imgur.com/ds48lrMm.png)](https://i.imgur.com/ds48lrM.png) |
| Retro City Rampage DX | Emulator Error | ? | `System.OverflowException: Arithmetic operation resulted in an overflow at ChocolArm64.Memory AMemoryHelper.ReadBytes (AMemory Memory, Int64 Position, Int64 Size)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Rocket League | Unimplemented Services | 0 | `SVC GetInfo:16 (PersonalMmHeapSize)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Soldam : Drop, Connect, Erase | SVC Error | ? | Call `SvcSetThreadPriority 0x32` and `SvcGetThreadContext3 0x33` who are not documented. | ![](https://i.imgur.com/F2zcSAL.png) |
| Sonic Forces | Unimplemented Services | 0 | `/dev/nvhost-as-gpu 4105` | ![](https://i.imgur.com/F2zcSAL.png) |
| Splatoon 2 | Unimplemented Services | 41 | `appletOE::IAudioController:1 (GetSelfController)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Super Mario Odyssey | Unimplemented Services | 0 | `SVC GetInfo:16 (PersonalMmHeapSize)` | ![](https://i.imgur.com/F2zcSAL.png) |
| The Binding of Isaac : Afterbirth | In Game | ? | `SvcResetSignal - Tried to ResetSignal on invalid event handle 0x00000000!` and goes in game but emulation is slow. | [![](https://i.imgur.com/5xHfUKXm.png)](https://i.imgur.com/5xHfUKX.png) |
| The Count Lucanor | Emulator Error | ? | `Thread 2 Exit` and nothing after that. | ![](https://i.imgur.com/F2zcSAL.png) |
| The Elder Scrolls: Skyrim  | Unimplemented Services | 0 | `SVC GetInfo:16 (PersonalMmHeapSize)` | ![](https://i.imgur.com/F2zcSAL.png) |
| Tiny Barbarian DX | In Game | ? | goes in game but emulation is slow. | [![](https://i.imgur.com/JZ03INUm.png)](https://i.imgur.com/JZ03INU.png) |
| TLOZ: Breath of the Wild  | Nothing | 8 | `Thread 5` exits. | ![](https://i.imgur.com/F2zcSAL.png) |
| Xenoblade Chronicles 2 | Unimplemented Services | 0 | `SVC GetInfo:16 (PersonalMmHeapSize)` | ![](https://i.imgur.com/F2zcSAL.png) |

If you have more feedback about games execution state, you feel free to contact us on our Discord Server. Thanks.