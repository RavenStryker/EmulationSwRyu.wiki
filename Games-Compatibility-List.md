List of games tested with the nearest current build. Just for informations...

| Name | State | Issues | Screen |
|---|---|---|---|
| ARMS | SvcBreak | Throw a `(Pcie)2120-4094` error. | ![](https://i.imgur.com/F2zcSAL.png) |
| Cave Story+ | Menu Screen | Show intro animations, after you cannot enter in the menu because HID has issues with official games. | [![](https://i.imgur.com/3zkMbAnm.png)](https://i.imgur.com/3zkMbAn.png) |
| Flog | Nothing | Stuck on a `SvcArbitrateLock` loop. | ![](https://i.imgur.com/F2zcSAL.png) |
| Has Been Heroes | Nothing | `frsqrte v2.4s, v0.4s (opcode 0x6ea1d802)` need to be implemented, `NVGPU_GPU_IOCTL_ZBC_SET_TABLE` in NV Service too. | ![](https://i.imgur.com/F2zcSAL.png) |
| Mario + Rabbids Kingdom Battle | Nothing | Stuck on a `SvcArbitrateLock` loop. | ![](https://i.imgur.com/F2zcSAL.png) |
| Mario Kart 8 | Nothing | 32bit game not supported, `Tried to access unmapped address 0x00004287f2000006`. | ![](https://i.imgur.com/F2zcSAL.png) |
| Pokken Tournament DX | Nothing | `NVGPU_GPU_IOCTL_ZBC_SET_TABLE` in NV Service need to be implemented, and `Ryujinx.Graphics.Gal.ShaderException` is called in `CheckCompilation@OGLShader.cs` | ![](https://i.imgur.com/F2zcSAL.png) |
| Puyo Puyo Tetris | Intro Screen | Show intro logos but nothing more after a fade out. | [![](https://i.imgur.com/ds48lrMm.png)](https://i.imgur.com/ds48lrM.png) |
| Splatoon 2 | SvcBreak | Throw a `(216)2216-4094` error. | ![](https://i.imgur.com/F2zcSAL.png) |

If you have more feedback about games execution state, you feel free to contact us on our Discord Server. Thanks.
