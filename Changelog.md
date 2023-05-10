# Ryujinx Changelog
All updates to the Ryujinx official master build will be documented in this file.

## 1.1.775 - 2023-05-09
### Fixed:
- fix(mvk): resumeLostDevice.
  - Fixes MoltenVK crashes in Hyrule Warriors: Age of Calamity, Mario Strikers: Battle League and possibly other games.

<details hidden>
<summary>Older releases</summary>
<br>

## 1.1.774 - 2023-05-09
### Fixed:
- IPC - Refactor Bcat service to use new ipc - Revisit.
  - Redo of 1.1.749, with fixes for the affected titles. No known changes in games. 

## 1.1.773 - 2023-05-09
### Fixed:
- Replace DelegateHelper with pre-generated delegates.
  - Should allow this to be compiled with NativeAOT in the future. No expected changes in games.

## 1.1.772 - 2023-05-08
### Fixed:
- Vulkan: Pass Vk instance to VulkanRenderer
  - Allows future flexibility in driver selection where multiple could be installed.
  - No expected changes in games.

## 1.1.771 - 2023-05-08
### Fixed:
- Vulkan: Avoid hardcoding features in CreateDevice.
  - No expected changes in games.

## 1.1.770 - 2023-05-08
### Fixed:
- Vulkan: Simplify MultiFenceHolder and managing them.
  - Slightly improves performance in Vulkan backend-bottlenecked games such as The Legend of Zelda: Breath of the Wild.

## 1.1.769 - 2023-05-08
### Fixed:
- Vulkan: Batch vertex buffer updates.
  - Batches vertex buffer updates to reduce individual update calls and avoid rebinding those which have not changed.
  - Slightly improves performance in The Legend of Zelda: Breath of the Wild.

## 1.1.768 - 2023-05-07
### Fixed:
- misc: Avoid copy of ApplicationControlProperty.
  - Follow-up of 1.1.765, avoids more large copies. No expected changes in games.

## 1.1.767 - 2023-05-07
### Fixed:
- Ava: Fix SystemTimeOffset calculation.
  - Fixes a bug in the Avalonia UI where the system time offset was being incorrectly calculated.
  - Formats system settings AXAML. No expected changes in-games.

## 1.1.766 - 2023-05-07
### Fixed:
- time: Update for 15.0.0 changes and fixes long standing issues.
  - Updates the time service HLE code to match RE of firmware 15.0.0.
  - Fixes many time-related gameplay elements such as daily events and PokéJobs in Pokémon Sword/Shield.

## 1.1.765 - 2023-05-07
### Changed:
- Switch ProcessResult to a class.
  - Avoids large copies when passing or returning the ProcessResult.
  - No expected changes in games.

## 1.1.764 - 2023-05-07
### Fixed:
- UI: Expose games build ID for cheat management.
  - Shows the BID for any given game on the cheat manager so users can copy it without needing to look for it in log files or the internet.

## 1.1.763 - 2023-05-06
### Added:
- Add progress bar for re-packaging shaders.
  - After rebuilding shaders on game boot, the emulator then proceeds to recompress the shader cache files; this change adds an extra loading bar for that process. Before, it would seem as if the emulator had hanged, though this was not the case.

## 1.1.762 - 2023-05-05
### Fixed:
- AM: Stub some service calls.
  - No known changes in games.

## 1.1.761 - 2023-05-05
### Fixed:
- Shader: Use correct offset for storage constant buffer elimination.
  - Fixes a regression from 1.1.755 which increased GPU usage in some games and caused performance drops when upscaling.

## 1.1.760 - 2023-05-05
### Changed:
- Remove CPU region handle containers.
  - Memory region handles are now accessed directly instead of through the CpuRegionHandle class.
  - Improves performance in Super Mario Odyssey and other titles by up to 5%.

## 1.1.759 - 2023-05-05
### Fixed:
- Fix sections extraction.
  - Fixes a crash when attempting to use the logo extraction feature.

## 1.1.758 - 2023-05-05
### Fixed:
- Correct tooltips for add,remove,removeall buttons.
  - DLC Manager tooltips wrongly referred to updates instead of DLC.

## 1.1.757 - 2023-05-05
### Fixed:
- Fix typo in TextureBindingsManager.cs.
  - "accomodate" -> "accommodate".

## 1.1.756 - 2023-05-05
### Fixed:
- Use ToLowerInvariant when detecting GPU vendor.
  - Fixes GPU vendor detection on Turkish systems where "NVIDIA Corporation" for example would become "nvıdıa corporation" and fail the check.

## 1.1.755 - 2023-05-05
### Added:
- Allow any shader SSBO constant buffer slot and offset.
  - May help homebrew that use APIs other than NVN, such as vita2hos or emulated Mario Kart DS.

## 1.1.754 - 2023-05-05
### Fixed:
- GPU: Allow granular buffer updates from the constant buffer updater.
  - Improves performance in NieR Automata: The End of YoRHa Edition, Splatoon 2 and The Legend of Zelda: Breath of the Wild.

## 1.1.753 - 2023-05-05
### Fixed:
- ModLoader: Fix case sensitivy issues.
  - Fixes the previous issue where cheat support broke by creating new instruction lists for every new cheat instead of clearing and share the same list.

## 1.1.752 - 2023-05-05
### Fixed:
- Fix unescaped string in the Linux launch script which fails when there are spaces in directory path.

## 1.1.751 - 2023-05-04
### Fixed:
- Revert "IPC - Refactor Bcat service to use new ipc".
  - Reverts the change in 1.1.749 as it broke several games.

## 1.1.750 - 2023-05-04
### Fixed:
- UI: Move ApplicationContextMenu in a separated class.
  - Fixes an issue where shader cache would be purged regardless of your answer to the "Are you sure?" prompt.

## 1.1.749 - 2023-05-04
### Fixed:
- IPC - Refactor Bcat service to use new ipc.
  - Refactors Bcat service code. No known changes in games.

## 1.1.748 - 2023-05-03
### Fixed:
- Fix some invalid blits involving depth textures.
  - Fixes a crash on MoltenVK in AI: The Somnium Files.

## 1.1.747 - 2023-05-03
### Fixed:
- Update SettingsWindow.cs.
  - Fixes saving settings if directory path is directly pasted into the text field instead of using the file chooser.

## 1.1.746 - 2023-05-03
### Fixed:
- Revert "ModLoader: Fix case sensitivy issues".
  - Reverts the change in 1.1.744 as it broke cheat support on Windows.

## 1.1.745 - 2023-05-03
### Fixed:
- Vulkan: Record modifications for barriers after changing the framebuffer.
  - Fixes visual glitches at lower resolutions in Xenoblade Chronicles 2 on Nvidia RTX 3000 and 4000 series GPUs.
  - Fixes godrays covering the screen on AMD and Nvidia GPUs in Bayonetta 3.

## 1.1.744 - 2023-05-02
### Fixed:
- ModLoader: Fix case sensitivy issues.
  - Fixes an issue where the mod subdirectories (exefs, romfs) had to be lowercase to be recognized by Ryujinx.

## 1.1.743 - 2023-05-01
### Added:
- Add hide-cursor command line argument & always hide cursor option.
  - Adds "--hide-cursor" as a new command line argument which overrides the current settings. Possible values are: "Always", "OnIdle", "Never". The default value for the hide-cursor option will still be "Never".

## 1.1.742 - 2023-04-29
### Added:
- Keep rendered textures without any pool references alive.
  - Slightly improves performance in The Legend of Zelda: Breath of the Wild.

## 1.1.741 - 2023-04-29
### Added:
- Pre-emptively flush textures that are flushed often (to imported memory when available).
  - Improves performance in The Legend of Zelda: Breath of the Wild, The Legend of Zelda: Skyward Sword HD, Xenoblade Chronicles: Definitive Edition, Xenoblade Chronicles 2 and possibly other titles.

## 1.1.740 - 2023-04-29
### Fixed:
- Fix errors handling texture remapping.
- Fixes the following regressions from 1.1.664:
  - Bomb texture corruption while encountering Master Stalfos in The Legend of Zelda: Link's Awakening.
  - UI textures in WVSC eBASEBALL: POWER PROS.
  - White screen in Xenoblade Chronicles 3 and possibly the rainbow screen in Future Redeemed DLC.

## 1.1.739 - 2023-04-29
### Fixed:
- Signal interrupt event to improve back-end frame presentation.
  - Improves frame-time consistency and presentation in all titles.

## 1.1.738 - 2023-04-28
### Added:
- Allow window to remember its size, position and state.
  - Main window will start-up at its last opened position and state.

## 1.1.737 - 2023-04-28
### Changed:
- nuget: bump System.IdentityModel.Tokens.Jwt from 6.29.0 to 6.30.0.
  - Dependency update. No functionality changes.

## 1.1.736 - 2023-04-28
### Fixed:
- Fix paths and typos for macOS scripts.
  - Resolves a bug in the macOS build script preventing compile.

## 1.1.735 - 2023-04-27
### Changed:
- Move Ryujinx projects to a new src directory.
  - Restructures the directory layout of the source code. No program changes.

## 1.1.734 - 2023-04-27
### Fixed:
- Fix geometry shader layer passthrough regression.
  - Fixes a regression from 1.1.733 which caused Pokémon Scarlet/Violet to render as if it had a green filter over the screen. This only affected older GPUs that don't support writing gl_Layer on the vertex shader (1st gen Maxwell and older for Nvidia).

## 1.1.733 - 2023-04-25
### Fixed:
- Refactor attribute handling on the shader generator.
  - Refactors shader translator code to better handle "attributes".
  - Fixes compilation failures for tessellation shaders on MoltenVK, which would cause some games to render nothing except the UI on macOS.
  - Fixes an issue on older GPUs that don't support setting gl_Layer on the vertex shader should be fixed. This allows Dragon Quest 3 and possibly other games to render on older GPUs.

## 1.1.732 - 2023-04-25
### Fixed:
- Add missing check for thread termination on ArbitrateLock.
  - Fixes one instance of the emulator freezing when you stop emulation or close it (doesn't fix the issue entirely).

## 1.1.731 - 2023-04-24
### Fixed:
- Implement DMA texture copy component shuffle.
  - Fixes inverted red and blue in 20XX and Dragon Quest Builders, possibly other games that use OpenGL on the Switch.

## 1.1.730 - 2023-04-24
### Fixed:
- Use vector transform feedback outputs with fragment shaders.
  - Works around an AMD driver regression in Pokémon Legends Arceus causing invisible characters in Vulkan and distorted models in OpenGL.

## 1.1.729 - 2023-04-24
### Fixed:
- Set the console title for GTK.
  - Fixes a regression that removed the program title from the GTK console.

## 1.1.728 - 2023-04-23
### Fixed:
- UI: Fix Amiibo issues & log errors and exceptions.
  - Fixes an issue where scanning an Amiibo would be impossible if the user's internet connection was too slow to load the API before timing out. 

## 1.1.727 - 2023-04-23
### Added:
- Reducing Memory Allocations 202303.
  - Optimizes memory allocations on various emulator tasks. No known changes in games.

## 1.1.726 - 2023-04-22
### Fixed:
- Shader: Bias textureGather instructions on AMD/Intel.
  - Apply small positive bias to textureGather to return correct texels.
  - Fixes broken shadows on grass and character models in The Legend of Zelda: Breath of the Wild on AMD/Intel GPUs.

## 1.1.725 - 2023-04-22
### Fixed:
- Removed MotionInput Calibration.
  - Fixes an issue where motion controls would re-center themselves every few seconds.

## 1.1.724 - 2023-04-20
### Fixed:
- Avoid LM service crashes by not reading more than the buffer size.
  - Fixes a crash in Rune Factory 4 Special on newlywed mode when talking with your spouse.

## 1.1.723 - 2023-04-17
### Fixed:
- nuget: bump System.IdentityModel.Tokens.Jwt from 6.28.1 to 6.29.0.
  - Updates the System.IdentityModel.Tokens.Jwt dependency. No changes in games.

## 1.1.722 - 2023-04-17
### Fixed:
- nuget: bump System.Management from 7.0.0 to 7.0.1.
  - Updates the System.Management dependency. No changes in games.

## 1.1.721 - 2023-04-17
### Fixed:
- Support copy between multisample and non-multisample depth textures.
  - Fixes some missing graphics in Fate/EXTELLA: The Umbral Star.

## 1.1.720 - 2023-04-16
### Changed:
- Revert "chore: Update Silk.NET to 2.17.1".
  - Reverts the change in 1.1.715 as it caused issues on self-built macOS builds.

## 1.1.719 - 2023-04-16
### Fixed:
- Vulkan: HashTableSlim lookup optimization.
  - Small Vulkan optimization. No known changes in games.

## 1.1.718 - 2023-04-16
### Fixed:
- Change SMAA filter texture clear method.
  - Fixes a crash on Intel GPUs and macOS when using SMAA.

## 1.1.717 - 2023-04-16
### Added:
- [GUI] Add network interface dropdown.
  - Adds a setting to allow choosing the network interface used for LAN games (and LDN in the future). This feature is already present on LDN builds.

## 1.1.716 - 2023-04-16
### Fixed:
- Headless: Fix a crash in Ryujinx.Headless.SDL2 when loading an app.
  - Fixes a crash caused by the recent application loader changes, should also log the PTC progress now.

## 1.1.715 - 2023-04-16
### Fixed:
- chore: Update Silk.NET to 2.17.1.
  - Updates the Silk.NET dependency. No changes in games.

## 1.1.714 - 2023-04-16
### Fixed:
- Ensure the updater doesn't delete hidden or system files.
  - Prevents the autoupdater from deleting system files in the Ryujinx folder, such as desktop.ini.

## 1.1.713 - 2023-04-16
### Fixed:
- nuget: bump DynamicData from 7.13.1 to 7.13.5.
  - Updates the DynamicData dependency. No changes in games.

## 1.1.712 - 2023-04-16
### Fixed:
- Ava: Fix nca extraction window never closing & minor cleanup.
  - Fixes an issue on Avalonia where the nca extraction window would not close after finishing.

## 1.1.711 - 2023-04-15
### Added:
- Ability to hide file types in Game List.
  - You can now choose which file types will appear on the games list under Options > Show File Types.

## 1.1.710 - 2023-04-15
### Fixed:
- Added check for eventual symlink when displaying game files.
  - Fixes an issue where Ryujinx wouldn't follow file size on symbolic links.

## 1.1.709 - 2023-04-14
### Changed:
- Rename Hipc to Cmif where appropriate.

## 1.1.708 - 2023-04-12
### Fixed:
- Avalonia - Move swkbd message null check into constructor.
  - Fixes an issue where the software keyboard in Avalonia did not populate any example text the game provides, such as default character names.

## 1.1.707 - 2023-04-11
### Fixed:
- HLE: Deal with empty title names properly.
  - Fixes a regression from 1.1.689 that caused title names to not appear under certain system languages.

## 1.1.706 - 2023-04-11
### Fixed:
- Vulkan: add situational "Fast Flush" mode.
  - Improves Vulkan performance in Bayonetta 3, Pokémon Scarlet/Violet (both only when using resolution scaling) and The Legend of Zelda: Breath of the Wild (in general).

## 1.1.705 - 2023-04-11
### Fixed:
- ARMeilleure: Move TPIDR_EL0 and TPIDRRO_EL0 to NativeContext.
  - Improves performance slightly in Pokémon Scarlet/Violet and The Legend of Zelda: Breath of the Wild.

## 1.1.704 - 2023-04-11
### Fixed:
- OpenGL: Fix OBS/Overlays again by binding FB before present.
  - Fixes a regression that caused OBS and other software to record inverted video on OpenGL.

## 1.1.703 - 2023-04-10
### Fixed:
- Avalonia - Force activate parent window before dialog is shown.
  - Fixes an issue on the Avalonia UI where content dialogs (such as the controller applet) would not spawn if the Ryujinx window happened to be minimized or out of focus.

## 1.1.702 - 2023-04-10
### Fixed:
- [GUI] Fix a NRE in GTK when disposing GLRenderer.
  - Fixes an issue where the emulator would sometimes crash if the Switch instance wasn't set up yet or an invalid file was loaded which didn't initialize it at all.

## 1.1.701 - 2023-04-10
### Fixed:
- ARMeilleure: Respect FZ/RM flags for all floating point operations.
  - Fixes random crashes when Lynels are in the vicinity and inside the Yah Rin shrine when using the scales in The Legend of Zelda: Breath of the Wild.

## 1.1.700 - 2023-04-09
### Fixed:
- Implement remaining Arm64 HINT instructions as NOP.
  - Fixes a crash on homebrew applications that use the borealis UI library.

## 1.1.699 - 2023-04-05
### Fixed:
- Eliminate boxing allocations caused by ISampledData structs.
  - Code cleanup. No changes in games.

## 1.1.698 - 2023-04-05
### Fixed:
- Vulkan: Cleanup PhysicalDevice and Instance querying.
  - Code cleanup. No changes in games.

## 1.1.697 - 2023-04-05
### Fixed:
- nuget: bump System.IdentityModel.Tokens.Jwt from 6.27.0 to 6.28.1
  - Updates .NET System.IdentityModel.Tokens.Jwt dependency. No changes in games.

## 1.1.696 - 2023-04-04
### Fixed:
- Use index fragment shader output when dual source blend is enabled.
  - Fixes a MoltenVK crash in Metroid Prime Remastered and possibly other games.
  - Contributes towards upstreaming the currently closed-source macOS build.

## 1.1.695 - 2023-04-04
### Fixed:
- HLE: Set ProcessResult name from NACP.
  - Fixes a regression from 1.1.689 that caused application names to not display properly on Discord statuses, Avalonia loading screens and logs.

## 1.1.694 - 2023-04-03
### Fixed:
- Fix missing string enum converters for the config.
  - Fixes issues caused by the previous change, including configurations resetting and hotkey settings not updating on Avalonia.

## 1.1.693 - 2023-04-03
### Fixed:
- Source generated json serializers.
  - Fixes some trimming warnings and condenses configuration code.
*Note: this change may reset your configuration file.

## 1.1.692 - 2023-04-01
### Fixed:
- nuget: bump DynamicData from 7.12.11 to 7.13.1.
  - Updates the DynamicData dependency. No changes in games.

## 1.1.691 - 2023-04-01
### Fixed:
- Vulkan: Separate debug utils logic from VulkanInitialization.
  - Cleans up Vulkan debug code. No changes in games.

## 1.1.690 - 2023-04-01
### Fixed:
- nuget: bump Avalonia dependencies from 0.10.18 to 0.10.19.
  - Updates the Avalonia dependencies. No changes in games.

## 1.1.689 - 2023-03-31
### Fixed:
- Refactoring of ApplicationLoader.
  - Cleans up ApplicationLoader code and contributes towards multi-process support in the future (for example, EdiZon running alongside a game).

## 1.1.688 - 2023-03-30
### Fixed:
- Fix Linux hang on shutdown.
  - Fixes an issue on Linux where the Ryujinx process would not disappear after closing it.

## 1.1.687 - 2023-03-28
### Fixed:
- Slight code refactoring.

## 1.1.686 - 2023-03-27
### Fixed:
- audout: Fix a possible crash with SDL2 when the SDL2 audio backend is dummy.
  - Fixes a crash when launching Ryujinx with SDL_AUDIODRIVER=dummy.

## 1.1.685 - 2023-03-27
### Fixed:
- Vulkan: Fix access level of extension fields and make them read-only.
  - Code cleanup. No changes to emulator functionality.

## 1.1.684 - 2023-03-26
### Fixed:
- Vulkan: Remove CreateCommandBufferPool from Vulkan Initialization.
  - Code cleanup. No changes to emulator functionality.

## 1.1.683 - 2023-03-26
### Fixed:
- Vulkan: fix broken "VK_EXT_subgroup_size_control" support check.
  - Fixes flickering graphics on AMD GPUs in Crisis Core -Final Fantasy VII- Reunion, Shin Megami Tensei V and possibly other games.

## 1.1.682 - 2023-03-26
### Fixed:
- Vulkan: Insert barriers before clears.
  - Fixes black square artifacts ("puzzle pieces") on Vulkan, on Nvidia RTX 3000-4000 GPUs running driver version 522.25 or newer, in Mario Kart 8 Deluxe, Xenoblade Chronicles: Definitive Edition, Xenoblade 2 and Xenoblade 3.

## 1.1.681 - 2023-03-24
### Fixed:
- sdl2: Update to Ryujinx.SDL2-CS 2.26.3.
  - Fixes infinite loop shutting down WGI controllers.
  - Fixes centering the D-pad on some Xbox controllers.
  - Allows some copycat DualShock 4 controllers and possibly other gamepads to work natively on Ryujinx.

## 1.1.680 - 2023-03-24
### Fixed:
- Batch inline index buffer update.
  - Fixes low Nvidia Vulkan performance in Genkai Tokki Moero Crystal H, La-Mulana and possibly other games that use the OpenGL API on the Switch.
  - Improves OpenGL performance in the same games for other GPU vendors.

## 1.1.679 - 2023-03-24
### Fixed:
- Update short cache textures if modified.
  - Fixes a regression from 1.1.566 that broke rendering in Sonic Colors: Ultimate.

## 1.1.678 - 2023-03-24
### Fixed:
- Fix handle leak on IShopServiceAccessServerInterface.CreateServerInterface.
  - Fixes a crash in SD Shin Kamen Rider Rumble.

## 1.1.677 - 2023-03-22
### Fixed:
- ARMeilleure: Check for XSAVE cpuid flag for AVX{2,512}.
  - Fixes an issue introduced in 1.1.673 where the emulator would crash if running on an extremely old CPU.

## 1.1.676 - 2023-03-22
### Added:
- CI: add a version tag to correlate release versions with commits.
  - Main releases on GitHub will now have tags that link to their respective commits.

## 1.1.675 - 2023-03-21
### Fixed:
- Revert "Use source generated json serializers in order to improve code trimming" #4576.
  - Reverts the previous change. Fixes issues it caused such as configuration files not being parsed properly and games not booting.

## 1.1.674 - 2023-03-21
⚠️ This version does not work properly, do not update to it. ⚠️ 
### Changed:
- Use source generated json serializers in order to improve code trimming.

## 1.1.673 - 2023-03-20
### Fixed:
- ARMeilleure: Add initial support for AVX512 (EVEX encoding) (cont).
  - Redo of 1.1.478 with added fixes for the black screen issues it caused.

## 1.1.672 - 2023-03-19
### Fixed:
- Vulkan: Migrate buffers between memory types to improve GPU performance.
  - Greatly improves Nvidia Vulkan performance in Bayonetta 3, Blue Reflection: Second Light, Catherine Full Body, Ghost 'n Goblins Resurrection, Hyrule Warriors: Age of Calamity, Monster Hunter Rise, NieR Automata: The End of YoRHa Edition, Persona 5 Royal, Shin Megami Tensei V, Sonic Frontiers, Subnautica, Xenoblade Chronicles: Definitive Edition, Xenoblade 2, Xenoblade 3 and possibly other games.

## 1.1.671 - 2023-03-19
### Fixed:
- Remove MultiRange Min/MaxAddress and rename GetSlice to Slice.
  - Code cleanup. No changes in games.

## 1.1.670 - 2023-03-19
### Fixed:
- Avoid copying more handles than we have space for.
  - Fixes a regression from 1.1.668 that caused crashes in Fire Emblem Engage.

## 1.1.669 - 2023-03-18
### Fixed:
- OpenGL: Fix inverted conditional for counter flush from #4471.
  - Fixes a regression from 1.1.662 that caused OpenGL to time out and softlock in Mario Kart 8 Deluxe and other games.

## 1.1.668 - 2023-03-17
### Fixed:
- Reducing memory allocations.
  - Speeds up boot times by a few seconds on Metroid Prime Remastered and likely other games.

## 1.1.667 - 2023-03-17
### Fixed:
- Update syscall capabilites to include SVCs from FW 15.0.0.
  - Allows the homebrew menu (using hbl.nsp) to boot again.

## 1.1.666 - 2023-03-17
### Fixed:
- nuget: bump UnicornEngine.Unicorn from 2.0.2-rc1-f7c841d to 2.0.2-rc1-fb78016.
  - Updates the UnicornEngine.Unicorn dependency. No changes in games.

## 1.1.665 - 2023-03-14
### Fixed:
- GPU: Fast path for adding one texture view to a group.
  - Greatly improves loading screens and fixes open zone getting stuck at ~3fps in Sonic Frontiers.
  - May improve loading times in other games.

## 1.1.664 - 2023-03-14
### Fixed:
- Update range for remapped sparse textures instead of recreating them.
  - Significantly reduces stuttering when going through doors in Metroid Prime Remastered.
  - Greatly reduces FIFO% in NieR Automata: The End of YoRHa Edition when travelling between areas.
  - May improve texture streaming stutters in other games.

## 1.1.663 - 2023-03-14
### Fixed:
- Ava UI: DownloadableContentManager Refactor.
  - Refactors the Avalonia DLC manager and makes it consistent with the title update manager.

## 1.1.662 - 2023-03-12
### Fixed:
- GPU: Scale counter results before addition.
  - Fixes resolution scaling in WarioWare: Get It Together and Wreckfest.

## 1.1.661 - 2023-03-12
### Fixed:
- Increase access permissions for AvaloniaList<Timezone>.
  - Fixes a regression from 1.1.513 that caused the timezone list to not show.

## 1.1.660 - 2023-03-12
### Fixed:
- Misc: Support space in path on macOS distribution.
  - Fixes build errors on macOS when spaces are present in the file path.

## 1.1.659 - 2023-03-12
### Fixed:
- [Flatpak] Beautify multiline strings again & Add full git commit hash.
  - Code cleanup. No changes to emulator functionality.

## 1.1.658 - 2023-03-11
### Fixed:
- misc: Some dependencies cleanup.
  - Removes unused dependencies.

## 1.1.657 - 2023-03-11
### Fixed:
- Misc performance tweaks.
  - Minor code optimizations. No noticeable changes.

## 1.1.652-1.1.656 - 2023-03-11
### Fixed:
- [Flatpak] Add release github workflow.
  - Flathub builds will now update again.

## 1.1.651 - 2023-03-08
### Fixed:
- CPU: Avoid argument value copies on the JIT.
  - JIT optimizations and refactoring. May result in a minor performance improvement.

## 1.1.650 - 2023-03-04
### Fixed:
- nuget: bump Microsoft.CodeAnalysis.CSharp from 4.4.0 to 4.5.0.
  - Updates the Microsoft.CodeAnalysis.CSharp dependency. No changes in games.

## 1.1.649 - 2023-03-04
### Fixed:
- Minor code formatting.

## 1.1.648 - 2023-03-04
### Fixed:
- nuget: bump UnicornEngine.Unicorn from 2.0.2-rc1-a913199 to 2.0.2-rc1-f7c841d.
  - Updates the UnicornEngine.Unicorn dependency. No changes in games.

## 1.1.647 - 2023-03-01
### Fixed:
- Update LibHac to 0.18.0.
  - Fixes a regression where the emulator wouldn't create a BCAT save if any other BCAT save already existed, throwing a "ResultFsTargetNotFound (2002-1002)" error when attempting to open the BCAT save directory.
  - Loading personalized ticket title keys is now supported with the right console keys dumped.

## 1.1.646 - 2023-02-27
### Fixed:
- Sockets: Properly convert error codes on MacOS.
  - Changes sockets error codes on macOS accordingly rather than using the same error codes as Windows and Linux.
  - Defaults IsDhcpEnabled to true when interfaceProperties.DhcpServerAddresses is not available.
  - Contributes towards upstreaming the currently closed-source macOS build.

## 1.1.645 - 2023-02-27
### Added:
- Add Support for Post Processing Effects.
  - Adds FXAA and SMAA post processing options in graphics settings.
  - Adds bilinear, nearest and FSR (1.0) upscaling options in graphics settings.

## 1.1.644 - 2023-02-26
### Fixed:
- Vulkan: Support list topology primitive restart.
  - Fixes broken sand in The Legend of Zelda: Skyward Sword HD on Vulkan. (Will not affect MoltenVK as it does not support this extension.) 

## 1.1.643 - 2023-02-25
### Changed:
- Logging: Redirect StdErr into logging system.
  - Allows for easier MoltenVK/Mesa debugging since StdErr will now show up in log files. No changes in games.

## 1.1.642 - 2023-02-25
### Fixed:
- Add missing DefineConstants definition in Ryujinx.Common.
  - Fixes a project file bug that was preventing FlatPak and nixpkgs releases from building.

## 1.1.641 - 2023-02-25
### Added:
- macos: Add updater support.
  - Adds an external updater script into macOS release packages.
  - No changes for current macOS releases. Will become more useful once upstreaming is complete.

## 1.1.640 - 2023-02-25
### Fixed:
- Update OpenTK to 4.7.7
  - Bumps OpenTK dependency to version 4.7.7. No changes expected in games.

## 1.1.639 - 2023-02-25
### Fixed:
- Move gl_Layer to vertex shader if geometry is not supported.
  - Allows certain UE4 games such as Shin Megami Tensei V to render on macOS.
  - Contributes to the upstreaming of the closed-source macOS branch.

## 1.1.638 - 2023-02-25
### Fixed:
- Perform bounds checking before list indexer to avoid frequent exceptions.
  - Reduces ArgumentOutOfRangeExceptions and performance dips in VS console output and debug builds. No changes in games.

## 1.1.637 - 2023-02-23
### Fixed:
- Account for multisample when calculating render target size hint.
  - Fixes a regression from 1.1.605 that caused graphical and/or upscaling issues in Bubble Bobble, Fate/EXTELLA: The Umbral Star, Pokémon Mystery Dungeon: Rescue Team DX and Rune Factory 5.

## 1.1.636 - 2023-02-22
### Fixed:
- Ava: Fix Title Update Manager not selecting the right update.
  - Fixes an issue on Avalonia that would disable game updates after opening the update manager and not re-selecting an update.

## 1.1.635 - 2023-02-22
### Fixed:
- nuget: bump Microsoft.NET.Test.Sdk from 17.4.1 to 17.5.0.
  - Updates the Microsoft.NET.Test.Sdk dependency. No changes in games.

## 1.1.634 - 2023-02-22
### Fixed:
- nuget: bump UnicornEngine.Unicorn from 2.0.2-rc1-9c9356d to 2.0.2-rc1-a913199.
  - Updates the UnicornEngine.Unicorn dependency. No changes in games.

## 1.1.633 - 2023-02-22
### Fixed:
- Ava: Fix Linux updater crashing when tarStream is null.
  - Fixes a regression that caused the Avalonia autoupdater to crash on Linux.

## 1.1.632 - 2023-02-21
### Fixed:
- Add copy dependency for some incompatible texture formats.
  - Fixes vertical stripes in Mario + Rabbids Sparks of Hope.

## 1.1.631 - 2023-02-21
### Fixed:
- misc: changes base application directory behaviour.
  - Allows changing base application directory behaviour at build time via FORCE_EXTERNAL_BASE_DIR. Required by nixpkgs and flathub.
  - Contributes towards upstreaming the currently closed-source macOS build.

## 1.1.630 - 2023-02-21
### Fixed:
- Move Ryujinx Folder from ~/.config to ~/Library/Application Support on macOS.
  - Moves the Ryujinx folder to make it more consistent with other apps on macOS. Data will automatically migrate from the old path to the new one. 

## 1.1.629 - 2023-02-21
### Fixed:
- Use SIMD acceleration for audio upsampler.
  - Doubles audio upsampling speed on x64 hardware.

## 1.1.628 - 2023-02-21
### Fixed:
- Memory: Faster Split for NonOverlappingRangeList.
  - Reduces asset streaming stutters in Xenoblade Chronicles 2.

## 1.1.627 - 2023-02-21
### Fixed:
- Mark texture as modified and sync on I2M fast path.
  - Fixes a regression from 1.1.233 that caused graphical issues in Tanuki Justice.

## 1.1.626 - 2023-02-19
### Added:
- Add support for advanced blend (part 1/2).
  - Fixes transparency issues in Mario Party Superstars and ScreamPark selection screen in Luigi's Mansion 3 on Nvidia GPUs.

## 1.1.625 - 2023-02-17
### Fixed:
- nuget: bump System.IdentityModel.Tokens.Jwt from 6.26.1 to 6.27.0.
  - Updates the System.IdentityModel.Tokens.Jwt dependency. No changes in games.

## 1.1.624 - 2023-02-16
### Fixed:
- Clear CPU side data on GPU buffer clears.
  - Fixes the black screen in Mario + Rabbids Sparks of Hope.

## 1.1.623 - 2023-02-16
### Fixed:
- Validate dimensions before creating texture.
  - Fixes a regression introduced in 1.1.615 that caused Super Smash Bros. Ultimate to crash when using ARCropolis mods.

## 1.1.622 - 2023-02-15
### Fixed:
- GUI: Small Updater refactor & Set correct permissions on Linux when extracting files.
  - Fixes a Linux issue where the Ryujinx executable wouldn't work after using the autoupdater.

## 1.1.621 - 2023-02-15
### Fixed:
- Vulkan: Respect VK_KHR_portability_subset vertex stride alignment.
  - No known changes in games.

## 1.1.620 - 2023-02-15
### Fixed:
- Vulkan: Clean up MemoryAllocator.
  - Avoid querying GPU memory properties at allocation time. No known changes in games. 

## 1.1.619 - 2023-02-13
### Fixed:
- Vulkan: Enforce Vulkan 1.2+ at instance API level and 1.1+ at device level.
  - In some cases, ensures the emulator won't try to initialize Vulkan on an incompatible graphics device. No changes in games.

## 1.1.618 - 2023-02-13
### Fixed:
- Vulkan: Do not call vkCmdSetViewport when viewportCount is 0.
  - Fixes some Vulkan validation errors. No known changes in games.

## 1.1.617 - 2023-02-12
### Fixed:
- Fix partial updates for textures.
  - Fixes random texture corruption in Tony Hawk's Pro Skater 1 + 2 and possibly other games.

## 1.1.616 - 2023-02-10
### Fixed:
- Better filtering of invalid NPadIds when games request unknown supported players.
  - Allows Kingdom Rush to boot.

## 1.1.615 - 2023-02-10
### Fixed:
- Allow partially mapped textures with unmapped start.
  - Fixes broken lighting and fog in Metroid Prime Remastered.

## 1.1.614 - 2023-02-08
### Fixed:
- Fix SPIR-V when all inputs/outputs are indexed.
  - Fixes a crash in Metroid Prime Remastered on Vulkan.

## 1.1.613 - 2023-02-08
### Fixed:
- ObjectiveC Helper Class.
  - Avalonia code cleanup. No changes to the UI functionality itself.

## 1.1.612 - 2023-02-08
### Added:
- Log shader compile errors with Warning level.
  - Shows OpenGL shader compilation errors as Warning log messages in the logging console. No changes in games.

## 1.1.611 - 2023-02-08
### Fixed:
- Replace unicorn bindings with Nuget package.
  - Improves the code for tests. No changes in games.

## 1.1.610 - 2023-02-08
### Fixed:
- Vulkan: Flush command buffers for queries less aggressively.
  - Improves Vulkan performance in Xenoblade Chronicles 2.

## 1.1.609 - 2023-02-08
### Fixed:
- nuget: bump System.IdentityModel.Tokens.Jwt from 6.26.0 to 6.26.1.
  - Updates the System.IdentityModel.Tokens.Jwt dependency. No changes in games.

## 1.1.608 - 2023-02-08
### Fixed:
- Replace BitConverter.ToString(bytes).Replace("-", "") with Convert.ToHexString(bytes).
  - Code cleanup. No changes in games.

## 1.1.607 - 2023-02-08
### Fixed:
- Fix some Vulkan validation errors.
  - Code cleanup. No expected changes in games.

## 1.1.606 - 2023-02-08
### Fixed:
- Limit texture cache based on total texture size.
  - Implements a better solution than 1.1.538 for its problem.
  - Fixes a regression from the aforementioned change that spawned noise graphics on the title menu in River City Girls Zero.

## 1.1.605 - 2023-02-08
### Fixed:
- Handle mismatching texture size with copy dependencies.
  - Fixes rendering in Disgaea 6: Defiance of Destiny, The Longest Five Minutes and void tRrLM().
  - Fixes nuclear rainbow terrain when using extra stamina food or Master Cycle Zero in The Legend of Zelda: Breath of the Wild.
  - Fixes nuclear rainbow tracks on AMD GCN/Polaris graphics cards (such as RX 400/500 series) in Mario Kart 8 Deluxe.
  - Might fix random texture corruption in other games.

## 1.1.604 - 2023-02-07
### Fixed:
- Ava: Add ChangeVSyncMode() call to render loop.
  - Makes render loop behave the same as in GTK.
  - Fixes cases of screen tearing that would occur while running games on the Avalonia builds but wouldn't occur on GTK.
  - Might fix screen tearing on macOS.

## 1.1.603 - 2023-02-07
### Fixed:
- Support safe blit on non-2D textures.
  - Fixes more cases of AMD GPUs crashing on higher resolutions in Fire Emblem Engage.

## 1.1.602 - 2023-02-06
### Fixed:
- Accelerate NVDEC VIC surface read/write and colorspace conversion with Arm64 HW intrinsics.
  - Contributes towards upstreaming the currently closed-source macOS build.

## 1.1.601 - 2023-02-05
### Fixed:
- Implement safe depth-stencil blit using stencil export extension.
  - Fixes AMD graphics cards crashing on non-native resolutions in Fire Emblem Engage, Pokémon Scarlet/Violet, Pokémon Sword/Shield, The Legend of Zelda: Link's Awakening, Splatoon 3, Yu-Gi-Oh! Rush Duel: Dawn of the Battle Royale and possibly other games.
  - Fixes low performance on AMD GPUs in Pokémon Scarlet/Violet, Pokémon Sword/Shield and possibly other games.

## 1.1.600 - 2023-02-05
### Fixed:
- Insert bitcast for assignment of fragment integer outputs on GLSL.
  - Fixes a regression from 1.1.549 that broke rendering on OpenGL in several games, including Kirby and the Forgotten Land and Luigi's Mansion 3.

## 1.1.599 - 2023-02-01
### Fixed:
- Implement Account LoadOpenContext.
  - Fixes some multi-game collections that would crash after launching one of the games, such as Prinny Presents NIS Classics Volume 1: Phantom Brave: The Hermuda Triangle Remastered / Soul Nomad & the World Eaters.

## 1.1.598 - 2023-01-30
### Fixed:
- nuget: bump SharpZipLib from 1.4.1 to 1.4.2.
  - Updates the SharpZipLib package version. No changes to emulator functionality.

## 1.1.597 - 2023-01-29
### Added:
- Initial Apple Hypervisor based CPU emulation.
  - Contributes towards upstreaming the currently closed-source macOS build.
  - Allows games to run ARM code natively on Apple Silicon using the Apple Hypervisor framework. Greatly improves performance on Apple Silicon. 

## 1.1.596 - 2023-01-26
### Fixed:
- Relax Vulkan requirements.
  - Redo of 1.1.551 with fixes for the issues that appeared last time, such as broken lighting in several games.

## 1.1.595 - 2023-01-24
### Fixed:
- Vulkan: Reset queries on same command buffer.
  - Contributes towards upstreaming the currently closed-source macOS build.
  - Fixes some visual issues in A Hat in Time and Super Mario Odyssey on macOS.

## 1.1.594 - 2023-01-23
### Fixed:
- Remove use of GetFunctionPointerForDelegate to get JIT cache function pointer.
  - Optimizes JIT code. No known changes in games.

## 1.1.593 - 2023-01-23
### Fixed:
- SPIR-V: Change BitfieldExtract and BitfieldInsert for SPIRV-Cross.
  - Contributes towards upstreaming the currently closed-source macOS build.

## 1.1.592 - 2023-01-22
### Added:
- Add option to register file types.
  - Under tools > manage file types, added options to associate or disassociate Nintendo Switch file extensions with Ryujinx, so that when an nsp or xci file is double-clicked, it opens that game on Ryujinx. Note that this feature doesn't currently work.

## 1.1.591 - 2023-01-22
### Fixed:
- Handle parsing of corrupt Config.json and prevent crash on launch.
  - Fixes a crash on boot that could occur if the config.json file was corrupted or invalid.

## 1.1.590 - 2023-01-22
### Fixed:
- Arm64: Simplify TryEncodeBitMask and use for constants.
  - Improves performance very slightly on ARM64 systems.

## 1.1.589 - 2023-01-22
### Fixed:
- AvaloniaKeyboardDriver: Swallow TextInput events to avoid bell on macOS.
  - Prevents macOS from spamming the bell sound when playing with a keyboard.  

## 1.1.588 - 2023-01-21
### Fixed:
- Allow setting texture data from 1x to fix some textures resetting randomly.
  - Fixes resolution scaling in Cruis'n Blast, Deltarune, Fire Emblem Engage, Monopoly Madness, My Hero One's Justice 2, Pokémon Brilliant Diamond/Shining Pearl, Pokémon Mystery Dungeon: Rescue Team DX, Rune Factory 5, The Stanley Parable: Ultra Deluxe and possibly other games. 

## 1.1.587 - 2023-01-21
### Fixed:
- Ava UI: Various Fixes. 
  - Fixes screenshot functionality not working on Avalonia since 1.1.532.
  - Fixes an issue where game updates would not be removed properly from the JSON file if an update file was moved or renamed.
  - Cleans up some more Ava code.

## 1.1.586 - 2023-01-21
### Fixed:
- Remove use of reflection on GAL multithreading.
  - Code improvement, required for NativeAOT support. No known changes in games.

## 1.1.585 - 2023-01-21
### Fixed:
- nuget: bump Microsoft.CodeAnalysis.Analyzers from 3.3.3 to 3.3.4.
  - Updates Microsoft.CodeAnalysis.Analyzers. No changes to emulator functionality.

## 1.1.584 - 2023-01-21
### Fixed:
- Use volatile read/writes for GAL threading.
  - Contributes towards upstreaming the currently closed-source macOS build.
  - Fixes some instances of random crashing on ARM64 macOS.

## 1.1.583 - 2023-01-21
### Fixed:
- Implement CSET and CSETP shader instructions.
  - Fixes low detail texture bug in Persona 4 Golden.

## 1.1.582 - 2023-01-21
### Fixed:
- nuget: bump System.IdentityModel.Tokens.Jwt from 6.25.1 to 6.26.0.
  - Updates System.IdentityModel.Tokens.Jwt. No changes to emulator functionality.

## 1.1.581 - 2023-01-20
### Added:
- Ava UI: Add Notifications and Cleanup.
  - Adds in-app notifications to the Avalonia UI.
  - Disables "open save directory" options when the given directory does not exist.

## 1.1.580 - 2023-01-20
### Fixed:
- Ava UI: Fix string.Format issues in Locale.
  - Fixes an issue where some windows wouldn't open if UI language was not set to English on Avalonia.

## 1.1.579 - 2023-01-20
### Fixed:
- Catch Profile.json parse to prevent crash on launch.
  - Fixes a crash on boot that could occur if the profiles.json file was corrupted or invalid.

## 1.1.578 - 2023-01-20
### Added:
- Ava UI: Add Control+Cmd+F HotKey for Mac OS.
  - Adds additional hotkey to toggle full screen by pressing ^+⌘+F on macOS.

## 1.1.577 - 2023-01-20
### Added:
- Implement PCM24 output.
  - Allows audio devices that do not support PCM16, PCM32 or float output to have PCM24 and PCM8 as possible output options.

## 1.1.576 - 2023-01-20
### Fixed:
- Ava UI: Fixes and cleanup Updater.
  - Denying an emulator update after startup will no longer disable the option to check for updates on Avalonia.

## 1.1.575 - 2023-01-19
### Fixed:
- Vulkan: Destroy old swapchain on swapchain recreation.
  - Fixes an issue where the image would freeze on AMD graphics cards when exiting fullscreen.
  - Fixes a memory leak on macOS when resizing the window.

## 1.1.574 - 2023-01-18
### Fixed:
- Vulkan: Explicitly enable precise occlusion queries.
  - Contributes towards upstreaming the currently closed-source macOS build.
  - Fixes ink collision in Splatoon 2 and Splatoon 3 on MoltenVK.

## 1.1.573 - 2023-01-18
### Fixed:
- NativeSignalHandler: Fix write flag.
  - Allows Mario Kart 8 Deluxe to use resolution scaling on ARM64 macOS.
  - May improve Linux performance in some situations.

## 1.1.572 - 2023-01-18
### Fixed:
- Optimize string memory usage. Use Spans and StringBuilders where possible.
  - Code cleanup. No changes in games.

## 1.1.571 - 2023-01-18
### Fixed:
- HOS: Load RomFs by pid.
  - Allows separate processes to use separate romfs. No known changes in games.

## 1.1.570 - 2023-01-17
### Fixed:
- CPU: Fix NRE when disposing AddressSpace with 4KB pages support.
  - Fixes an issue from 1.1.568 where the emulator crashed upon stopping emulation. (Note that it can still hang on closing certain games as that's a different issue.)

## 1.1.569 - 2023-01-16
### Fixed:
- ConfigurationState: Default to Vulkan on macOS.
  - Sets graphics backend to Vulkan on macOS as the default setting.

## 1.1.568 - 2023-01-16
### Fixed:
- Implement support for page sizes > 4KB.
  - Contributes towards upstreaming the currently closed-source macOS build.
  - Games can now run without Rosetta on Apple Silicon using a master macOS build.

## 1.1.567 - 2023-01-16
### Fixed:
- Ava UI: Readd some infos to the GameList.
  - Adds missing title ID and file extension information to the games list on the Avalonia UI.

## 1.1.566 - 2023-01-16
### Fixed:
- Add short duration texture cache.
  - Improves performance in Fire Emblem: Three Houses and Hyrule Warriors: Age of Calamity, and possibly other Warriors/Musou games.

## 1.1.565 - 2023-01-15
### Fixed:
- Ava: Fix Linux Vulkan renderer regression.
  - Fixes a regression from 1.1.563 that caused Vulkan to crash on Linux when using Avalonia.

## 1.1.564 - 2023-01-15
### Fixed:
- UI: Fixes GTK sorting regression of #4294.
  - Fixes a regression from 1.1.562 that caused crashing on the GTK UI.

## 1.1.563 - 2023-01-15
### Fixed:
- Ava UI: Renderer refactoring.
  - Refactor and cleanup everything related with Renderer hosting. Should not affect rendering behaviour.

## 1.1.562 - 2023-01-15
### Fixed:
- UI: Fix applications times.
  - Makes play times easier to read.

## 1.1.561 - 2023-01-15
### Fixed:
- Specify image view usage flags on Vulkan.
  - Fixes black screen on Nvidia in games using multisample sRGB textures, such as Pinball FX3 and Sphinx and the Cursed Mummy.

## 1.1.560 - 2023-01-15
### Fixed:
- Implement missing service calls in pm.
  - Allows EdiZon NRO to boot.

## 1.1.559 - 2023-01-15
### Fixed:
- Ava UI: TitleUpdateWindow Refactor.
  - Redesigns the Avalonia title update manager and cleans up its code.

## 1.1.558 - 2023-01-15
### Fixed:
- Audren: Implement polyphase upsampler.
  - Improves accuracy of the upsampler implementation. No known changes in games.

## 1.1.557 - 2023-01-14
### Fixed:
- Ava UI: Fixes "Hide Cursor on Idle" for Windows.
  - Fixes an issue with the cursor not being hidden properly on the Avalonia UI.

## 1.1.556 - 2023-01-14
### Fixed:
- Change GetPageSize to use Environment.SystemPageSize.
  - Allows the emulator to detect the correct page size for the system it's running on.
  - Required for Ryujinx to work on Asahi Linux in the future.

## 1.1.555 - 2023-01-14
### Fixed:
- Fix texture flush from CPU WaitSync regression on OpenGL.
  - Fixes a regression from 1.1.554 that caused Super Mario Odyssey and other games to crash on OpenGL.

## 1.1.554 - 2023-01-13
### Fixed:
- Fix NRE when MemoryUnmappedHandler is called for a destroyed channel.
  - Fixes random crashes in EVE ghost enemies. Possibly a regression from 1.1.361.

## 1.1.553 - 2023-01-13
### Fixed:
- Fix texture modified on CPU from GPU thread after being modified on GPU not being updated.
  - Fixes missing textures in EVE ghost enemies, and possibly other games.

## 1.1.552 - 2023-01-13
### Fixed:
- Revert "Relax Vulkan requirements (#4228)".
  - Reverts the previous change as it caused rendering issues on some games.

## 1.1.551 - 2023-01-13
### Changed:
- Relax Vulkan requirements.
  - The emulator will now request certain graphics features optionally, making it possible to run on more GPUs.
  - Allows some games to work on the Raspberry Pi 4, albeit at non-playable speeds.

## 1.1.550 - 2023-01-12
### Fixed:
- Prepo: Fix SaveSystemReport and SaveSystemReportWithUser IPC definitions.
  - Fixes a small regression from 1.1.519. No known changes in games.
  - Fixes indexes args issue from #4188 (1.1.506).

## 1.1.549 - 2023-01-12
### Added:
- Vulkan: Add workarounds for MoltenVK.
  - Adds MoltenVK configuration class and several workarounds for graphics features not supported by macOS. 
  - Contributes towards upstreaming the currently closed-source macOS build.
  - Allows Mario Kart 8 Deluxe and many other titles to go in-game on Mac. On M1 systems, Rosetta is required for now.

## 1.1.548 - 2023-01-12
### Fixed:
- Ava UI: Reorder settings of Resolution Scaler.
  - "Custom" is now at the bottom of the list.

## 1.1.547 - 2023-01-12
### Fixed:
- Ava UI: Various Fixes.
  - Fixes an error from 1.1.540 that could occur when switching profiles and clicking "Manage saves".
  - Save manager file sizes will be displayed in KB and GB when needed.
  - Other minor adjustments.

## 1.1.546 - 2023-01-12
### Fixed:
- Ava UI: Settings Adjustments.
  - Fixes log settings ordering.
  - Other minor adjustments.

## 1.1.545 - 2023-01-12
### Added:
- PTC: Check process architecture.
  - PPTC files will be disregarded if they are for different CPU architectures (for example, PTC compiled on an x86 PC cannot be transferred to an M1 Mac).

## 1.1.544 - 2023-01-12
### Added:
- ARM64: CPU feature detection.
  - Required to determine what CPU features can be used by the emulator on ARM. No changes in games.

## 1.1.543 - 2023-01-12
### Fixed:
- lm: Handle Tail flag in LogPacket.
  - Fixes logs related to the lm service. No changes in games.

## 1.1.542 - 2023-01-11
### Fixed:
- Ava UI: Move Ava logging to Logger.Debug.
  - Avalonia UI logs (see 1.1.523) will now only show if debug logs are enabled, reducing console spam.

## 1.1.541 - 2023-01-11
### Fixed:
- Ava UI: Fixes PerformanceCheck condition.
  - Fixes "Graphics shader dump path" warning prompt not disabling the setting when the user clicked "Yes" to disable it.

## 1.1.540 - 2023-01-11
### Fixed:
- Ava GUI: User Profile Manager + Other Fixes.
  - Redesigns the user profiles manager on Avalonia and cleans up its code.

## 1.1.539 - 2023-01-10
### Fixed:
- Ava: Fixes Update count in heading.
  - Number of available updates in the title update manager has been corrected.

## 1.1.538 - 2023-01-10
### Fixed:
- Remove textures from cache on unmap if not mapped and modified. 
  - Fixes abnormally high VRAM usage in Eiyuden Chronicle: Rising and Witch's Garden.

## 1.1.537 - 2023-01-10
### Fixed:
- ava: Generate Locale menu automatically.
  - Generates Avalonia UI language selection menu automatically in order to make adding new languages easier. 

## 1.1.536 - 2023-01-10
### Added:
- Implement JIT ARM64 backend.
  - Adds ARM64 target support to the JIT, allowing it to work on ARM CPUs. 
  - Contributes towards upstreaming the currently closed-source macOS build.
  - Paves the way for Ryujinx to run on other ARM devices in the future.

## 1.1.535 - 2023-01-10
### Added:
- Set LSApplicationCategoryType to games.
  - On the next macOS release, automatically adds Ryujinx to the Launchpad games folder. 

## 1.1.534 - 2023-01-10
### Fixed:
- Ava GUI: Fix Context Menu Locales.
  - Corrects device save and BCAT save directory option text. 

## 1.1.533 - 2023-01-10
### Fixed:
- misc: Enforce LF.
  - Improves Ryujinx.sh script handling. 

## 1.1.532 - 2023-01-10
### Fixed:
- ava: Cleanup AppHost.
  - Cleans up AppHost file code. 

## 1.1.531 - 2023-01-10
### Fixed:
- Ava: Add missing null check to ContentDialogHelper.ShowAsync().
  - Fixes a regression that caused the Avalonia UI to crash on the Steam Deck.

## 1.1.530 - 2023-01-09
### Added:
- Add command line arguments to override docked mode.
  - Adds "--docked-mode" and "--handheld-mode" command line arguments for both GUIs to override the state of EnableDockedMode.

## 1.1.529 - 2023-01-09
### Fixed:
- Fix linux packaging step for CI & Add headless build support to Ryujinx.sh.
  - Fixes the previous version not building.

## 1.1.528 - 2023-01-09
### Added:
- Linux: Add Avalonia detection to Ryujinx.sh.
  - Adds a small check to Ryujinx.sh to figure out if Ryujinx or Ryujinx.Ava needs to be executed.

## 1.1.527 - 2023-01-09
### Fixed:
- Replace tabs with spaces across the project. 

## 1.1.526 - 2023-01-09
### Fixed:
- headless: Change window icon size to 48x48.

## 1.1.525 - 2023-01-08
### Added:
- [Headless] Add missing arguments & Fix typos.
  - Adds "--macro-hle", "--hide-cursor", "--profile" and "--root-data-dir" to headless build arguments.
  - Inverts several command line options i.e. EnableInternetAccess is now DisableInternetAccess for the non-default option.
  - Adds a window icon.

## 1.1.524 - 2023-01-08
### Fixed:
- ava: Fixes regressions from refactoring. 
- Fixes the following regressions on the Avalonia GUI:
  - Right click context menu on games now works again.
  - "Stop emulation" menu item now works again.
  - The UI will now overlay properly over games again. 

## 1.1.523 - 2023-01-08
### Fixed:
- Ava: Make Avalonia use our logging system.
  - Avalonia logs will now be logged by Ryujinx.

## 1.1.522 - 2023-01-08
### Fixed:
- Ava GUI: Fix long selection bar broken in #4178 (1.1.520).

## 1.1.521 - 2023-01-08
### Fixed:
- HIPC: Fix reply possibly also receiving one request.
  - Fixes an issue from 1.1.506. No known changes in games.

## 1.1.520 - 2023-01-08
### Fixed:
- Ava GUI: MainWindow Refactor.
  - Refactors the main window code on the Avalonia UI. No notable changes to the window itself.

## 1.1.519 - 2023-01-08
### Fixed:
- Horizon: Impl Prepo, Fixes bugs, Clean things.
  - Ports the prepo service to the new IPC handling from 1.1.506. Not known to affect any games.
  - Moves sm service logs from Info logs to Debug logs.
  - Cleans up sm and lm service code and general fixes.

## 1.1.518 - 2023-01-07
### Fixed:
- MainWindow: Vertically center SearchBox TextPresenter.
  - Centers "Search..." text in the games list search box on the Avalonia GUI.

## 1.1.517 - 2023-01-07
### Fixed:
- ava: Fix regression caused by #4013.
  - Fixes a regression from the previous change that caused the UI to break.

## 1.1.516 - 2023-01-07
### Added:
- Include a start.sh file with correct launch options.
  - Adds a script to run Ryujinx on Linux and simplify its usage.

## 1.1.515 - 2023-01-06
### Fixed:
- Ava GUI: AboutWindow Refactor.
  - Redesigns the "About" window on the Avalonia UI.

## 1.1.514 - 2023-01-06
### Fixed:
- [hipc] Fix 'Unexpected result code Success returned' in Reply().
  - Fixes a crash when minimizing Ryujinx.Headless.SDL2.

## 1.1.513 - 2023-01-06
### Fixed:
- Ava GUI: SettingsWindow Refactor.
  - Refactors the settings window code on the Avalonia UI. No actual changes to the window itself.

## 1.1.512 - 2023-01-06
### Fixed:
- chore: Update Ryujinx.SDL2-CS to 2.26.1.
  - May improve compatibility with certain controllers.

## 1.1.511 - 2023-01-04
### Fixed:
- Misc: Remove duplicated entries and clean locale csproj.
  - Small code cleanup. No changes in games.

## 1.1.508-1.1.510 - 2023-01-04
### Fixed:
- Readd Ryujinx.Ui.LocaleGenerator removed in 1.1.506.
  - Fixes a regression from 1.1.506 where the project couldn't be built with Visual Studio.
- hle: Add safety measure around overflow in ScheduleFutureInvocation.
  - Fixes a regression from 1.1.506 that caused crashing on Linux.

## 1.1.507 - 2023-01-04
### Fixed:
- Make PPTC state non-static.
  - Allows PPTC to be used when the JIT service is loaded, improving loading in Super Mario 64, N64 NSO emulator games and any other games that use this service.

## 1.1.506 - 2023-01-04
### Fixed:
- IPC refactor part 3+4: New server HIPC message processor.
  - Cleans up service implementations and opens the possibility for performance improvements in future changes to services. No known changes in games.

## 1.1.505 - 2023-01-04
### Fixed:
- Update Locale files.
  - Updates Avalonia UI language files with the latest changes from Crowdin.

You can help with missing translations on https://crwd.in/ryujinx

## 1.1.504 - 2023-01-03
### Fixed:
- Avalonia - Add source generator for locale items.
  - Makes it easier to manage localization code for the Avalonia GUI. No changes to actual UI functionality.

## 1.1.503 - 2023-01-02
### Fixed:
- misc: Use official names for NVDEC registers.
  - No changes to emulator functionality.

## 1.1.502 - 2023-01-01
### Fixed:
- chore: Update tests dependencies.
  - No changes to emulator functionality.

## 1.1.501 - 2023-01-01
### Fixed:
- Fix typo in left joycon SL binding.
  - Left SL button was incorrectly labeled as Right SL button.

## 1.1.500 - 2022-12-29
### Fixed:
- Filter hidden game files from the Game List.
  - On the next macOS release, removes "._" files from the games list.

## 1.1.499 - 2022-12-29
### Fixed:
- Use vector outputs for texture operations.
  - May improve performance in certain games on integrated GPUs, and on dedicated GPUs when using resolution scaling.

## 1.1.498 - 2022-12-29
### Fixed:
- HLE: Add basic stubs to get Labo VR booting to title screen.
  - Allows Nintendo Labo Toy-Con 04: VR Kit to boot.

## 1.1.497 - 2022-12-29
### Fixed:
- Vulkan: Don't flush commands when creating most sync.
  - Improves Vulkan performance in Pokémon Scarlet/Violet, The Legend of Zelda: Breath of the Wild, Xenoblade Chronicles Definitive Edition and Xenoblade Chronicles 3.
    - Xenoblade DE and 3 should now perform better on Vulkan than on OpenGL.

## 1.1.496 - 2022-12-29
### Fixed:
- Ava GUI: Restructure Ryujinx.Ava.
  - Code cleanup of the Avalonia project. No changes to emulator functionality.

## 1.1.495 - 2022-12-29
### Fixed:
- Fix for not receiving any SDL events on Linux using Headless build.

## 1.1.494 - 2022-12-28
### Fixed:
- haydn: Add support for PCMFloat, PCM32 and PCM8 conversions.
  - Improves SoundIO compatibility with audio devices that don't expose PCM16.

## 1.1.493 - 2022-12-26
### Fixed:
- Use new ArgumentNullException and ObjectDisposedException throw-helper API.
  - Small .NET code optimizations. No known changes in games.

## 1.1.492 - 2022-12-26
### Fixed:
- GPU: Add fallback when 16-bit formats are not supported.
  - On the next macOS release, fixes "ErrorFormatNotSupported" crashes in Ni no Kuni Wrath of the White Witch, Super Kirby Clash, Vroom in the Night Sky and Ys VIII: Lacrimosa of Dana. Only affects Intel Macs.

## 1.1.491 - 2022-12-26
### Fixed:
- Added Generic Math to BitUtils.
  - Small .NET code optimizations. No known changes in games. 

## 1.1.490 - 2022-12-26
### Fixed:
- bsd::RecvFrom: verify output buffer size before writing socket address.
  - Verifies output buffer size (sockAddrOutSize) is non zero before writing socket address. No known changes in games. 

## 1.1.489 - 2022-12-24
### Fixed:
- Some minor cleanups and optimizations.
  - No known changes to emulator functionality. 

## 1.1.488 - 2022-12-21
### Fixed:
- Implement a software ETC2 texture decoder.
  - Implements a software decoder to decompress ETC2 textures on CPU when the format is not supported on the GPU.
  - Fixes crashes in Infinity Tanks World War 2, Paradigm Paradox, Vegas Party and any other game that presented an ETC2 format error when using Vulkan with Nvidia and AMD GPUs. 

## 1.1.487 - 2022-12-21
### Fixed:
- Fix CPU FCVTN instruction implementation (slow path).
  - Fixes an issue on 2nd gen Intel CPUs and older that caused misaligned text on Two Point Campus and possibly other games.

## 1.1.486 - 2022-12-21
### Fixed:
- GPU: Force rebind when pool changes.
  - Fixes graphical issues on character images in "The New Prince of Tennis: LET'S GO!! ~Daily Life~ from RisingBeat".

## 1.1.485 - 2022-12-21
### Fixed:
- Make UI display correct content in Chinese.
  - Fixes an issue where games wouldn't display the correct title or icon on the games list when system language was set to Chinese.

## 1.1.484 - 2022-12-21
### Fixed:
- hle: Handle GPU profiler and debugger device path correctly.
  - Fixes log warnings in Doukoku Soshite (慟哭そして…).

## 1.1.483 - 2022-12-21
### Fixed:
- Fix DrawArrays vertex buffer size.
  - Fixes vertex explosions in Sphinx and the Cursed Mummy on OpenGL.

## 1.1.482 - 2022-12-20
### Fixed:
- ARMeilleure: Hash _data pointer instead of value for Operand.
  - May slightly improve how long it takes to boot any given game for the first time.

## 1.1.481 - 2022-12-19
### Fixed:
- Avalonia - Fix software keyboard row collision.
  - Fixes an issue where placeholder text would not go away when typing on the software keyboard applet on Avalonia.

## 1.1.480 - 2022-12-19
### Fixed:
- Eliminate zero-extension moves in more cases on 32-bit games.
  - Small code cleanup. May affect 32-bit games, though no changes are known.

## 1.1.479 - 2022-12-18
### Fixed:
- Revert "ARMeilleure: Add initial support for AVX512(EVEX encoding)".
  - Reverted due to a regression causing black screens on CPUs that support AVX-512.

## 1.1.478 - 2022-12-18
### Added:
- ARMeilleure: Add initial support for AVX512(EVEX encoding).
  - Implements enough of the EVEX encoding features to utilize AVX512 instructions for a 128-bit register use-case. Further changes are required for CPUs with AVX-512 support to have a notable performance improvement.

## 1.1.477 - 2022-12-18
### Fixed:
- hle: Fix wrong conversion in UserPresence.ToString.
  - Fixes the bell sound when entering Time Trials in Mario Kart 8 Deluxe.

## 1.1.476 - 2022-12-16
### Fixed:
- nuget: bump Microsoft.NET.Test.Sdk from 17.4.0 to 17.4.1.
  - Updates Microsoft.NET.Test.Sdk. No changes to emulator functionality.

## 1.1.475 - 2022-12-16
### Fixed:
- Implement another non-indexed draw method on GPU.
  - Fixes rendering in Ikaruga.

## 1.1.474 - 2022-12-16
### Fixed:
- GPU: Fix layered attachment write.
  - Fixes a regression introduced in 1.1.418 that broke the crowd rendering in Mario Strikers: Battle League.

## 1.1.473 - 2022-12-15
### Fixed:
- Avalonia: Fix invisible swkbd applet on Linux.
  - The software keyboard applet is now visible again on Avalonia on Linux systems.

## 1.1.472 - 2022-12-15
### Fixed:
- Replace DllImport usage with LibraryImport.
  - Code improvement, required for NativeAOT support. No known changes in games.

## 1.1.471 - 2022-12-15
### Fixed:
- Fix NRE when loading Vulkan shader cache with Vertex A shaders.
  - Fixes a regression that caused Catherine to crash on boot when loading the shader cache.

## 1.1.470 - 2022-12-14
### Fixed:
- Remove Half Conversion.
  - Code improvement. No known changes in games.

## 1.1.469 - 2022-12-14
### Fixed:
- Vulkan: enable VK_EXT_custom_border_color features.
  - Only create a custom border color if the feature is supported and enabled.
  - Fixes Vulkan crashes in Super Smash Bros. Ultimate, Xenoblade Chronicles 2 and other titles when using RADV on Linux.

## 1.1.468 - 2022-12-12
### Added:
- Bsd: Add support for dns_mitm.
  - Allows for simple DNS redirection, which is used by some mods.

## 1.1.467 - 2022-12-12
### Fixed:
- misc: Update to Ryujinx.Graphics.Nvdec.Dependencies 5.0.1-build13.
  - Fixes packaging issues on macOS related to an unsatisfied dependency on libX11.

## 1.1.466 - 2022-12-12
### Fixed:
- Use NuGet Central Package Management to manage package versions solution-wise.
  - Makes version management easier for all dependencies. No changes to emulator functionality. 

## 1.1.465 - 2022-12-12
### Fixed:
- misc: Some fixes to the updaters.
  - Fixes command line being broken when updating on Avalonia.
  - Makes the Avalonia updater fallback to the GTK Ryujinx executable if current name isn't found.
  - Makes permission setter function more generic.
  - Remove direct usage of chmod to use File.SetUnixFileMode.

## 1.1.464 - 2022-12-12
### Fixed:
- Fix "UI" abbreviation being miscapitalized.

## 1.1.463 - 2022-12-12
### Fixed:
- Use method overloads that support trimming. Mark some types to be trimming friendly.
  - Code cleanup. No changes to emulator functionality.

## 1.1.462 - 2022-12-12
### Added:
- Bsd: Implement Select.
  - Allows LAN mode to function in Saints Row: The Third and Saints Row IV.
  - Just Die Already now goes in-game.

## 1.1.461 - 2022-12-10
### Fixed:
- audio: Rewrite SoundIo bindings.
  - Code cleanup. No changes to emulator functionality.

## 1.1.460 - 2022-12-10
### Fixed:
- Fix Lambda Explicit Type Specification Warnings.
  - Code cleanup. No changes to emulator functionality.

## 1.1.459 - 2022-12-10
### Fixed:
- Fix Redundant Qualifer Warnings.
  - Code cleanup. No changes to emulator functionality.

## 1.1.458 - 2022-12-09
### Fixed:
- Fix HasUnalignedStorageBuffers value when buffers are always unaligned.
  - Fixes a regression introduced in 1.1.419 that caused NieR Automata: The End of YoRHa Edition to crash when loading into gameplay.

## 1.1.457 - 2022-12-09
### Fixed:
- Add explicit dependency on System.Drawing.Common on Ryujinx.Ava to workaround trimming bugs.
  - Fixes Avalonia builds crashing on startup since 1.1.456.

## 1.1.456 - 2022-12-09
### Fixed:
- misc: Remove dependency on System.Drawing.Common.
  - Removes System.Drawing.Common, which was used only once for DPI scaling factor, and implements the same behaviour using gdiplus. Reduces emulator size slightly.

## 1.1.455 - 2022-12-09
### Fixed:
- Add concurrency restriction on release workflows.
  - Allows merging multiple pull requests without needing to wait for them to build. 

## 1.1.454 - 2022-12-09
### Fixed:
- misc: Update Ryujinx.Graphics.Nvdec.Dependencies to 5.0.1-build12
  - Updates ffmpeg dependencies to support Linux x64 and macOS.

## 1.1.453 - 2022-12-09
### Fixed:
- ava: Restyle the Status Bar.
  - Some tweaks to the Avalonia status bar where performed (fonts and margin adjustments)
  - Game selector height was increased.

## 1.1.452 - 2022-12-09
### Fixed:
- nuget: bump CommandLineParser from 2.8.0 to 2.9.1.
  - Updates CommandLineParser. No changes to emulator functionality.

## 1.1.451 - 2022-12-08
### Fixed:
- Fix shader FSWZADD instruction.
  - Fixes text rendering in Just Dance 2023, The Stanley Parable: Ultra Deluxe, and possibly other games.
  - Fixes transparency issues in Two Point Campus.
  - Fixes layering issues in OlliOlli World. 

## 1.1.450 - 2022-12-08
### Fixed:
- Shader: Implement PrimitiveID.
  - Fixes overly dark lighting in Dark Souls Remastered.

## 1.1.449 - 2022-12-08
### Fixed:
- Fix inconsistent capitalization.
  - Fixes a typo.

## 1.1.448 - 2022-12-07
### Fixed:
- acc: Stub CheckNetworkServiceAvailabilityAsync.
  - Allows Hulu to boot.

## 1.1.447 - 2022-12-07
### Fixed:
- nuget: bump DynamicData from 7.12.8 to 7.12.11.
  - Updates DynamicData. No changes to emulator functionality.

## 1.1.446 - 2022-12-07
### Fixed:
- nuget: bump NUnit from 3.12.0 to 3.13.3.
  - Updates NUnit. No changes to emulator functionality.

## 1.1.445 - 2022-12-07
### Added:
- Add Ryujinx license to builds.
  - Adds Ryujinx license information file to emulator builds.

## 1.1.444 - 2022-12-07
### Fixed:
- nuget: bump System.Drawing.Common from 6.0.0 to 7.0.0.
  - Updates System.Drawing.Common. No changes to emulator functionality.

## 1.1.443 - 2022-12-07
### Fixed:
- hle: Do not add disabled AoC item to the list.
  - Fixes an issue that caused Mario Kart 8 Deluxe to not work properly when older DLC was disabled but not removed on the DLC list.

## 1.1.442 - 2022-12-06
### Fixed:
- macOS: Fix Struct Layout Packing.
  - Fix struct layout packing so more tests can run on macOS.

## 1.1.441 - 2022-12-06
### Fixed:
- gtk: Fixes warnings about obsolete components.
  - Removes some warnings from the GTK UI.

## 1.1.440 - 2022-12-06
### Fixed:
- Shader: Add fallback for LDG from "ube" buffer ranges.
  - Fixes grass particles in the wind in The Legend of Zelda: Breath of the Wild. May fix similar issues in other games.

## 1.1.439 - 2022-12-06
### Fixed:
- UI: Add Metal surface creation for MoltenVK.
  - Required for basic graphics rendering on macOS.

## 1.1.438 - 2022-12-06
### Fixed:
- nuget: bump XamlNameReferenceGenerator from 1.4.2 to 1.5.1.
  - Updates XamlNameReferenceGenerator. No changes to emulator functionality.

## 1.1.437 - 2022-12-06
### Fixed:
- nuget: bump System.IdentityModel.Tokens.Jwt from 6.25.0 to 6.25.1.
  - Updates System.IdentityModel.Tokens.Jwt. No changes to emulator functionality.

## 1.1.436 - 2022-12-06
### Fixed:
- ava: Cleanup Input classes.
  - Code cleanup. No changes to emulator functionality.

## 1.1.435 - 2022-12-06
### Added:
- amadeus: Add missing compressor effect from REV11.
  - No games are known to use this effect for now.

## 1.1.434 - 2022-12-05
### Fixed:
- Fix storage buffer access when match fails.
  - Fixes a regression from 1.1.430 that caused scanlines on save file icons and occasional black textures in Xenoblade Chronicles Definitive Edition.

## 1.1.433 - 2022-12-05
### Fixed:
- Change default Vsync toggle hotkey to F1 instead of Tab.
  - The default "toggle Vsync" (uncap/cap framerate) hotkey is now F1 and not Tab. Should help with users accidentally turning it off when alt-tabbing.

## 1.1.432 - 2022-12-05
### Fixed:
- nuget: bump Microsoft.CodeAnalysis.CSharp from 4.2.0 to 4.4.0.
  - Updates Microsoft.CodeAnalysis.CSharp. No changes to emulator functionality.

## 1.1.431 - 2022-12-05
### Fixed:
- Fix Sorting Regression.
  - Fixes a regression introduced in 1.1.428 that caused the games list to disappear.

## 1.1.430 - 2022-12-05
### Fixed:
- Fix shaders with global memory access from unknown locations.
  - Fixes a regression from 1.1.427 that caused Mario Golf Super Rush (and possibly others) to crash.

## 1.1.429 - 2022-12-05
### Fixed:
- Update 'OpenGL Log Level' to 'Graphics Backend Log Level'.
  - Renames the OpenGL logging option to properly reflect that it relates to both backends.

## 1.1.428 - 2022-12-05
### Fixed:
- Ava GUI: Several UI Fixes.
  - Adjusts styles and UI elements to more closely match WinUI theming.
  - Adjusts how playtime is represented to hours and minutes.
  - Type boxes and other focusable elements now defocus when empty-space is selected.

## 1.1.427 - 2022-12-05
### Fixed:
- Restrict shader storage buffer search when match fails.
  - May help avoid an error on macOS in the future. No known changes in games.

## 1.1.426 - 2022-12-05
### Fixed:
- Make structs readonly when applicable.
  - Code cleanup. No changes to emulator functionality.

## 1.1.425 - 2022-12-05
### Fixed:
- misc: Fix obsolete warnings in Ryujinx.Graphics.Vulkan.
  - No changes to emulator functionality.

## 1.1.424 - 2022-12-05
### Fixed:
- nuget: bump Microsoft.NET.Test.Sdk from 16.8.0 to 17.4.0.
  - Updates Microsoft.NET.Test.Sdk. No changes to emulator functionality.

## 1.1.423 - 2022-12-04
### Added:
- Add InfoType.MesosphereCurrentProcess.
  - Allows exefs replacement mods and homebrew to easily get their own process handle for use with certain SVCs, such as MapProcessMemory.

## 1.1.422 - 2022-12-04
### Fixed:
- ui: Disallow checking for updates while emulation active.
  - Disables "check for updates" option while a game is running.

## 1.1.421 - 2022-12-04
### Fixed:
- Allow SNorm buffer texture formats on Vulkan.
  - Used by most UE4 games, though not known to affect any of them at the moment.

## 1.1.420 - 2022-12-04
### Fixed:
- Implement non-MS to MS copies with draws.
  - Required by Apple Silicon GPUs. No known changes in games.

## 1.1.419 - 2022-12-04
### Fixed:
- GPU: Use lazy checks for specialization state.
  - Improves performance slightly in Super Mario Odyssey and possibly other games.

## 1.1.418 - 2022-12-04
### Fixed:
- GPU: Swap bindings array instead of copying.
  - Improves performance slightly in Super Mario Odyssey and possibly other games.

## 1.1.417 - 2022-12-03
### Fixed:
- Use source generated regular expressions.
  - Code cleanup. No changes in games.

## 1.1.416 - 2022-12-03
### Fixed:
- Support logging available memory on macOS.
  - Available RAM will be shown on macOS logs on the next macOS update.

## 1.1.415 - 2022-12-02
### Fixed:
- Fix using in Ava.
  - Fixes an oversight in the Avalonia code that caused 1.1.414 not to compile.

## 1.1.414 - 2022-12-02
### Fixed:
- SDL2Driver: Invoke dispatcher on main thread.
  - Required for macOS. No expected changes in games.

## 1.1.413 - 2022-12-02
### Fixed:
- Avalonia - Save Manager.
  - Adds a save manager to the Avalonia UI under Options > Manage User Profiles.
  - Allows for easy file deletion and quick save folder opening.
  - Adds an option to restore lost user profiles using existing saves.

## 1.1.412 - 2022-12-02
### Fixed:
- amadeus: Fix wrong SendCommands logic.
  - May help games with audio desyncs.

## 1.1.411 - 2022-12-02
### Fixed:
- Ava GUI: Add back locales removed in #3955.
  - Adds back "SettingsButtonSave" & "SettingsButtonClose" removed in 1.1.410.
  - Fixes "Close" showing as "SettingsButtonClose" on the  Avalonia UI.

## 1.1.410 - 2022-12-01
### Fixed:
- Ava GUI: Make Dialogue More Intuitive.
  - Renames "Save" to "OK" and "Close" to "Cancel".
  - Layout of buttons adjusted to establish a clearer visual hierarchy (adapts to match OS).
  - "OK" is now bound to Enter and the button is highlighted.
  - "Cancel" is now bound to Escape.

## 1.1.409 - 2022-12-01
### Fixed:
- Revert "nuget: bump SixLabors.ImageSharp from 1.0.4 to 2.1.3 (#3976)".
  - Reverts the previous change.

## 1.1.408 - 2022-12-01 ⚠️ This build has been removed.
### Fixed:
- nuget: bump SixLabors.ImageSharp from 1.0.4 to 2.1.3.
  - Updates SixLabors.ImageSharp dependencies. No changes to emulator functionality.

## 1.1.407 - 2022-12-01
### Fixed:
- chore: Update Silk.NET to 2.16.0.
  - Updates Silk.NET dependencies and Vulkan extensions. No changes to emulator functionality.

## 1.1.406 - 2022-12-01
### Fixed:
- Better SDL2 Audio Init Error Logging.
  - Adds an error to the log when SDL2 fails to initialize. 

## 1.1.405 - 2022-12-01
### Fixed:
- GPU: Track buffer migrations and flush source on incomplete copy.
  - Fixes most cases of vertex explosions in Pokémon Scarlet/Violet.
  - Fixes device loss crashes and possibly vertex explosions in Xenoblade Chronicles 3 on Vulkan, ONLY if shader caches from before this change are purged beforehand. 

## 1.1.404 - 2022-12-01
### Fixed:
- infra: Add distribution files for macOS.
  - Upstreams macOS packing and distribution files.

## 1.1.403 - 2022-11-30
### Fixed:
- Avalonia: Clean up leftover RenderTimer & Fix minimum and initial window size.
  - Black bars will no longer show on the default window size on Avalonia.
  - Framerate on the Avalonia UI is no longer limited (does not affect games). 

## 1.1.402 - 2022-11-30
### Fixed:
- nuget: bump DiscordRichPresence from 1.0.175 to 1.1.3.18.
  - Updates DiscordRichPresence dependencies. No changes to emulator functionality.

## 1.1.401 - 2022-11-30
### Fixed:
- Remove shader dependency on SPV_KHR_shader_ballot and SPV_KHR_subgroup_vote extensions.
  - Required for MoltenVK. No changes in games.

## 1.1.400 - 2022-11-30
### Fixed:
- Ensure that vertex attribute buffer index is valid on GPU.
  - Fixes some crashes on Vulkan on Intel and AMD graphics cards. It's currently unknown which games are affected.

## 1.1.399 - 2022-11-29
### Fixed:
- nuget: bump System.Management from 6.0.0 to 7.0.0.
  - Updates System.Management to 7.0.0. No changes to emulator functionality.

## 1.1.398 - 2022-11-29
### Fixed:
- ConcurrentBitmap: Use Interlocked Or/And.
  - Code cleanup. No changes to emulator functionality.

## 1.1.397 - 2022-11-29
### Fixed:
- chore: Update OpenTK to 4.7.5.
  - Updates OpenTK dependencies. No changes to emulator functionality.

## 1.1.396 - 2022-11-29
### Fixed:
- Avalonia: Update FluientAvalonia
  - Make dialogs work on Linux with Avalonia making it usable on it again.

## 1.1.395 - 2022-11-28
### Fixed:
- GPU: Always draw polygon topology as triangle fan.
  - Fixes the stats chart in Pokémon Legends Arceus and Pokémon Scarlet/Violet on Vulkan and on certain OpenGL drivers that don't support GL_POLYGON in compatibility mode.

## 1.1.394 - 2022-11-28
### Fixed:
- amadeus: Fixes and initial 15.0.0 support.
  - Fixes crashes in Ninja Gaiden Sigma 2, Ninja Gaiden 3: Razor's Edge and Paper Mario: The Origami King.
  - Fixes broken audio in Crash Team Racing Nitro-Fueled.
  - Fix Delay effect wrong variable usage for matrix transform on Stereo, Quadraphonic and Surround codepaths.
  - Update Delay effect Surround matrix to support REV11 optimization.
  - Change voice drop logic to use 32 bits integer to be closer to real firmware. Might fix voice drop issues on some games.
  - Add voice drop parameter support that was introduced in 15.0.0.
  - Accurately stub ExecuteAudioRendererRendering.

## 1.1.393 - 2022-11-27
### Fixed:
- sfdnsres: Fix deserializer of AddrInfoSerialized when addresses are empty.
  - Allows the Homebrew App Store to boot.

## 1.1.392 - 2022-11-27
### Fixed:
- bsd: Fix eventfd broken logic.
  - Required for Pokémon Legends Arceus 1.1.1 to boot with Guest Internet Access enabled, though more changes are necessary for this.

## 1.1.391 - 2022-11-27
### Fixed:
- HLE: fix small issue in IPsmSession.
  - Fixes small logic error in the Psm service. No known changes in games.

## 1.1.390 - 2022-11-26
### Fixed:
- Avalonia: Fix OpenGL crashing on Linux.
  - Fixes a regression from 1.1.389 that caused Avalonia to crash on Linux when using OpenGL.

## 1.1.389 - 2022-11-25
### Fixed:
- Avalonia: Fix invisible Vulkan window on Linux.
  - Fixes the Avalonia rendering window being invisible when using Vulkan on Linux.

## 1.1.388 - 2022-11-25
### Fixed:
- ava: Refactor Title Update Manager window.
  - The Title Update Manager on Avalonia is now redone to be consistent with the changes in 1.1.385.
  - Fixes an issue where trying to scroll with a mouse wheel would expand the window instead, this time for real.

## 1.1.387 - 2022-11-25
### Fixed:
- Fix CB0 alignment with addresses used for 8/16-bit LDG/STG.
  - Fixes a regression introduced in 1.1.355 that caused Xenoblade 3 videos to be more pixelated than normal.

## 1.1.386 - 2022-11-25
### Fixed:
- chore: Update Avalonia related dependencies.
  - Updates Avalonia dependencies. No changes to emulator functionality.

## 1.1.385 - 2022-11-25
### Fixed:
- ava: Rework DLC Manager, add various fixes and cleanup.
  - The DLC Manager on Avalonia is completely redone to enhance the user experience.
  - Fixes an issue where trying to scroll with a mouse wheel on a list with multiple DLCs would expand the window instead.
  - The game list will now wait 1 second after a keyword is typed to search for a game. Previously it would refresh on each keystroke, taking too long to load on big lists.
  - Updates are now selected automatically when added to the Title Update Manager.
  - After deleting a game directory in settings, the next one will be automatically selected.

## 1.1.384 - 2022-11-24
### Fixed:
- nuget: bump SharpZipLib from 1.3.3 to 1.4.1.
  - Updates the SharpZipLib package version. No changes to emulator functionality.

## 1.1.383 - 2022-11-24
### Fixed:
- chore: Update Ryujinx.SDL2-CS to 2.24.2.
  - May improve controller compatibility or sound issues in some games.
    - Controller bindings may need to be reconfigured after this update.

## 1.1.382 - 2022-11-24
### Fixed:
- GPU: Don't trigger uploads for redundant buffer updates.
  - Improves performance in Xenoblade Chronicles: Definitive Edition and The Legend of Zelda: Link's Awakening on Vulkan.

## 1.1.381 - 2022-11-24
### Fixed:
- Reduce usage of Marshal.PtrToStructure and Marshal.StructureToPtr.
  - Code cleanup. No expected changes to emulator functionality.

## 1.1.380 - 2022-11-24
### Fixed:
- ui: Fixes disposing on GTK/Avalonia and Firmware Messages on Avalonia.
  - Fixes an issue where opening a game without installed firmware and then selecting the "OK" or "Open the Setup Guide" options would crash Ryujinx.

## 1.1.379 - 2022-11-24
### Fixed:
- Ryujinx.Ava: Add missing redefinition of app name.
  - Fixes an issue where Ryujinx could sometimes report as "Avalonia Application".

## 1.1.378 - 2022-11-24
### Fixed:
- Fix NRE on Avalonia for error applets with unknown error message.
  - Fixes an issue where unknown errors would crash Avalonia.

## 1.1.377 - 2022-11-24
### Fixed:
- GAL: Send all buffer assignments at once rather than individually.
  - Improves performance significantly in Pokémon Scarlet/Violet, Super Mario Odyssey, Super Smash Bros. Ultimate and any other games that tend to bind many constant buffers at once.

## 1.1.376 - 2022-11-23
### Fixed:
- GPU: Access non-prefetch command buffers directly.
  - Improves performance slightly in Pokémon Scarlet/Violet and Super Mario Odyssey.

## 1.1.375 - 2022-11-23
### Fixed:
- GPU: Relax locking on Buffer Cache.
  - Improves performance in Super Mario Odyssey and possibly other games with high FIFO.

## 1.1.374 - 2022-11-23
### Fixed:
- nuget: bump Avalonia from 0.10.15 to 0.10.18.
  - Updates the Avalonia package version. No changes to emulator functionality.

## 1.1.373 - 2022-11-23
### Fixed:
- ava: Fix JsonSerializer warnings.
  - Fixes some warnings in the Avalonia project. No changes to emulator functionality.

## 1.1.372 - 2022-11-23
### Fixed:
- Update to LibHac 0.17.0.
  - Fixes an issue where Ryujinx would delete the Save folder in the sdcard directory after booting.
  - Improves filesystem emulation stability.

## 1.1.371 - 2022-11-23
### Fixed:
- Stub IFriendService: 1 (Cancel).
  - Allows SnowRunner to proceed past the title screen.

## 1.1.370 - 2022-11-23
### Fixed:
- Avalonia - Fix controller insertion crash.
  - Fixes a crash that occurred when connecting a new controller while the settings window was open on Avalonia.

## 1.1.369 - 2022-11-21
### Fixed:
- Do not update shader state for DrawTextures.
  - Fixes a crash in A Hat in Time that occurred in certain places.

## 1.1.368 - 2022-11-20
### Fixed:
- Use upstream unicorn for Ryujinx.Tests.Unicorn.
  - CPU tests can now be executed on Linux. No changes in games.

## 1.1.367 - 2022-11-20
### Fixed:
- Reword the description of the 6GB expand DRAM hack to be less tantalizing.
  - "Expand DRAM Size to 6GiB" is now named "Use alternative memory layout (Developers)". 

## 1.1.366 - 2022-11-19
### Fixed:
- Unsubscribe MemoryUnmappedHandler even when GPU channel is destroyed.
  - Fixes a regression introduced in 1.1.361 that caused World of Light to crash in Super Smash Bros. Ultimate. 

## 1.1.365 - 2022-11-19
### Fixed:
- Fix shader cache on Vulkan when geometry shaders are inserted.
  - Fixes a crash when loading the shader cache on Vulkan on GPUs affected by 1.1.364 in Pokémon Scarlet/Violet. 

## 1.1.364 - 2022-11-18
### Fixed:
- Move gl_Layer from vertex to geometry if GPU does not support it on vertex.
  - Fixes a crash during boot on Vulkan and a black screen on OpenGL when using Maxwell and older Nvidia GPUs in Pokémon Scarlet/Violet. 

## 1.1.363 - 2022-11-18
### Fixed:
- Vulkan: Clear dummy texture to (0,0,0,0) on creation.
  - Fixes an issue with AMD GPUs on Linux that caused colored filters to appear over the screen in Pokémon Scarlet/Violet when using Vulkan. 

## 1.1.362 - 2022-11-18
### Fixed:
- GPU: Fix thread safety of ReregisterRanges.
  - Fixes some crashes in Pokémon Scarlet/Violet. 
  - May fix similar issues in Pokémon Sword/Shield and possibly other games.

## 1.1.361 - 2022-11-18
### Fixed:
- Prune ForceDirty and CheckModified caches on unmap.
  - Fixes a regression that would degrade performance over time in Super Mario Odyssey.
- Vulkan: Don't create preload command buffer outside a render pass.
  - Improves performance in Pokémon Scarlet/Violet.

## 1.1.359 - 2022-11-17
### Fixed:
- am: Stub GetSaveDataSizeMax.
  - Allows Football Manager 2023 Touch to boot.

## 1.1.358 - 2022-11-17
### Added:
- Use ReadOnlySpan<byte> compiler optimization in more places.
  - Small code optimization. No known changes in games.

## 1.1.357 - 2022-11-17
### Fixed:
- Allow _volatile to be set from MultiRegionHandle checks again.
  - Fixes performance regressions from 1.1.335 that affected Pokémon Sword/Shield, Yu-Gi-Oh! Rush Duel: Dawn of the Battle Royale and possibly other games.

## 1.1.356 - 2022-11-17
### Fixed:
- SPIR-V: Fix unscaling helper not being able to find Array textures.
  - Fixes broken ground textures in Pokémon Scarlet/Violet when using resolution scaling.
  - Fixes upscaling on exploding bubbles in Bubble Bobble and spawn spheres and other effects in Rune Factory 5.

## 1.1.355 - 2022-11-17
### Fixed:
- GPU: Eliminate CB0 accesses when storage buffer accesses are resolved.
  - Improves performance significantly in Xenoblade Chronicles Definitive Edition on Vulkan.
  - Improves performance in Xenoblade 2 and Xenoblade 3 on Vulkan, and in Definitive Edition on OpenGL.
  - Improves performance in Pokémon Scarlet/Violet and possibly other games.

## 1.1.354 - 2022-11-17
### Fixed:
- ci: Clean up Actions leftovers.
  - Fixes Avalonia build versions for pull requests.
  - Ensures that the "--self-contained" doesn't warn at build.

## 1.1.353 - 2022-11-17
### Fixed:
- Capitalization to be consistent.
  - Small grammar changes.

## 1.1.352 - 2022-11-17
### Fixed:
- Allow to start Ryujinx in Wayland environment.
  - Allows Ryujinx to start in Wayland environment, ignoring code to retrieve monitor dimensions.

## 1.1.351 - 2022-11-16
### Fixed:
- Fix Fedora support.
  - Fixes Fedora Linux not having a symlink for libX11.so by attempting to import it by version.

## 1.1.350 - 2022-11-16
### Fixed:
- Prevent raw Unicode control codes from showing on software keyboard applet.
  - Fixes some formatting errors on the software keyboard applet.

## 1.1.349 - 2022-11-16
### Fixed:
- Update units of memory from decimal to binary prefixes.
  - Changes "GB" to "GiB" and "MB" to "MiB" on the UI and the rest of the code.

## 1.1.348 - 2022-11-16
### Fixed:
- Use new C# 11 UTF-8 string literals.
  - Small code optimization. No known changes in games.

## 1.1.347 - 2022-11-16
### Fixed:
- Make use of Random.Shared.
  - Small code optimization. No known changes in games.

## 1.1.346 - 2022-11-16
### Fixed:
- Use new LINQ Order() methods.
  - Small code optimization. No known changes in games.

## 1.1.345 - 2022-11-16
### Added:
- Implement HLE macro for DrawElementsIndirect.
  - Adds an "Enable Macro HLE" option to graphics settings, enabled by default. 
  - When enabled, improves performance on Monster Hunter Rise, NieR Automata: The End of YoRHa Edition, Nintendo Switch Sports (not yet playable) and possibly other games.

## 1.1.344 - 2022-11-15
### Fixed:
- GTK: It's REE-YOU-JINX.
  - Corrects the pronunciation guide in the GTK UI's "about" page.

## 1.1.343 - 2022-11-12
### Fixed:
- UI: Allow overriding graphics backend + Move command line parser into a new class.
  - Adds a new command line option "-g/--graphics-backend" which allows to override the previously configured graphics backend value on launch.
  - Command line arguments are now kept when Avalonia restarts (except for the overridden graphics backend).
  - Reduces the amount of duplicate code between GTK and Avalonia.

## 1.1.342 - 2022-11-12
### Fixed:
- Use vector transform feedback outputs if possible.
  - Fixes grass rendering in Xenoblade Chronicles Definitive Edition on Vulkan on Intel GPUs. 
  - May fix similar issues in Pokkén Tournament or the Xenoblade games on AMD and/or Intel GPUs.

## 1.1.341 - 2022-11-11
### Fixed:
- Fix VertexId and InstanceId on Vulkan.
  - Fixes incorrect rendering in Pokémon Mystery Dungeon Rescue Team DX on Vulkan on Intel GPUs.
  - May fix similar issues in Metro 2033 Redux, Sniper Elite 3 and others. 

## 1.1.340 - 2022-11-10
### Fixed:
- Minor improvement to Vulkan pipeline state and bindings management.
  - No known changes in games.

## 1.1.339 - 2022-11-09
### Changed:
- infra: Migrate to .NET 7
  - Update project to .NET 7 and enable TieredPGO.
  - Possible performance improvements up to 15% in .NET runtime limited scenarios.

## 1.1.338 - 2022-11-03
### Fixed:
- Ensure all pending draws are done before compute dispatch.
  - Nights of Azure 2: Bride of the New Moon now works on Vulkan.

## 1.1.337 - 2022-11-02
### Fixed:
- Vulkan: Implement multisample <-> non-multisample copies and depth-stencil resolve.
  - Fate/Extella: The Umbral Star now works on Vulkan on Nvidia and Intel GPUs. 
  - Sonic Colors: Ultimate now works on Vulkan on Intel GPUs.

## 1.1.336 - 2022-11-02
### Fixed:
- fix: Support FFmpeg 5.1.x for decoding.
  - FFmpeg 5.1+ now plays pre-rendered videos properly on Linux.

## 1.1.335 - 2022-10-29
### Fixed:
- GPU: Use a bitmap to track buffer modified flags.
  - Improves performance significantly (up to 500%) on Bayonetta 3, Mario + Rabidds Kingdom Battle, Mario + Rabbids Sparks of Hope, Monster Hunter Rise, Super Mario 3D All-Stars (Sunshine and Galaxy), Zombie Army 4: Dead War and possibly other games. 

## 1.1.334 - 2022-10-29
### Fixed:
- CI: Fix windows builds missing SourceRevisionId.
  - Windows PR builds will now have version IDs again. 

## 1.1.333 - 2022-10-29
### Fixed:
- Vulkan: Replace VK_EXT_debug_report usage with VK_EXT_debug_utils.
  - No expected changes. 

## 1.1.332 - 2022-10-29
### Fixed:
- SPIR-V: Fix tessellation control shader output types.
  - Fixes crashes on AMD GPUs running Vulkan on Windows in Bayonetta 3 (after the chapter 1 cutscene) and Luigi's Mansion 3 (right before the title screen). 

## 1.1.331 - 2022-10-29
### Added:
- nuget: bump System.IdentityModel.Tokens.Jwt from 6.15.0 to 6.25.0
  - Updates the JWT Token .NET dependency to version 6.25.0.
  - No expected changes.

## 1.1.330 - 2022-10-27
### Fixed:
- AppletAE: Stub SetRecordVolumeMuted.
  - Fixes a crash in Bayonetta 3 when entering gameplay in the first mission.

## 1.1.329 - 2022-10-27
### Fixed:
- hid/irs: Stub StopImageProcessorAsync.
  - Stubs the StopImageProcessorAsync service.
  - Prevents a crash in Game Builder Garage when exiting a game using the IR motion camera.
  - Allows Nintendo Labo Toy-Con 03: Vehicle Kit to progress past the "Make" menu.

## 1.1.328 - 2022-10-26
### Fixed:
- Vulkan: Fix indirect buffer barrier.
  - Fixes an ErrorDeviceLost crash that could occur in Monster Hunter Rise on Nvidia drivers v522.25, and possibly some older ones, when running the game on Vulkan. 

## 1.1.327 - 2022-10-25
### Fixed:
- Vulkan: Use dynamic state for blend constants.
  - Reduces memory usage and slightly speeds up Vulkan pipeline compilation in Mario Kart 8 Deluxe.

## 1.1.326 - 2022-10-23
### Added:
- Ryujinx.Tests.Unicorn: Implement IDisposable.
  - Disposes of Unicorn (CPU emulator used to test validity of ARMeilleure instructions) tests when done. No changes to emulator functionality.

## 1.1.325 - 2022-10-23
### Fixed:
- Attempt to fix issues since github-script v6 upgrade.
  - Fixes some issues with GitHub artifact creation. No changes to emulator functionality.

## 1.1.324 - 2022-10-23
### Fixed:
- Avalonia: Use overlay dialog for controller applet.
  - Fixes an issue where the controller applet was not showing properly in the Avalonia UI.

## 1.1.323 - 2022-10-22
### Fixed:
- nuget: bump SPB from 0.0.4-build24 to 0.0.4-build27.

## 1.1.322 - 2022-10-21
### Fixed:
- CI: Update workflows.
  - Updates Github workflows to the latest version.

## 1.1.321 - 2022-10-21
### Fixed:
- Vulkan: Fix vertex position Z conversion with geometry shader passthrough.
  - Fixes black screen in Game Builder Garage on Vulkan.

## 1.1.320 - 2022-10-19
### Fixed:
- Avalonia: update it_IT.json.
  - Updates the Italian localization for the Avalonia UI.

## 1.1.319 - 2022-10-18
### Fixed:
- Do not clear the rejit queue when overlaps count is equal to 0.
  - No known changes in games.

## 1.1.318 - 2022-10-18
### Added:
- Implement the GetSessionCacheMode in SSL service.
  - No known changes in games.

## 1.1.317 - 2022-10-18
### Fixed:
- Manage state of NfcManager.
  - Fixes Amiibo scanning in Hyrule Warriors Definitive Edition.

## 1.1.316 - 2022-10-18
### Fixed:
- Fix mapping leaks caused by UnmapView not working on Linux.
  - Fixes an issue where UnmapView was failing on Linux because the flags combination being passed was invalid. No known changes in games.

## 1.1.315 - 2022-10-18
### Added:
- A32: Implement VCVTT, VCVTB.
  - Radiant Silvergun is now playable.

## 1.1.314 - 2022-10-18
## Added:
- A64: Add fast path for Fcvtas_Gp/S/V, Fcvtau_Gp/S/V and Frinta_S/V instructions.
  - May reduce stuttering and improve performance in Mario Strikers: Battle League, Mario Party Superstars and Super Smash Bros. Ultimate.

## 1.1.313 - 2022-10-18
### Fixed:
- Avalonia: Update Polish Translation.
  - Updates the Polish localization for the Avalonia UI.

## 1.1.312 - 2022-10-18
### Fixed:
- Vulkan: Dispose TextureStorage when views hit 0 instead of immediately.
  - Reduces VRAM usage in Super Mario Odyssey when running on Vulkan with higher resolution scaling values. May improve VRAM usage on other games.

## 1.1.311 - 2022-10-18
### Fixed:
- Fix: Arguments Break when Updating.
  - Command line arguments will no longer break after updating the emulator.

## 1.1.310 - 2022-10-18
### Fixed:
- Avoid allocations in .Parse methods.
  - No changes in games.

## 1.1.309 - 2022-10-18
### Fixed:
- Vulkan: Fix blit levels/layers parameters being inverted.
  - Fixes a crash before the title screen in Mario + Rabbids Kingdom Battle on Nvidia GPUs using Vulkan.

## 1.1.308 - 2022-10-17
### Fixed:
- Fix kernel VA allocation when random allocation fails.
  - Fixes an issue with random allocations that may have affected some 32-bit games, such as DoDonPachi Resurrection, although no discernible changes were observed during gameplay.

## 1.1.307 - 2022-10-17
### Fixed:
- Avalonia - Remove on property changed call in Time Zone validation.
  - Fixes an issue in the Avalonia UI where using arrow keys in an AutoCompleteTextBox (such as the timezone textbox) would select the first entry and remove all other options.

## 1.1.306 - 2022-10-17
### Fixed:
- Implement OpenDataStorageWithProgramIndex partially.
  - Immortals Fenyx Rising now boots, though it doesn't reach gameplay.
  - Bit.Trip Runner, Bit.Trip Void, MLB The Show 22 and RollerCoaster Tycoon 3 now go in-game. 

## 1.1.305 - 2022-10-16
### Fixed:
- TamperMachine: Fix input mask check.
  - Cheats that required pressing buttons to enable/disable them will now work. 

## 1.1.304 - 2022-10-16
### Fixed:
- Fix various issues caused by Vertex/Index buffer conversions.
  - Fixes some bugs introduced in 1.1.254 and 1.1.278. No known changes in games.

## 1.1.303 - 2022-10-16
### Fixed:
- Fix primitive count calculation for topology conversion.
  - Fixes a regression that caused random triangles to appear on the map in Luigi's Mansion 3.

## 1.1.302 - 2022-10-16
### Fixed:
- Fix phantom configured controllers.
  - Fixes controllers not being disabled properly. Controller applet will no longer ask for a single controller when only one is configured.

## 1.1.301 - 2022-10-15
### Fixed:
- Improve shader BRX instruction code generation.
  - Improves the code generated for BRX instructions. No known changes in games.

## 1.1.300 - 2022-10-15
### Fixed:
- bsd: Check if socket is bound before calling RecvFrom().
  - Fixes a crash in Overpass when selecting a career mode.

## 1.1.299 - 2022-10-10
### Fixed:
- Vulkan: Fix sampler custom border color.
  - Fixes shadows in Xenoblade Chronicles 2 cutscenes when using Vulkan.

## 1.1.298 - 2022-10-09
### Fixed:
- Fix disposed textures being updated on TextureBindingsManager.
  - Fixes a fatal error crash in Crash Team Racing Nitro-Fueled when using Vulkan.

## 1.1.297 - 2022-10-08
### Fixed:
- GPU: Pass SpanOrArray for Texture SetData to avoid copy.
  - Improves performance slightly in NieR Automata: The End of Yorha Edition and UE4 games.

## 1.1.296 - 2022-10-08
### Fixed:
- Vulkan: Fix some issues with CacheByRange.
  - Fixes broken or missing geometry in eBaseball Powerful Pro Yakyuu 2022 and potentially other games that had similar issues with quads.

## 1.1.295 - 2022-10-05
### Fixed:
- Change NvMap ID allocation to match nvservices.
  - Fixes Animal Crossing: New Horizons crashing on start-up without a save file.
  - Fixes other miscellaneous crashes and texture corruptions in Animal Crossing: New Horizons. 
  - Fixes random crashing in The Legend of Zelda: Breath of the Wild.
  - Fixes random crashing when entering or exiting Pokémon centres in Pokémon Sword/Shield.

## 1.1.294 - 2022-10-04
### Fixed:
- Fix memory corruption in BCAT and FS Read methods when buffer is larger than needed.
  - Fixes a crash on the title screen of Sword Art Online: Alicization Lycoris, which now goes in-game.

## 1.1.293 - 2022-10-03
### Fixed:
- Fix shader SULD (bindless) instruction using wrong register as handle.
  - Fixes a regression that caused vertex explosions in Sea of Solitude: The Director's Cut.
  - Fixes rendering in Shadowrun Returns.

## 1.1.292 - 2022-10-03
### Fixed:
- Support use of buffer ranges with size 0.
  - Fixes a regression from 1.1.278 that caused a crash in Fire Emblem Warriors: Three Hopes after the Blue Lions prologue ended.

## 1.1.291 - 2022-10-03
### Fixed:
- Vulkan: Fix buffer texture storage not being updated on buffer handle reuse.
  - Fixes an issue where models would randomly swap back to an old animation frame in UE4 games.

## 1.1.290 - 2022-10-03
### Fixed:
- Avalonia - Fixes updater.
  - Autoupdating will now be possible on Avalonia builds.

## 1.1.289 - 2022-10-02
### Fixed:
- Avalonia: Fix About window not displaying translated window titles.
  - "About" window will now have a properly translated title in different languages on the Avalonia GUI.

## 1.1.288 - 2022-10-02
### Fixed:
- Allow Surface Flinger frame enqueue after process has exited.
  - Fixes an exception that could occur in some rare cases while ending emulation.

## 1.1.287 - 2022-10-02
### Added:
- Volume Hotkeys.
  - Adds hotkeys to increase and decrease the volume by steps of 5%.
  - Default is currently unbound. This can be mapped in Avalonia or via the config json file.

## 1.1.286 - 2022-10-02
### Added:
- ARMeilleure: Add gfni acceleration.
  - Implements gfni instructions to accelerate general purpose bit-shuffling.
  - New instructions are useable on Intel (Icelake 2021 & later) and AMD Zen 4 (2022 & later) CPUs.

## 1.1.285 - 2022-10-02
### Fixed:
- Avoid allocating unmanaged string per shader.
  - No known changes in games.

## 1.1.284 - 2022-10-02
### Added:
- fatal: Implement Service.
  - No changes in games.

## 1.1.283 - 2022-10-01
### Fixed:
- Fix incorrect tessellation inputs/outputs.
  - Fixes missing graphics in The Legend of Heroes: Trails from Zero.
  - Corrects ground rendering in The Witcher 3: Wild Hunt when using Vulkan.

## 1.1.282 - 2022-09-29
### Fixed:
- Fix SSL GetCertificates with certificate ID set to All.
  - Fixes a crash on launch in Life is Strange Remastered. The game is now playable.

## 1.1.281 - 2022-09-29
### Fixed:
- Vulkan: Zero blend state when disabled or write mask is 0.
  - May reduce stuttering and slightly improve performance on Intel and AMD graphics cards.

## 1.1.280 - 2022-09-28
### Fixed:
- Fix ListOpenContextStoredUsers and stub LoadOpenContext.
  - Fixes a crash when launching the games in Prinny Presents NIS Classics Volume 3: La Pucelle: Ragnarok / Rhapsody: A Musical Adventure. The games are now playable.

## 1.1.279 - 2022-09-20
### Fixed:
- Fpsr and Fpcr freed.
  - May reduce stuttering in Tony Hawk's Pro Skater 1 + 2.
  - May further improve pre-rendered video playback.

## 1.1.278 - 2022-09-20
### Fixed:
- Convert Quads to Triangles in Vulkan.
  - Improves Vulkan performance in Fast RMX on Intel GPUs.
  - May improve Vulkan performance in The Legend of Zelda: Skyward Sword HD and all 3 Xenoblade games on Intel GPUs. Might improve Vulkan performance in all of the above games on AMD GPUs. Nvidia Vulkan appears to be unaffected.

## 1.1.277 - 2022-09-19
### Fixed:
- OpenGL: Fix blit from non-multisample to multisample texture.
  - Fixes a rendering regression in Fate/EXTELLA.

## 1.1.276 - 2022-09-19
### Fixed:
- Avalonia - Misc changes to UX.
  - Settings navbar is now full-sized.
  - Alignment in a few windows has been fixed.
  - Number of each controller type is now listed instead of ID.
  - Volume widget on status bar is now aligned and localizable.

## 1.1.275 - 2022-09-19
### Fixed:
- Allow bindless textures with handles from unbound constant buffer.
  - Fixes Sniper Elite 3 crashing on startup.

## 1.1.274 - 2022-09-19
### Changed:
- Avalonia - Use embedded window for Avalonia.
  - Improves frame pacing of games when using the Avalonia UI.
  - Fixes unresponsiveness of the Avalonia UI when using Vulkan.
  - Fixes overlays glitching on fullscreen on Avalonia.
  - Fixes an issue where a previous frame would sometimes show up on games played with the new UI.
  - Allows switching graphics backends and preferred GPU on Avalonia without requiring a restart of the emulator.

## 1.1.273 - 2022-09-19
### Added:
- Implemented in IR the managed methods of the ShlReg region of the SoftFallback class.
  - No known changes in games.

## 1.1.272 - 2022-09-14
### Added:
- A32/T32/A64: Implement Hint instructions (CSDB, SEV, SEVL, WFE, WFI, YIELD).
  - Needed by Hanayaka Nari Waga Ichizoku Modern Nostalgie and Meiji Katsugeki Haikara Ryuuseigumi - Seibai Shimaseu, Yonaoshi Kagyou.

## 1.1.271 - 2022-09-14
### Fixed:
- Periodically Flush Commands for Vulkan.
  - Improves performance on Pokémon Sword/Shield and The Legend of Zelda: Breath of the Wild when using Vulkan.

## 1.1.270 - 2022-09-14
### Fixed:
- Fix partial unmap reprotection on Windows.
  - Fixes a regression in Super Smash Bros. Ultimate that caused some punctuation text to be missing.

## 1.1.269 - 2022-09-13
### Added:
- Implement PLD and SUB (imm16) on T32, plus UADD8, SADD8, USUB8 and SSUB8 on both A32 and T32.
  - Allows more applications to boot through Vita2HOS.
  - May increase compatibility with other 32-bit titles and homebrew.

## 1.1.268 - 2022-09-13
### Added:
- T32: Implement Asimd instructions.
  - Allows VITA-8 to boot through Vita2HOS.
  - May increase compatibility with other 32-bit titles and homebrew.

## 1.1.267 - 2022-09-13
### Fixed:
- Fix bindless 1D textures having a buffer type on the shader.
  - Fixes black screen on Prinny: Can I Really Be the Hero? and Prinny 2: Dawn of Operation Panties, Dood!

## 1.1.266 - 2022-09-13
### Fixed:
- Fix increment on Arm32 NEON VLDn/VSTn instructions with regs > 1.
  - No More Heroes and No More Heroes 2: Desperate Struggle now go in-game.
  - Fixes several missing visual effects in Pikmin 3 Deluxe.
  - Fixes bad voice audio quality in Ni no Kuni Wrath of the White Witch and bad sound quality in Double Dragon Neon and Sky Gamblers: Storm Raiders.
  - Fixes a crash in Valkyria Chronicles when attempting to view the "Encounter at Bruhl" episode.

## 1.1.265 - 2022-09-13
### Fixed:
- Fix R4G4B4A4 format on Vulkan.
  - Fixes text rendering in Ni no Kuni Wrath of the White Witch and Ys VIII: Lacrimosa of Dana.
  - Fixes menu icons in Super Kirby Clash and Vroom in the Night Sky.

## 1.1.264 - 2022-09-11
### Fixed:
- Scale SamplesPassed counter by RT scale on report.
  - Fixes gameplay issues caused by resolution scaling in Splatoon 2 and Splatoon 3, namely specials charging up faster and points being multiplied at higher resolutions, and being unable to swim in ink at lower resolutions.

## 1.1.263 - 2022-09-11
### Fixed:
- Implement VRINT (vector) Arm32 NEON instructions.
  - Ni no Kuni Wrath of the White Witch now goes in-game, though it requires a save file.

## 1.1.262 - 2022-09-10
### Fixed:
- T32: Add Vfp instructions.
  - Allows the triangle homebrew to work on Vita2HOS.

## 1.1.261 - 2022-09-10
### Fixed:
- Implement Thumb (32-bit) memory (ordered), multiply, extension and bitfield instructions.
  - Allows Vita2HOS to go a bit further when launching applications.

## 1.1.260 - 2022-09-10
### Fixed:
- Optimize placeholder manager tree lookup.
  - Reduces the time to stop emulation or close the program when running games with a large amount of memory mappings.
  - Affected games include: Shin Megami Tensei V, Triangle Strategy and possibly some UE4 titles.

## 1.1.259 - 2022-09-10
### Fixed:
- Do not output ViewportIndex on SPIR-V if GPU does not support it.
  - Fixes a crash in Super Smash Bros. Ultimate on older GPUs (pre-Maxwell) using Vulkan.

## 1.1.258 - 2022-09-10
### Fixed:
- Rebind textures if format changes or they're buffer textures.
  - Fixes a regression in Mario Party Superstars in the spotlight minigame where the red spotlight would not render.
  - May affect other titles similarly affected by the regression.

## 1.1.257 - 2022-09-09
### Fixed:
- Allocate work buffer for audio renderer instead of using guest supplied memory.
  - Fixes an access violation crash on Urban Trial Tricky that started happening on 1.1.100.
  - Fixes a crash on boot on Mutant Year Zero: Road to Eden.

## 1.1.256 - 2022-09-09
### Added:
- Add ADD (zx imm12), NOP, MOV (rs), LDA, TBB, TBH, MOV (zx imm16) and CLZ thumb instructions.
  - Allows Vita2HOS to launch again.

## 1.1.255 - 2022-09-09
### Fixed:
- Implement VRSRA, VRSHRN, VQSHRUN, VQMOVN, VQMOVUN, VQADD, VQSUB, VRHADD, VPADDL, VSUBL, VQDMULH and VMLAL Arm32 NEON instructions.
  - Allows Baldur's Gate/ Baldur's Gate II Enhanced Editions, Dies irae -Amantes amentes-, Planescape: Torment/ Icewind Dale Enhanced Editions and Star Wars: Republic Commando to go in-game, possibly fixes other 32-bit games.

## 1.1.254 - 2022-09-08
### Fixed:
- Restride vertex buffer when stride causes attributes to misalign in Vulkan.
  - Fixes vertex explosions in Splatoon 3: Splatfest World Premiere on AMD graphics on Windows, and a crash on Mesa drivers. May improve other games that suffered from vertex explosions on AMD GPUs. 

## 1.1.253 - 2022-09-08
### Fixed:
- Clean up rejit queue.
  - Code cleanup. No expected changes in games. 

## 1.1.252 - 2022-09-08
### Fixed:
- Implemented in IR the managed methods of the Saturating region of the SoftFallback class (the SatQ ones).
  - Greatly improves performance of pre-rendered cutscenes in Astral Chain, Crash Team Racing Nitro-Fueled, Mario + Rabbids: Kingdom Battle, Tony Hawk's Pro Skater 1 + 2, and possibly other games. 

## 1.1.251 - 2022-09-07
### Fixed:
- Transform shader LDC into constant buffer access if offset is constant.
  - Fixes intermittent black screen in Ys VIII: Lacrimosa of DANA.

## 1.1.250 - 2022-09-07
### Fixed:
- bsd: improve socket poll.
  - No expected changes in games.

## 1.1.249 - 2022-09-07
### Added:
- bsd: implement SendMMsg and RecvMMsg.
  - No expected changes in games.

## 1.1.248 - 2022-09-01
### Fixed:
- Bsd: Fix NullReferenceException in BsdSockAddr.FromIPEndPoint().
  - Fixes a crash with Guest Internet Access enabled in Victor Vran Overkill Edition.

## 1.1.247 - 2022-09-01
### Fixed:
- Change vsync signal to happen at 60hz, regardless of swap interval.
  - Fixes voice lines becoming delayed during cutscenes in Tokyo Mirage Sessions #FE Encore.
  - Might fix some game speed issues in The Legend of Zelda: Link's Awakening and Breath of the Wild.

## 1.1.246 - 2022-09-01
### Fixed:
- bsd: Fix Poll(0) returning ETIMEDOUT instead of SUCCESS.
  - No expected changes in games.

## 1.1.245 - 2022-09-01
### Fixed:
- sfdsnres: fix endianess issue for port serialisation.
  - No expected changes in games.

## 1.1.244 - 2022-08-31
### Added:
- account: Implement LoadNetworkServiceLicenseKindAsync.
  - Required for Pokémon Legends: Arceus v1.1.1 to run with Guest Internet Access enabled. The game does not yet boot with this option on, as it requires another change as well.

## 1.1.243 - 2022-08-28
### Fixed:
- Bsd: Fix ArgumentOutOfRangeException in SetSocketOption.
  - Allows Minecraft to boot with "enable guest internet access" DISABLED. Enabling will still cause a crash.

## 1.1.242 - 2022-08-28
### Changed:
- Replace image format magic numbers with enums.
  - Refactors GPU texture format tables to match official NVIDIA open-source headers.
  - Vertex attribute formats are now represented with their own enum.
  - No expected changes in games.

## 1.1.241 - 2022-08-27
### Fixed:
- Avalonia - Update Japanese translation.
  - Brings the Japanese locale up to date for the Avalonia UI.

## 1.1.240 - 2022-08-26
### Fixed:
- Optimize kernel memory block lookup and consolidate RBTree implementations.
  - No known changes, though it might positively affect UE4 games.

## 1.1.239 - 2022-08-26
### Fixed:
- Avalonia - Update Turkish Translation.
  - Updates Turkish localization for the Avalonia UI.

## 1.1.238 - 2022-08-26
### Fixed:
- Update de_DE.json.
  - Updates German localization for the Avalonia UI.

## 1.1.237 - 2022-08-26
### Fixed:
- Update zh_CN.json.
  - Updates simplified Chinese localization for the Avalonia UI.

## 1.1.236 - 2022-08-26
### Fixed:
- Avalonia - Add Polish Translation.
  - Adds a Polish localization for the Avalonia UI.

## 1.1.235 - 2022-08-26
### Fixed:
- Avalonia - Display language names in their corresponding language under "Change Language".
  - Changes language names to their native ones in the Avalonia UI. Before, they were all in English.

## 1.1.234 - 2022-08-26
### Fixed:
- bsd: Fix Poll writting in input buffer.
  - Fixes an oversight in the code. No expected changes to emulator functionality.

## 1.1.233 - 2022-08-26
### Fixed:
- Fast path for Inline-to-Memory texture data transfers.
  - Fixes texture corruption on games that use OpenGL on the Switch, such as Blossom Tales II, Digimon Story Cyber Sleuth, Layton's Mystery Journey, River City Girls Zero, Super Perils of Baking, and more.

## 1.1.232 - 2022-08-25
### Fixed:
- pctl: Implement EndFreeCommunication.
  - Fixes a parental controls service crash in Among Us, Colors Live, Game Builder Garage and Splatoon 3: Splatfest World Premiere.

## 1.1.231 - 2022-08-25
### Fixed:
- misc: Fix missing null terminator for strings with pchtxt.
  - No changes in games.

## 1.1.230 - 2022-08-25
### Added:
- ARMeilleure: Hardware accelerate SHA256.
  - No known changes in games.

## 1.1.229 - 2022-08-25
### Added:
- Implement some 32-bit Thumb instructions.
  - Implements LDM/STM, LDAEX/STLEX, LDR/STR (with register offset shifted by immediate) and LDRD/STRD instructions.
  - No known changes in games.

## 1.1.228 - 2022-08-24
### Fixed:
- Update PPTC dialog text to match label and tooltip.
  - The warning box now properly states that it's queuing a PPTC rebuild and not deleting it.

## 1.1.227 - 2022-08-21
### Fixed:
- Check if game directories have been updated before refreshing GUI.
  - Prevents both UIs from reloading the games list every time settings are updated, and refreshes only if the game folder changes.

## 1.1.226 - 2022-08-20
### Fixed:
- Use RGBA16 vertex format if RGB16 is not supported on Vulkan.
  - Xenoblade Chronicles 3 now boots on AMD graphics cards.

## 1.1.225 - 2022-08-19
### Fixed:
- Change 'Purge PPTC Cache' label & tooltip to reflect function behavior.
  - It is now named "Queue PPTC Rebuild" as the option doesn't purge it completely.

## 1.1.224 - 2022-08-19
### Fixed:
- A few minor documentation fixes.
  - Small code cleanup. No changes in games.

## 1.1.223 - 2022-08-18
### Removed:
- Removed unused usings.
  - Small code cleanup. No changes in games.

## 1.1.222 - 2022-08-17
### Fixed:
- Skipped over the last "Count" key explicitly.
  - Small code cleanup. No changes in games.

## 1.1.221 - 2022-08-17
### Fixed:
- Fix SpirV parse failure.
  - Fixes the Mii editor applet on Vulkan.

## 1.1.220 - 2022-08-17
### Removed:
- Removed extra semicolons.
  - Minor code cleanup. No expected changes.

## 1.1.219 - 2022-08-16
### Fixed:
- Avalonia - Couple fixes and improvements to Vulkan.
  - Fixes a crash that occurred when toggling fullscreen.
  - Adds fallback to OpenGL if Vulkan is not available.
  - Adds swapchain present mode control to GTK.
  - Fixes screenshot feature on Avalonia Vulkan.
  - Fixes favorites not being saved on Avalonia.

## 1.1.218 - 2022-08-16
### Added:
- Vulkan: Add ETC2 texture formats.
  - Adds missing texture formats to Vulkan. On supported Intel and AMD GPUs, games that use these formats, such as Radiation Island or Vegas Party, should now work on Vulkan.

## 1.1.217 - 2022-08-15
### Added:
- am: Stub SetWirelessPriorityMode, SaveCurrentScreenshot and GetHdcpAuthenticationState.
  - Fixes Xenoblade Chronicles 3 photo gallery crash.
  - Fixes Hulu app crashing on startup.

## 1.1.216 - 2022-08-15
### Fixed:
- ControllerApplet: Override player counts when SingleMode is set
  - Reduces controller applet spam in certain titles such as Splatoon 2, Xenoblade Chronicles 3 and other titles that don't like multiple connections.
  - Any title that had significant controller applet log spam may be helped.

## 1.1.215 - 2022-08-14
### Fixed:
- PreAllocator: Check if instruction supports a Vex prefix in IsVexSameOperandDestSrc1.
  - No changes expected in games.

## 1.1.214 - 2022-08-14
### Fixed:
- Fix texture bindings using wrong sampler pool in some cases.
  - Fixes a regression that caused flickering in Animal Crossing: New Horizons, Atelier Ryza (only with Vsync disabled) and No More Heroes 3.

## 1.1.213 - 2022-08-11
### Fixed:
- OpenGL: Limit vertex buffer range for non-indexed draws.
  - Fixes the triangle glitch on fog/smoke in Super Mario Odyssey.
  - Fixes a TDR/driver crash in Xenoblade Chronicles 3 (only on OpenGL).

## 1.1.212 - 2022-08-11
### Fixed:
- Fix blend with RGBX color formats.
  - Fixes broken blending in La-Mulana.

## 1.1.211 - 2022-08-11
### Fixed:
- Rename ToSpan to AsSpan.
  - Small code cleanup.

## 1.1.210 - 2022-08-11
### Added:
- Add Japanese translation to Avalonia UI.

## 1.1.209 - 2022-08-08
### Fixed:
- OpenGL: Fix clear of unbound color targets.
  - Fixes a regression that caused New Super Mario Bros U Deluxe to crash with a NullReferenceException. May fix other games with the same problem.

## 1.1.208 - 2022-08-05
### Fixed:
- Implement Arm32 Sha256 and MRS Rd, CPSR instructions.
  - Mario Kart 8 Deluxe with update 2.1.0 is now playable.

## 1.1.207 - 2022-08-04
### Added:
- Implement HLE macros for render target clears.
  - Adds a HLE macro for render target clears (color and depth-stencil).
  - May result in a minor performance improvement on games that render to array or 3D textures.

## 1.1.206 - 2022-08-03
### Fixed:
- Fix Multithreaded Compilation of Shader Cache on OpenGL.
  - Fixes a regression from 1.1.200 that caused OpenGL to build caches at boot on a single thread. Now it's properly multithreaded again.

## 1.1.205 - 2022-08-02
### Fixed:
- Sfdnsres: Stub ResolverSetOptionRequest.
  - Fixes a crash on boot in Ark: Survival Evolved when Guest Internet Access is enabled.
  - Allows Danger Mouse to go in-game.

## 1.1.204 - 2022-08-02
### Fixed:
- Fix resolution scale values not being updated.
  - Fixes a regression that caused graphical glitches on Xenoblade games when using resolution scaling.

## 1.1.203 - 2022-08-02
### Fixed:
- Fix geometry shader passthrough fallback being used when feature is supported.
  - Fixes a regression on Marvel Ultimate Alliance 3 on Maxwell and newer NVIDIA GPUs when using OpenGL.

## 1.1.202 - 2022-08-02
### Fixed:
- SPIR-V: Initialize undefined variables with 0.
  - Fixes tilt shift blur effect in The Legend of Zelda: Link's Awakening on NVIDIA GPUs.
  - Fixes block flickering in Splatoon 2 on newer NVIDIA GPUs.

## 1.1.201 - 2022-08-01
### Fixed:
- Fix a crash occurring when trying to launch a game with Vulkan on FlatHub releases.

## 1.1.200 - 2022-07-31
### Added:
- Vulkan backend.
- Implemented a Vulkan graphics backend. You can now switch between OpenGL and Vulkan in Settings > Graphics > Graphics Backend.
  - Implemented a GPU selector in the same menu, labeled "Preferred GPU", for systems with more than one graphics card. Keep in mind you can only select the GPU that Vulkan will use, not the one OpenGL will use. 
  - Added a "Texture Recompression" option in graphics settings which, when enabled, will reduce VRAM usage in exchange for slightly worse texture quality (affects both Vulkan and OpenGL). We recommend this for graphics cards that have less than 4GB VRAM.
  - When using Vulkan, AMD and Intel GPUs will see large improvements in compatibility and performance across the board. Use latest graphics drivers for the best experience.
  - Implemented SPIR-V shader backend. Reduces shader compilation times considerably for all GPU vendors, compared to OpenGL's GLSL backend. This results in much less stuttering on first runs.
  - Vulkan supports supersampling at higher than 2x the display resolution, which acts as antialiasing when the rendering resolution is higher than the display's, whereas OpenGL only supports it up to 2x the screen resolution.
  - Vulkan may not have graphical glitches that OpenGL has, such as the co-op player 2 screen in Fire Emblem Warriors: Three Hopes.
  - Certain games, such as Pokémon Legends: Arceus, Pokkén Tournament, Super Mario Odyssey and The Legend of Zelda: Breath of the Wild, have shown slightly better performance on Nvidia Vulkan than on Nvidia OpenGL. 
  - Shader caches from before this change will be deleted, and new shader caches will be starting from zero. This is due to Vulkan and OpenGL caches now being shared.
  - Shader caches built with Vulkan will now be usable with OpenGL and vice versa.
  - Vulkan shaders do not require to be rebuilt after driver updates; however, OpenGL shaders still do.

## 1.1.199 - 2022-07-29
### Fixed:
- Move partial unmap handler to the native signal handler.
  - Greatly improves performance and reduces stuttering on Windows 11.

## 1.1.198 - 2022-07-29
### Fixed:
- Minor Avalonia UI verbiage/case fixes Across languages.

## 1.1.197 - 2022-07-28
### Fixed:
- Avalonia: Another Cleanup.
  - Fixes crashes in the Avalonia UI's DLC Manager that would occur when managing DLC for a game that already had DLC added to it, when selecting 1 or more DLC files and adding them, or when clicking "Remove", "Remove All" or "Save" for titles with no DLC.

## 1.1.196 - 2022-07-28
### Fixed:
- Avalonia: Cleanup UserEditor a bit.
  - Small code cleanup for the user profile editor in the Avalonia UI.

## 1.1.195 - 2022-07-28
### Fixed:
- Fix DMA linear texture copy fast path.
  - Fixes a crash in SD Gundam Battle Alliance Demo.

## 1.1.194 - 2022-07-27
### Added:
- Add a sampler pool cache and improve texture pool cache.
  - Improves performance on Super Zangyura.

## 1.1.193 - 2022-07-25
### Added:
- Backport Avalonia menu/settings tooltips to GTK where possible.
  - New tooltips from the Avalonia UI are now on the current UI as well.

## 1.1.192 - 2022-07-25
### Changed:
- misc: Reformat Ryujinx.Audio with dotnet-format.

## 1.1.191 - 2022-07-24
### Added:
- Resolution scaling hotkeys.
  - Adds hotkeys for changing resolution scaling while a game is running. One increases resolution by a factor of 1 up to 4x; the other decreases resolution by a factor of 1 up to 1x. The hotkeys aren't configured by default, requiring the user to set them up on Avalonia.

## 1.1.190 - 2022-07-24
### Fixed:
- Add support for conditional (with CC) shader Exit instructions.
  - Fixes bloom in Tokyo Mirage Sessions. 

## 1.1.189 - 2022-07-24
### Added:
- feat: add traditional chinese translate (Avalonia).
  - Adds a traditional Chinese localization for the Avalonia UI. 

## 1.1.188 - 2022-07-24
### Fixed:
- Avalonia - Make menuitems toggleable on textclick.
  - Makes it so checkboxes can be enabled/disabled when pressing on their corresponding text on the Avalonia GUI. 

## 1.1.187 - 2022-07-24
### Changed:
- Avalonia - Use content dialog for user profile manager.
  - Moves the user profile window and related windows to a single content dialog on the Avalonia GUI. 

## 1.1.186 - 2022-07-24
### Fixed:
- fix: Ensure to load latest version of ffmpeg libraries first.
  - Fixes a crash related to loading an older version of ffmpeg, instead of the one shipped with the emulator. 

## 1.1.185 - 2022-07-23
### Fixed:
- Minor GTK & Avalonia UI verbiage/case fixes.
  - Small text adjustments in the UIs. 

## 1.1.184 - 2022-07-23
### Fixed:
- Fix decoding of block after shader BRA.CC instructions without predicate.
  - Fixes green lights in Jump Force. 

## 1.1.183 - 2022-07-23
### Fixed:
- Avoid adding shader buffer descriptors for constant buffers that are not used.
  - May slightly improve performance in some games. 

## 1.1.182 - 2022-07-15
### Fixed:
- Avoid scaling 2d textures that could be used as “3d“.
  - Fixes red-tinted textures when upscaling in Agatha Christie: Hercule Poirot - The First Cases, A Hat in Time, Cruis'n Blast, Demon Gaze Extra, Far: Changing Tides, Lost in Random, Pascal's Wager: Definitive Edition, Sherlock Holmes: Devil's Daughter, World's End Club, possibly more. 

## 1.1.181 - 2022-07-14
### Fixed:
- Reduce some unnecessary allocations in DMA handler.
  - Reduces load times slightly and reduces stutters during pre-recorded videos. 

## 1.1.180 - 2022-07-14
### Fixed:
- Remove dependency for FFmpeg.AutoGen and Update FFmpeg to 5.0.1 for Windows.
  - Fixes games crashing on Linux whenever an mpeg pre-rendered video would play. 

## 1.1.179 - 2022-07-14
### Added:
- BSD: Allow use of DontWait flag in Receive.
  - No known changes in games. 

## 1.1.178 - 2022-07-12
### Changed:
- Ava/MainWindow: Do not show Show Console menu item on non-Windows.
  - Hides "Show Console" on Linux in the Avalonia UI. 

## 1.1.177 - 2022-07-11
### Fixed:
- Handle the case where byte size option values are sent to BSD.
  - Fixes a crash in the Super Mario Odyssey online mod when connecting to the server. Note that the SMO online mod still may not work properly.

## 1.1.176 - 2022-07-11
### Fixed:
- Avalonia - Add border to Flyouts.
  - Adds a border to flyouts (menus, dropdowns, etc) to easily tell them from the background. 

## 1.1.175 - 2022-07-11
### Fixed:
- Propagate Shader phi nodes with the same source value from all blocks.
  - Fixes flickering in Monster Hunter Rise: Sunbreak (still requires further changes to get in-game). 

## 1.1.174 - 2022-07-11
### Fixed:
- Avalonia - Make tooltips more useful and descriptive, update Spanish localization.
  - Expands several tooltips to better explain what their respective settings do, and updates the Spanish localization accordingly. 

## 1.1.173 - 2022-07-11
### Fixed:
- Avalonia - Couple fixes and improvements.
  - Fixes a crash in the Avalonia UI when bringing up the autoupdater.
  - Reduces size of cheat window.
  - Enables Tiered Compilation (speeds up Avalonia UI startup time).
  - Removes compiler warnings from the Avalonia project.

## 1.1.172 - 2022-07-11
### Fixed:
- Avalonia - Further Optimize Chinese Translation.
  - Updates the Simplified Chinese localization for Avalonia.

## 1.1.171 - 2022-07-08
### Added:
- UI - Avalonia Part 3.
  - Adds the remaining Avalonia windows. The UI is now at parity with the current GTK UI.

## 1.1.170 - 2022-07-08
### Fixed:
- Avalonia - Use loaded config when assigning controller input.
  - Fixes a crash in the upcoming Avalonia UI that occurs when mapping controller input while a config hasn't been saved for that controller.

## 1.1.169 - 2022-07-08
### Fixed:
- Avalonia - Ensure mouse cursor is only hidden when mouse is in renderer.
  - Fixes a bug in the upcoming Avalonia UI where the mouse cursor wouldn't be hidden properly. 

## 1.1.168 - 2022-07-08
### Changed:
- Relicense Ryujinx.Audio under the terms of the MIT license
  - Adjusts the licence of Amadeus from LGPLv3 to MIT.

## 1.1.167 - 2022-07-08
### Fixed:
- Fix deadlock in mouse input on Avalonia.
  - Fixes a deadlock in the upcoming Avalonia UI that occurs if you open any window while direct mouse input is enabled.

## 1.1.166 - 2022-07-06
### Fixed:
- Fix Vi managed and stray layers open/close/destroy.
  - Portal and Portal 2 are now playable.

## 1.1.165 - 2022-07-06
### Added:
- Implement CPU FCVT Half <-> Double conversion variants.
  - Required by Portal and Portal 2 (however they still require further changes to get in-game). 

## 1.1.164 - 2022-07-05
### Fixed:
- Add support for alpha to coverage dithering.
  - Fixes missing dithering (semi-transparency) effect on objects close to the camera and at the edges of the draw distance in Pokémon Legends: Arceus. 

## 1.1.163 - 2022-07-05
### Added:
- UI - Avalonia Part 2.
  - Adds settings window and subsequent windows and controls to the upcoming Avalonia-based user interface. 

## 1.1.162 - 2022-07-03
### Added:
- ptm: Stub GetTemperature.
  - Stubs GetTemperature service needed by the latest version of nx-hbmenu (Homebrew menu).

## 1.1.161 - 2022-07-02
### Fixed:
- Bindless elimination for constant sampler handle.
  - Allows the Monster Hunter Rise: Sunbreak update to render (still requires further changes to get in-game). 

## 1.1.160 - 2022-06-29
### Fixed:
- ui: Fix timezone abbreviation since #3361.
  - Fixes timezone abbreviation text in system settings. 

## 1.1.159 - 2022-06-25
### Added:
- Add Simplified Chinese to Avalonia (V2).
  - Adds a Chinese localization to the upcoming Avalonia UI. 

## 1.1.158 - 2022-06-25
### Fixed:
- Account for pool change on texture bindings cache.
  - Fixes a regression from 1.1.149 that caused garbled textures on Super Zangyura. 

## 1.1.157 - 2022-06-24
### Fixed:
- timezone: Fix regression caused by #3361.
  - Fixes games that were crashing due to the change in 1.1.156. 

## 1.1.156 - 2022-06-24 [Unpublished]
### Fixed:
- time: Make TimeZoneRule blittable and avoid copies.
  - No known changes in games. 

## 1.1.155 - 2022-06-24
### Fixed:
- Fix ThreadingLock deadlock on invalid access and ExitProcess.
  - Fixes a specific case of the emulator freezing when closing. Does not fix all instances where this happens, however. 

## 1.1.154 - 2022-06-24
### Fixed:
- Ensure texture ID is valid before getting texture descriptor.
  - Fixes a crash in A Hat in Time that would occur after progressing past a certain point in the game.

## 1.1.153 - 2022-06-23
### Changed:
- UI: Some Avalonia cleanup.
  - Cleans up some of the new GUI code. No changes to emulator functionality.

## 1.1.152 - 2022-06-22
### Changed:
- Rewrite kernel memory allocator.
  - Cleans up the kernel memory allocator code. No changes expected in games.

## 1.1.151 - 2022-06-20
### Fixed:
- Fix doubling of detected gamepads on program start.
  - May fix some instances of controller duplicates appearing on the Input Device dropdown.

## 1.1.150 - 2022-06-17
### Fixed:
- Account for res scale changes when updating bindings.
  - Fixes graphical regression when scaling certain games (XCDE/XC2).

## 1.1.149 - 2022-06-17
### Changed:
- Optimize Texture Binding and Shader Specialization Checks.
  - Improves performance in Super Mario Odyssey, The Legend of Zelda: Breath of the Wild, Xenoblade Chronicles Definitive Edition, and possibly others.

## 1.1.148 - 2022-06-17
### Fixed:
- Fix VIC out of bounds copy.
  - Fixes a video crash in LOOPERS.

## 1.1.147 - 2022-06-14
### Fixed:
- Support Array/3D depth-stencil render target, and single layer clears.
  - Fixes missing crowd in Mario Strikers: Battle League.

## 1.1.146 - 2022-06-12
### Fixed:
- Less invasive fix for EventFd blocking operations.
  - Return to single-thread approach for handling sockets.
  - Fixes issues in some games (Pokémon Sword/Shield) where a Hipc response error would crash early into launching.

## 1.1.145 - 2022-06-11
### Fixed:
- Allow concurrent BSD EventFd read/write.
  - Fixes a regression in Diablo II: Resurrected where the game would just hang on a black screen on boot.

## 1.1.144 - 2022-06-11
### Fixed:
- Ignore ClipControl on draw texture fallback.
  - Fixes some games rendering upside-down on AMD and Intel graphics cards, such as Moero Chronicle Hyper. Nvidia is unaffected.

## 1.1.143 - 2022-06-10 
### Fixed:
- Fix instanced indexed inline draw index count.
  - Fixes index count used on the draw passing the count for a single instance. 
  - Fixes performance issues in the 3D sections on Genkai Tokki Moero Crystal H. 

## 1.1.142 - 2022-06-06
### Fixed:
- Fix instanced indexed inline draws.
  - Fixes remaining issues with 3D sections in Genkai Tokki Moero Crystal H. Also fixes performance drops in the game.

## 1.1.141 - 2022-06-05
### Fixed:
- Remove freed memory range from tree on memory block disposal.
  - Fixes an issue where the emulator could crash after stopping emulation and starting another game afterwards.

## 1.1.140 - 2022-06-05
### Fixed:
- Extend uses count from ushort to uint on Operand Data structure.
  - Taiko Risshiden V DX now goes in-game.

## 1.1.139 - 2022-06-05
### Fixed:
- Copy dependency for multisample and non-multisample textures.
  - Fixes black screen in Perky Little Things. 
  - Partially fixes 3D sections in Genkai Tokki Moero Crystal H.

## 1.1.138 - 2022-06-04
### Fixed:
- Fix a potential GPFIFO submission race.
  - No expected changes in games.

## 1.1.137 - 2022-06-02
### Fixed:
- Fix 3D semaphore counter type 0 handling.
  - Fixes a bug where 0 would be released from counter instead of a semaphore payload.
  - The Elder Scrolls V: Skyrim now goes in-game.

## 1.1.136 - 2022-06-01
### Changed:
- infra: Switch to win10-x64 RID and fix PR comment for Avalonia and SDL2 artifact rename.
  - Windows Ryujinx builds now target Windows 10/11.
  - Windows 7, 8 and 8.1 are no longer supported.
  - Avalonia builds posted on PRs by the GitHub bot will be hidden under an "Experimental GUI (Avalonia)" tab. 
  - Headless builds will move back under the "GUI-less (SDL2)" tab. 

## 1.1.135 - 2022-05-31
### Changed:
- Rewrite SVC handler using source generators rather than IL emit.
  - Replace all instances of Reflection.Emit from the codebase with new source generators for runtime code generation.
  - Ryujinx codebase should now be eligible for .NET Ahead-of-Time compilation.
  - Fixes black screen deadlock on boot in Genkai Tokki Moero Crystal H.

## 1.1.134 - 2022-05-31
### Changed:
- Refactor CPU interface to allow the implementation of other CPU emulators.
  - Refactors the existing CPU related interfaces (and also adds new ones) to allow other CPU emulators to be implemented. This includes not only JIT-based emulators, but also hypervisors (for example, Apple Hypervisor).
  - No expected changes in games.

## 1.1.133 - 2022-05-31
### Fixed:
- Allow loading NSPs without a NCA inside.
  - Homebrew applications that are packed as NSP files can now boot.

## 1.1.132 - 2022-05-21
### Fixed:
- Don't force DPI aware on Avalonia.
  - Fixes an issue where per-monitor DPI was not working on the new UI. Does not affect the current UI.

## 1.1.131 - 2022-05-18
### Fixed:
- Fix audio renderer error message result code base.
  - Changes how this specific error is displayed on the console. No changes to emulator functionality.

## 1.1.130 - 2022-05-16
### Fixed:
- UI - Scale end framebuffer blit.
  - Fixes rendering when desktop scaling is over 150%.

## 1.1.129 - 2022-05-15 
### Fixed:
- Fixes the Avalonia updater.
  - Updates the auto-updater code to include the Avalonia paths.


## 1.1.128 - 2022-05-15 
### Fixed:
- Fix Amiibo image path.
  - Fixes a regression that caused crashing when an Amiibo was scanned.

## 1.1.127 - 2022-05-15 
### Fixed:
- gh-actions: Prefix Avalonia builds with test- and disable pre-release.
  - Fixes the updater downloading the wrong Ryujinx build. 

## 1.1.126 - 2022-05-15 
### MISC:
- Pre-release build.

## 1.1.125 - 2022-05-15 
### Added:
- Add Avalonia builds to release.
  - Avalonia builds will now be downloadable on GitHub PR artifacts.

## 1.1.124 - 2022-05-15 
### Fixed:
- misc: Clean up of CS project after Avalonia merge.
  - No expected changes in emulator functionality.

## 1.1.123 - 2022-05-15 
### Fixed:
- sdl2: Update to Ryujinx.SDL2-CS 2.0.22.
  - Fixes G-Shark gamepads.
  - Fixes wired PowerA GameCube controllers.
  - Fixes broken motion controls on Linux.
  - Likely fixes compatibility with more unofficial controllers.

## 1.1.122 - 2022-05-15
### Added:
- Avalonia UI: Part 1
  - Implements the foundations for the UI update to Avalonia.
  - Further parts will be merged before the UI is active.

## 1.1.121 - 2022-05-14
### Fixed:
- Prefetch capabilities before spawning translation threads.
  - Fixes a race condition that could cause games to crash when recompiling shaders.

## 1.1.120 - 2022-05-12
### Fixed:
- Implement Viewport Transform Disable.
  - Fixes the interface in Dragon Quest Builders.
  - Fixes the title screen in River City Girls Zero.
  - Fixes a regression that caused broken menus in Zombies Ate My Neighbors and Ghoul Patrol.
  - Fixes save slot thumbnails and screen copies in the NSO N64 emulator (Mario Kart 64 monitors), screen copies in the Citra RetroArch core, icons in RetroArch, possibly other similar bugs.

## 1.1.119 - 2022-05-07
### Added:
- hid: Various fixes and cleanup.
  - Implements and cleans up various hid functions and services. 
  - RetroArch and likely other similar homebrew are now bootable.

## 1.1.118 - 2022-05-05
### Fixed:
- Add alternative "GL" enum values for StencilOp.
  - Fixes some broken graphics in the Citra RetroArch core, possibly fixes graphics in other homebrew applications.

## 1.1.117 - 2022-05-05 
### Added:
- Enable JIT service LLE.
  - Enables the JIT service, required by the NSO Nintendo 64 emulator and Super Mario 3D All-Stars (Super Mario 64), allowing them to run. It is not an actual service implementation, rather it runs the service on the firmware, so this is an "LLE" approach as opposed to the usual HLE approach where the service is re-implemented on the emulator.
  - Requires firmware version 10.0.0 minimum.

## 1.1.116 - 2022-05-05 
### Fixed:
- Fix shared memory leak on Windows.
  - Fixes a memory leak that would occur when stopping and restarting emulation. 

## 1.1.115 - 2022-05-04 
### Added:
- infra: Warn about support drop of old Windows versions.
  - Shows a warning message to users on Windows 7, 8, 8.1 and older Windows 10 versions stating that Ryujinx support for these versions will be dropped starting June 1st, 2022.

## 1.1.114 - 2022-05-04 
### Fixed:
- Remove AddProtection count > 0 assert.
  - Small code correction. This change only affects debug builds. 

## 1.1.113 - 2022-05-03 
### Changed:
- Change github build workflow to not use hardcoded versioning
  - Fixes an oversight that caused a few PR builds to display an incorrect version number. 

## 1.1.112 - 2022-05-03 
### Added:
- Implement PM GetProcessInfo Atmosphere extension (partially).
  - Adds support for Skyline + ARCropolis mods. Super Smash Bros Ultimate mods that rely on ARCropolis are now usable on Ryujinx. 

## 1.1.111 - 2022-05-02 
### Added:
- Implement code memory syscalls.
  - Implements code memory related syscalls, used by applications that generate and/or modify code at runtime.
  - Required by emulators that use a JIT (NSO N64) and mods that patch for function hooking game code on-the-fly (Skyline/ARCropolis). Note that neither will work with these changes alone.

## 1.1.110 - 2022-05-02
### Added:
- Support memory aliasing.
  - Increases accuracy of fast memory manager modes, allowing for things like IPC, shared memory, transfer memory and code memory to be implemented properly.
  - Paves the way for running sysmodules with fast memory manager modes enabled, as well as running the NSO Nintendo 64 emulator and the Skyline mod manager for Super Smash Bros Ultimate in the future.
  - Fast memory manager modes will no longer work on Windows 7 and Windows 8.

## 1.1.109 - 2022-05-02 
### Fixed:
- Fix flush action from multiple threads regression.
  - Fixes graphical issues in Catherine: Full Body and Pokémon Legends: Arceus due to a regression introduced in 1.1.107.

## 1.1.108 - 2022-05-01 
### Fixed:
- Restrict cases where vertex buffer size from index buffer type is used.
  - Fixes a regression introduced in 1.1.95 that caused visual glitches on certain particle effects in Xenoblade 2 (visible for instance in Godfrey's awakening).

## 1.1.107 - 2022-04-29
### Fixed:
- Fix various issues with texture sync.
  - Fixes a regression in Xenoblade titles where visuals would randomly flash.
  - May fix random bugs in Breath of the Wild such as "air swimming" or other texture streaming bugs.

## 1.1.106 - 2022-04-20 
### Added:
- T32: Implement load/store single (immediate).
  - No changes expected in games.

## 1.1.105 - 2022-04-20
### Fixed:
- Fix broken motion controls when using SDL2.
  - Fixes motion controls on multiple games such as Mario Kart 8 Deluxe; The Legend Of Zelda: Breath of the Wild; Kirby And The Forgotten Land and many others when enabled using the default SDL2 option.

## 1.1.104 - 2022-04-15
### Added:
- Implement HwOpus multistream functions.
  -  Implements multistream related Opus decoding functions. 
  -  Required by MLB The Show 22 and potentially others.


## 1.1.103 - 2022-04-15
### Fixed:
- ReactiveObject: Handle case when oldValue is null.
  - Fixes a possible null exception in the future Avalonia UI.

## 1.1.102 - 2022-04-10
### Fixed:
- ForceDpiAware: X11 implementation.
  - Makes Ryujinx DPI aware on X11 for Linux.

## 1.1.101 - 2022-04-10 
### Added:
- New shader cache implementation.
  - Rewrites both the memory shader cache and the disk shader cache.
  - Old shaders will automatically be converted to the new format when you first boot a game with an existing shader cache.
  - Fixes a slight performance degradation that could occur over time as more shaders were cached.
  - Closing a game will now be slightly faster as the shader cache no longer needs to be recompressed (since shader caches no longer use .zip archives).
  - It is now possible to close the emulator while shaders are loading. 
  - Fixes crashing due to corrupted shaders. The emulator will now rebuild the broken shaders and boot normally.
  - Bindless textures, used by Mario Party Superstars, Pokémon Brilliant Diamond/Shining Pearl, and the vast majority of UE4 games (No More Heroes 3, Shin Megami Tensei V), can now be cached by the emulator's shader cache. These games will be a lot smoother as a result.
  - Completely fixes long boot times on Pokémon BDSP after 2nd run.
  - Fixes graphical glitches in Yokai Watch 1, possibly other games.
  - Fixes a freeze in the Near Forest in Atelier Sophie 2: The Alchemist of the Mysterious Dream.

## 1.1.100 - 2022-04-09 
### Fixed: 
- Fix tail merge from block with conditional jump to multiple returns
  - Fixes audio and visual slowdowns after scanning an Amiibo in games like Animal Crossing: New Horizons. May help similar issues in other titles.

## 1.1.99 - 2022-04-08 
### Added: 
- Implement VMAD shader instruction and improve InvocationInfo and ISBERD handling.
  - Fixes homebrew that uses Nouveau OpenGL and geometry or tessellation shaders. No known changes in commercial games.

## 1.1.98 - 2022-04-08 
### Fixed:
- Allow copy texture views to have mismatching multisample state.
  - Fixes black screen in Pinball FX3.

## 1.1.97 - 2022-04-08
### Fixed:
- Lop3Expression: Optimize expressions.
  - No changes expected in games.

## 1.1.96 - 2022-04-08
### Changed:
- Remove save data creation prompt.
  - Save data directories will now be created automatically and logged in the console.

## 1.1.95 - 2022-04-08
### Fixed:
- Calculate vertex buffer size from index buffer type.
  - Prevents out of memory errors and crashes on Super Mario 64 (SM3DAS) and Perky Little Things. Note that these games need more fixes to work.

## 1.1.94 - 2022-04-08
### Fixed:
- amadeus: Improve and fix delay effect processing.
  - Reworks the sound delay effect processing and cleans up the code.
  - Fixes a bug in the surround sound code. No known changes in games.

## 1.1.93 - 2022-04-07 
### Fixed:
- HID: Signal event on AcquireNpadStyleSetUpdateEventHandle.
  - Fixes random controller disconnects on Flip Wars.

## 1.1.92 - 2022-04-07 
### Fixed:
- LibHac: Update to 0.16.1.
  - Don't fail when EnsureApplicationSaveData tries to create a temporary storage that already exists. Should allow NSO titles to boot again.
  - Support reading XCI files that contain the initial data/key area.
  - Add key sources for system version 14.0.0

## 1.1.91 - 2022-04-06 
### Added:
- amadeus: Update to REV11.
  - This implements all of the ABI changes from REV11 from the new 14.0.0 firmware update. 
  - To our knowledge no games on the Nintendo Switch use these new features at the current moment, but future games likely will. 

## 1.1.90 - 2022-04-05 
### Fixed:
- Do not clamp SNorm outputs to the [0, 1] range on OpenGL.
  - Fixes reflections and lighting on LEGO Star Wars: The Skywalker Saga.
  - Fixes white geometry in Fast RMX.

## 1.1.89 - 2022-04-04 
### Fixed:
- Implement primitive restart draw arrays properly on OpenGL.
  - Fixes white lines in the sky on some Hatsune Miku: Project DIVA Mega Mix clips.

## 1.1.88 - 2022-04-04 
### Fixed:
- Do not force scissor on clear if scissor is disabled.
  - Fixes menu and text glitches on Kirby and the Forgotten Land, and maybe other titles with similar problems.

## 1.1.87 - 2022-04-04 
### Fixed:
- Small graphics abstraction layer cleanup.
  - No known changes in games.

## 1.1.86 - 2022-04-04 
### Fixed:
- Fix shader textureSize with multisample and buffer textures.
  - Fixes graphical issues in Rune Factory 5 and Bubble Bobble 4 Friends.

## 1.1.85 - 2022-03-26 
### Changed:
- infra: Put SDL2 headless release inside a GUI-less block in PR.
  - Download links of PR builds without an user interface will now be hidden. This avoids people downloading them unknowingly.

## 1.1.84 - 2022-03-23 
### Fixed:
- Support NVDEC H264 interlaced video decoding and VIC deinterlacing.
  - Fixes videos in non-Japanese versions of Layton's Mystery Journey. The game now plays them instead of crashing.
  - Fixes every video in Star Wars Episode I: Racer.

## 1.1.83 - 2022-03-22 
### Fixed:
- hle: Some cleanup.
  - Cleaned up the HLE and VirtualFileSystem folders in the code. No changes expected in games.

## 1.1.82 - 2022-03-21 
### Fixed:
- Memory.Tests: Make Multithreading test.
  - Makes the intermittent test failure more explicit so it’s not confused with other errors. 

## 1.1.81 - 2022-03-20 
### Fixed:
- Don't restore Viewport 0 if it hasn't been set yet.
  - Fixes a driver crash when starting some games, introduced in 1.1.79.
  - Games that were black screening with a GPU syncpoint error should now boot correctly (Triangle Strategy, DBFZ etc.)

## 1.1.80 - 2022-03-20 
### Fixed:
- De-tile GOB when DMA copying from block linear to pitch kind memory regions.
  - Fixes texture corruption on games that use OpenGL on the Switch, including Cartoon Network: Battle Crashers, Digimon Story Cyber Sleuth: Complete Edition, Ghoul Patrol (partially), Professor Layton's Mystery Journey, Snack World: The Dungeon Crawl, Zombies Ate My Neighbours (partially), among others.

## 1.1.79 - 2022-03-20 
### Fixed:
- Fix OpenGL issues with RTSS overlays and OBS Game Capture
  - RTSS and overlays that use it should no longer cause certain textures to load incorrectly (Mario Kart 8, Pokémon Legends Arceus).
  - OBS Game Capture should no longer crop the game output incorrectly, flicker randomly, or capture with incorrect gamma.

## 1.1.78 - 2022-03-20 
### Fixed:
- oslc: Fix condition in GetSaveDataBackupSetting.
  - Fixes a regression introduced in 1.1.69 where Animal Crossing: New Horizons would not boot anymore without a save file. Note that the game still crashes most of the time without one.

## 1.1.77 - 2022-03-19 
### Fixed:
- InstEmitMemoryEx: Barrier after write on ordered store.
  - No changes expected in games.

## 1.1.76 - 2022-03-14
### Added:
- ntc: Implement IEnsureNetworkClockAvailabilityService.
  - Needed by Splatoon 2 with Guest Internet Access enabled. The game is now playable with this setting.

## 1.1.75 - 2022-03-14
### Fixed:
- Caching local network info and using an event handler to invalidate as needed.
  - Improves slowdown in calendar menu in Fire Emblem: Three Houses.

## 1.1.74 - 2022-03-14
### Added:
- Implement S8D24 texture format.
  - Fixes starbits interaction in Super Mario Galaxy, now allowing the game to be progressed through.
  - Fixes fog/depth of field/depth particles in SuperTuxKart.

## 1.1.73 - 2022-03-14
### Fixed:
- Dynamically increase buffer size when resizing.
  - Reduces the boot time (from black screen to Game Freak logo) on Pokémon Brilliant Diamond/Shining Pearl by almost half with PPTC enabled.
  - Greatly improves title screen animation and overall performance on Super Mario Galaxy.

## 1.1.72 - 2022-03-14 
### Added:
- Ui: Add option to show/hide console window (Windows-only).
  - Windows users can now toggle the console under Options > Show Log Console.

## 1.1.71 - 2022-03-14 
### Fixed:
- Initialize indexed inputs used on next shader stage.
  - Fixes another regression introduced in 1.1.61 that would cause shaders to fail to compile on WarioWare: Get It Together! and probably other games using indexed attributes.

## 1.1.70 - 2022-03-14 
### Fixed:
- Do not initialize geometry shader passthrough attributes.
  - Fixes a regression introduced in 1.1.61 that caused solid black/ transparent characters (again) on Game Builder Garage. 

## 1.1.69 - 2022-03-12 
### Added:
- Implement `GetSaveDataBackupSetting` of OLSC service.
  - Allows ACNH from 2.0.5 onwards to boot.

## 1.1.68 - 2022-03-12 
### Added:
- Implement setting to rotate stick axis by 90 degrees.
  - Allows the stick to be rotated in all possible orientations (in conjunction with inversion).
  - Games that use sideways joycons (Super Mario Party etc.) will be able to take advantage of this.

## 1.1.67 - 2022-03-12 
### Fixed:
- Fix GetUserDisableCount NRE.
  - Fixes a "NullReferenceException" that could happen when closing the emulator or stopping emulation, reported on Splatoon 2. 
  - Does NOT fix most instances of emulator crashing when quitting.

## 1.1.66 - 2022-03-12 
### Fixed:
- Limit number of events that can be retrieved from GetDisplayVSyncEvent.
  - Fixes "WaitSynchronization InvalidHandle" error spam on .hack//G.U. Last Recode, making the game playable with logs enabled.

## 1.1.65 - 2022-03-11 
### Fixed:
- KThread: Fix GetPsr mask
  - No changes expected in games.

## 1.1.64 - 2022-03-07 
### Fixed:
- amadeus: Fix wrong Span usage in CopyHistories.
  - Fixes a crash in Mononoke Slashdown, which now goes in-game.
  - Fixes a crash in Paper Mario: The Origami King during a cutscene in Shangri-Spa. 

## 1.1.63 - 2022-03-06 
### Added:
- T32: Implement Data Processing (Modified Immediate) instructions.
  - No changes expected in games.

## 1.1.62 - 2022-03-06 
### Added:
- Mod loading from atmosphere SD directories.
  - Implements addition of SD card paths into the ModLoader so that standard Atmosphere/hardware directory set up mods can be used semi-seamlessly. You can now right click a game and click "Open Atmosphere Mods Directory" to access the folder.

## 1.1.61 - 2022-03-06 
### Fixed:
- Only initialize shader outputs that are actually used on the next stage.
  - Fixes models not rendering in Pokémon Legends: Arceus on AMD OpenGL (Windows).
  - May improve performance in select games e.g. PLA and Link's Awakening for Intel iGPUs (Mesa).

## 1.1.60 - 2022-03-05 
### Fixed:
- A32: Fix ALU immediate instructions.
  - No changes expected in games.

## 1.1.59 - 2022-03-05 
### Fixed:
- Decoders: Fix instruction lengths for 16-bit branch instructions.
  - No changes expected in games.

## 1.1.58 - 2022-03-04 
### Changed:
- Decoder: Exit on trapping instructions, and resume execution at trapping instruction.
  - No changes expected in games.

## 1.1.57 - 2022-03-04 
### Added:
- T32: Implement B, B.cond, BL, BLX.
  - Implements remaining thumb CPU instructions. No changes expected in games.

## 1.1.56 - 2022-03-04 
### Added:
- Preparation for initial Flatpack and FlatHub integration.
  - Initial changes required to publish Ryujinx on FlatHub, a Linux app store which is also used by the Steam Deck.

## 1.1.55 - 2022-03-02 
### Added:
- Implement -p or --profile command line argument.
  - Implements a command line argument for specifying which profile to load, overriding the default behavior of loading the most recently used profile. This is useful for people with shared computers, who can now set up 2 (or more) different Ryujinx desktop shortcuts by adding -p and the profile name in shortcut properties > target.

## 1.1.54 - 2022-02-26 
### Fixed:
- Update LibHac to v0.16.0.
  - Adds support for reading NCAs with compressed sections. Iridium and Gunvolt Chronicles: Luminous Avenger iX 2 can now boot.
  - The emulator will now be able to recover from situations where external things mess with extra data files in the save data file system, instead of just erroring.

## 1.1.53 - 2022-02-22 
### Added:
- T32: Implement ALU (shifted register) instructions.
  - No expected changes to emulator functionality.

## 1.1.52 - 2022-02-22
### Fixed:
- Allow textures to have their data partially mapped.
  - Fixes Miitopia crashing in the underground maze.
  - Fixes crashing in Star Ocean First Departure R.

## 1.1.51 - 2022-02-22 
### Fixed:
- Perform unscaled 2d engine copy on CPU if source texture isn't in cache.
  - Reduces stuttering and fixes texture problems in A Hat in Time.
  - Improves stuttering in UE4 games that use texture streaming, such as Yoshi's Crafted World.
  - Fixes the water in Fatal Frame: Maiden of Black Water.

## 1.1.50 - 2022-02-22 
### Added:
- ARMeilleure: Implement single stepping.
  - No expected changes to emulator functionality.

## 1.1.49 - 2022-02-22 
### Fixed:
- gui: Fixes the games icon when there is an update.
  - Updated games will now also display the updated icon on the games list.

## 1.1.48 - 2022-02-22 
### Fixed:
- ARMeilleure: Fix BLX and BXWritePC.
  - Ensures PC is appropriately masked in BXWritePC and BLX (reg) uses BXWritePC.

## 1.1.47 - 2022-02-22 
### Changed:
- Collapse AsSpan().Slice(..) calls into AsSpan(..).
  - No changes to emulator functionality.

## 1.1.46 - 2022-02-19 
### Fixed:
- Add dedicated ServerBase for FileSystem services.
  - Improves menu performance in Super Smash Bros Ultimate.
  - Reduces stuttering on some button advanced cutscenes in Xenoblade Chronicles: Definitive Edition.
  - May improve other instances of stuttering while streaming assets or loading anything.

## 1.1.45 - 2022-02-17 
### Fixed:
- PPTC version increment.
  - Fixes games getting stuck during boot, right after loading shaders.

## 1.1.44 - 2022-02-17 
### Added:
- Enable CPU JIT cache invalidation.
  - This change will be required in the future to make applications that load code dynamically (NROs, mainly Super Smash Bros Ultimate) or that have self-modifying code (certain Skyline/ARCropolis mods) function properly.

## 1.1.43 - 2022-02-17 
### Fixed:
- Prefer texture over textureSize for sampler type.
  - Fixes shaders failing to compile on some games, however, there seems to be no visible differences.

## 1.1.42 - 2022-02-17 
### Changed:
- Use BitOperations methods and delete now unused BitUtils methods.
  - Replaces BitUtils.CountTrailingZeros/CountLeadingZeros/IsPowerOfTwo with BitOperations methods.
  - No changes expected in games.

## 1.1.41 - 2022-02-17 
### Changed:
- Move kernel syscall logs to new trace log level.

## 1.1.40 - 2022-02-17 
### Added:
- Implement/Stub mnpp:app service and some hid calls.
  - Required by SNES v3.0.0 games (NSO collection), however, these are not playable yet.
  - Allows Nintendo Switch Sports Online Play Test to boot.

## 1.1.39 - 2022-02-17 
### Fixed:
- Decoders: Add IOpCode32HasSetFlags.
  - Fixes "Unhandled exception caught: System.InvalidCastException: Specified cast is not valid" error on boot introduced in 1.1.36.

## 1.1.38 - 2022-02-17
### Added:
- Added trace log level.
  - Adds a "trace" log level in developer logs.

## 1.1.37 - 2022-02-17
### Changed:
- Change ServiceNv map creation logs to the Debug level.
  - Removes quite a bit of unneeded log spam.

## 1.1.36 - 2022-02-17 
### Added:
- ARMeilleure: Thumb support (all T16 instructions).
  - Implements all 16-bit thumb CPU instructions.
  - No changes expected in games.

## 1.1.35 - 2022-02-17 
### Fixed:
- misc: Update GtkSharp.Dependencies and speed up initial Windows build.
  - Fixes flickering tooltips.
  - Windows versions will now build faster on GitHub.

## 1.1.34 - 2022-02-17 
### Added:
- Use ReadOnlySpan<byte> compiler optimization for static data.
  - No changes expected in games.

## 1.1.33 - 2022-02-17 
### Fixed:
- Use a basic cubic interpolation for the audren upsampler.
  - Improves audio in The Legend of Zelda: Skyward Sword HD.

## 1.1.32 - 2022-02-16 
### Fixed:
- amadeus: Fix PCMFloat datasource command v1.
  - Small code correction. No changes expected in games.

## 1.1.31 - 2022-02-16
### Fixed:
- Do not allow render targets not explicitly written by the fragment shader to be modified.
  - Fixes cave rendering in Pokémon Legends: Arceus.
  - Fixes weird lines in Pokémon Sword/Shield.
  - Fixes black water in Paper Mario: The Origami King.
  - Fixes blue emblems on ships in Monster Hunter Rise.
  - Fixes overbright jellyfish in NEO: The World Ends with You.

## 1.1.30 - 2022-02-16 
### Fixed:
- amadeus: Fix limiter correctness.
  - Fixes missing audio on Nintendo Switch Sports Online Play Test.

## 1.1.29 - 2022-02-16 
### Fixed:
- When copying linear textures, DMA should ignore region X/Y.
  - Allows River City Girls Zero to get ingame.

## 1.1.28 - 2022-02-16 
### Changed:
- Adjustmentments to controller deadzone calculation.
  - Improves small movements at cardinal directions.
  - Removes "8-axis" effect at high deadzone values.

## 1.1.27 - 2022-02-13 
### Changed:
- Use Enum and Delegate.CreateDelegate generic overloads.
  - Remove unused EnumExtensions.cs.
  - No changes to emulator functionality.

## 1.1.26 - 2022-02-11 
### Fixed:
- InstEmitMemory32: Literal loads always have word-aligned PC.
  - No changes to emulator functionality.

## 1.1.25 - 2022-02-11 
### Fixed:
- Fix missing geometry shader passthrough inputs.
  - Fixes a regression introduced in 1.0.6988 that caused solid black/ transparent characters on Game Builder Garage.

## 1.1.24 - 2022-02-10 
### Fixed:
- Ship SoundIO library only for the specified runtime.
  - Ensures that the SoundIO project gets "RuntimeIdentifiers" property when built as a subproject, so that the correct platform-specific files are provided.

## 1.1.23 - 2022-02-09 
### Fixed:
- Add a limit on the number of uses a constant may have.
  - Deathsmiles II now works.

## 1.1.22 - 2022-02-09 
### Changed:
- misc: Make PID unsigned long instead of long.
  - Code cleanup. No changes in games.

## 1.1.21 - 2022-02-08
### Added:
- ARMeilleure: A32: Implement SHSUB8 and UHSUB8.
  - Implements missing CPU instructions. No known changes in games.

## 1.1.20 - 2022-02-07
### Fixed:
- Fix headless sdl2 option string.

## 1.1.19 - 2022-02-06
### Fixed:
- Make sure mesa_glthread gets a lowercase string on Linux.
  - Fixes a bug in which MESA was provided with an incorrect environment variable controlling backend threading.

## 1.1.18 - 2022-02-06
### Added:
- ARMeilleure: A32: Implement SHADD8.
  - Implements SHADD8 CPU instruction. No expected changes in games.

## 1.1.17 - 2022-02-06
### Added:
- ARMeilleure: OpCodeTable: Add CMN (RsReg).
  - Implements missing variant of CMN instruction.

## 1.1.16 - 2022-02-02
### Fixed:
- Try to ensure save data always has a valid owner ID.
  - Fixes "ResultFsPermissionDenied (2002-6400)" error that would cause games to close during boot with lots of "ThreadTerminating" errors.

## 1.1.15 - 2022-01-31
### Fixed:
- Fix bug that could cause depth buffer to be missing after clear.
  - Fixes a regression introduced in 1.0.7168 that caused models not to render in Sonic Colors: Ultimate.

## 1.1.14 - 2022-01-30
### Changed:
- Remove Appveyor from Readme and SLN.

## 1.1.13 - 2022-01-29
### Fixed:
- Fix small precision error on CPU reciprocal estimate instructions.
  - Fixes some twitching animations in Pokémon Legends: Arceus, for example on the main character's left arm.

## 1.1.12 - 2022-01-29
### Fixed:
- kernel: A bit of refactoring and fix GetThreadContext3 correctness.
  - Code cleanup for the kernel. No changes expected in games.

## 1.1.11 - 2022-01-27
### Fixed:
- Add timestamp to 16-byte/4-word semaphore releases.
  - Fixes 20fps cap in The Legend of Zelda: Breath of the Wild.
  - Fixes Pokémon Legends: Arceus being more pixelated than normal.

## 1.1.10 - 2022-01-27
### Fixed:
- Fix res scale parameters not being updated in vertex shader.
  - Pokémon Legends: Arceus no longer breaks graphics at higher resolutions when Gastly is spawned. 

## 1.1.9 - 2022-01-25
### Fixed:
- Convert Octal-Mode to Decimal.
  - Fixes autoupdater not setting the correct permissions on Linux/Unix. This would sometimes cause the Ryujinx file to lose its "executable" attribute after an autoupdate. 

## 1.1.8 - 2022-01-24
### Fixed:
- Fix regression on PR builds version number since new release system.
  - Fixes PR builds showing as "dirty" builds.

## 1.1.7 - 2022-01-24
### Fixed:
- Fix calls passing V128 values on Linux.
  - Fixes a regression introduced in 1.0.7000 where in some cases, during the pre-allocation stage, the new register operations would not be added to the call operation node. This would cause the register allocator to not keep track of the fixed registers (possibly overwriting the register values), and also to do register allocation for the operands passed on the call (which it should not do).
  - Fixes Pokémon Sword/Shield saves becoming corrupted on Linux.
  - Fixes a crash when booting Splatoon 2 v5.5.0 on Linux.
  - Fixes software memory manager mode not working on Linux.

NOTE: existing saves created on any version after 1.0.7000 are most likely actually corrupted, so you'll need to delete them. Saves created before the bug was introduced (or created on Windows) should be fine.

## 1.1.6 - 2022-01-23
### Fixed:
- amadeus: Fix possible device sink input out of bound.
  - Fixes a crash in Death Coming. Game now boots to menus, however, it will still crash when attempting to contact online servers.

## 1.1.5 - 2022-01-23
### Fixed:
- Set _vibrationPermitted to return True.
  - Games which respect IHidServer::IsVibrationPermitted should now allow vibration to function, for example, Catherine: Full Body.

## 1.1.4 - 2022-01-22
### Fixed:
- Add support for BC1/2/3 decompression (for 3D textures).
  - Fixes garbled text in Tales of Vesperia.
  - Fixes blocky explosions in Xenoblade Chronicles 2.
  - Fixes rain in Ghosts 'n Goblins Resurrection.

## 1.1.3 - 2022-01-22
**WARNING**: This version requires a manual update by redownloading it from <https://ryujinx.org/download> as a result of AppVeyor takedown of the project.
### Changed:
- Release system was switched to GitHub Release as a result of AppVeyor takedown of the project.

## 1.0.7181 - 2022-01-21
### Fixed:
- Fix deadlock for GPU counter report when 0 draws are done.
  - Fixes a rare bug where reporting a counter for a region containing 0 draws could deadlock the GPU, usually showing an error saying "Gpu AwaitResult: Error: Query result timed out. Took more than 5000 tries".
  - This uncommon bug affected games such as Mario Kart 8 Deluxe, Splatoon 2 and Super Mario Odyssey when backend multithreading was set to Auto/On.

## 1.0.7180 - 2022-01-21
### Fixed:
- Add host CPU memory barriers for DMB/DSB and ordered load/store.
  - Fixes softlocks in Pokémon Brilliant Diamond/Shining Pearl and Pokémon Mystery Dungeon DX.
  - May fix or reduce softlocks in Pokémon Sword/Shield, Xenoblade Chronicles 2 and Yumenikki -Dream Diary-, possibly other games with similar softlocks.

## 1.0.7179 - 2022-01-21
### Changed:
- Stop using glTransformFeedbackVaryings and use explicit layout on the shader.
  - Reduces code differences between main build and Vulkan branch. No changes in games.

## 1.0.7178 - 2022-01-20
### Added:
- Add capability for BGRA formats.
  - Reduces code differences between main build and Vulkan branch. No changes in games.

## 1.0.7177 - 2022-01-20
### Added:
- Implement FCVTNS (Scalar GP).
  - Allows NBA 2K21 to boot.

## 1.0.7176 - 2022-01-18
### Changed:
- Readme overhaul.
  - Updates and cleans up the Readme.md file.

## 1.0.7175 - 2022-01-16 
### Fixed:
- Scale scissor used for clears.
  - Fixes a regression introduced in 1.0.7168 that would cause the screen to flicker in some games with resolution scale other than native, like Luigi's Mansion 3 or Tetris 99.

## 1.0.7174 - 2022-01-16 
### Fixed:
- kernel: Fix deadlock when pinning in interrupt handler.
  - Fixes a deadlock on DoDonPachi Resurrection when starting a new game.
  - May fix similar deadlocks on other games.

## 1.0.7173 - 2022-01-16
### Fixed:
- Fix return type mismatch on 32-bit titles.
  - Fixes an assert that was caused by the return type not matching the actual return type of the function, due to the address being 32-bits. 
  - Only affects debug builds.

## 1.0.7172 - 2022-01-13
### Added:
- ssl: Implement SSL connectivity.
  - Adds support for SSL connection using .NET APIs for it.
  - May improve games that connect to non-Nintendo servers.

## 1.0.7171 - 2022-01-12 
### Changed:
- bsd: Revamp API and make socket abstract.
  - Cleans up the emulator's sockets code. No known changes to emulator functionality.

## 1.0.7170 - 2022-01-12
### Fixed:
- sfdnsres: Fix serialization issues.
  - Fixes a crash in Monster Hunter Rise when guest Internet access is enabled.

## 1.0.7169 - 2022-01-12
### Changed:
- Update to LibHac 0.15.0.
  - No changes to emulator functionality.

## 1.0.7168 - 2022-01-11
### Fixed:
- Fix render target clear when sizes mismatch.
  - Fixes Pathway not entirely clearing the screen.

## 1.0.7167 - 2022-01-11 
### Fixed:
- Fix adjacent 3d texture slices being detected as Incompatible Overlaps.
  - Fixes some regressions introduced in 1.0.7162 which caused 3D texture data to be lost for most slices.
  - Fixes colour grading in Xenoblade Chronicles 2, and probably more games.

## 1.0.7166 - 2022-01-11
### Changed:
- account: Rework LoadIdTokenCache to auto generate a random JWT token.

## 1.0.7165 - 2022-01-11
### Changed:
- sfdnsres: Block communication attempt with NPLN servers.
  - Blocks the emulator from communicating with Monster Hunter Rise servers.

## 1.0.7164 - 2022-01-10 
### Added:
- Implement IMUL, PCNT and CONT shader instructions, fix FFMA32I and HFMA32I.
  - Required by MelonDS Switch port and some homebrew applications. (MelonDS still needs more changes to work.)
  - Fixes a regression introduced in 1.0.7069.

## 1.0.7163 - 2022-01-10 
### Fixed:
- Fix sampled multisample texture size.
  - Fixes rendering in Okami HD.

## 1.0.7162 - 2022-01-09
### Fixed:
- Texture Sync, incompatible overlap handling, data flush improvements.
  - Fixes white water and teleportation animation in Breath of the Wild.
  - Fixes rainbow lighting in Splatoon 2 after loading screens.
  - Fixes many rendering/ texture streaming issues in (mostly) UE3/UE4 games, including A Hat in Time, Brothers: A Tale of Two Sons, Darksiders 3, Hellblade: Senua's Sacrifice, Life is Strange: True Colors, possibly more.
  - Fixes texture corruption in The Witcher 3.
  - Fixes Mario Kart 8 Deluxe replay thumbnails being from the previous race or black.

## 1.0.7161 - 2022-01-08 
### Fixed:
- Return error on DNS resolution when guest internet access is disabled.
  - Fixes a regression introduced in 1.0.7137 that made Crash Bandicoot 4 crash early on boot after trying to connect to some server. Note that the game will still crash if guest internet access is enabled.

## 1.0.7160 - 2022-01-08
### Fixed:
- Add support for render scale to vertex stage.
  - Fixes render scale causing offset bloom (ghost images) in Super Mario Party, Mario Party Superstars and Clubhouse Games.
  - Fixes grid-like artifacts when increasing the resolution on Hyrule Warriors: Age of Calamity.

## 1.0.7159 - 2022-01-04
### Added:
- CPU - Implement FCVTMS (Vector).
  - Allows XCOM 2 Collection to boot.

## 1.0.7158 - 2022-01-03
### Fixed:
- sfdnsres: Implement NSD resolution.
  - Fixes a missing implementation usage of NSD on IResolver when requested on GetAddrInfoRequest* and GetHostByNameRequest*.

## 1.0.7157 - 2022-01-03
### Fixed:
- Fix build id case issue for enabled cheats.
  - Fixes an issue where cheats wouldn't work if the cheat file name was lowercase.

## 1.0.7156 - 2022-01-03
### Added:
- Implement analog stick range modifier.
  - Adds range modification to the analog sticks of a given controller. Setting it above 1.00 makes it easier for controllers (especially older ones) to reach max stick values.

## 1.0.7155 - 2022-01-03
### Added:
- ffmpeg: Add extra checks and error messages.
  - In Linux, these logs will make it more evident that a game is crashing because the necessary ffmpeg packages aren't installed.

## 1.0.7154 - 2022-01-03
### Added:
- Add Cheat Manager.
  - Adds a cheat manager which makes it possible to disable and enable installed cheats while a game is running. However, it does not allow you to edit or add cheats, and any new cheats added to the cheat file while a game is running, will not work.
  - Cheat manager can be accessed by right clicking games on the list or from Actions > Manage Cheats during gameplay.

## 1.0.7153 - 2022-01-03
### Added:
- misc - Improve DNS blacklist for Nintendo servers.
  - Blacklists more DNS addresses for Nintendo’s servers.

## 1.0.7152 - 2021-12-31
### Fixed:
- Force crop when presentation cached texture size mismatches.
  - Fixes rendering being shifted up slightly in Hades.
  - Fixes NSO Nintendo 64 game selection being shifted up. (The NSO games still require more changes to run.)
  - Fixes similar issue in Super Mario Sunshine.

## 1.0.7151 - 2021-12-30 
### Fixed:
- Add support for the R4G4 texture format.
  - Fixes black HUD elements in the Nintendo 64 NSO version of Ocarina of Time. (The NSO games still require more changes to run.)

## 1.0.7150 - 2021-12-30 
### Fixed:
- Fix A1B5G5R5 texture format.
  - Fixes graphical glitches in the Nintendo 64 NSO version of Ocarina of Time. May fix similar glitches in other N64 emulated titles. (The NSO games still require more changes to run.)

## 1.0.7149 - 2021-12-30 
### Changed:
- friend: Stub IsFriendListCacheAvailable and EnsureFriendListAvailable.
  - Super Bomberman R Online will no longer crash on boot, however it will still get stuck on the loading screen due to other issues.

## 1.0.7148 - 2021-12-30
### Changed:
- am: Stub SetMediaPlaybackStateForApplication.
  - Required by the YouTube app.

## 1.0.7147 - 2021-12-30 
### Added:
- kernel: Implement thread pinning support.
  - Adds support for 8.x thread pinning changes and implements SynchronizePreemptionState syscall.
  - May fix some softlocks. 

## 1.0.7146 - 2021-12-29
### Fixed:
- Improve SocketOption handling.
  - Fixes some warnings caused by missing options.

## 1.0.7145 - 2021-12-29 
### Changed:
- hid: A little cleanup.
  - Small code cleanup. No changes expected in emulator functionality.

## 1.0.7144 - 2021-12-28
### Fixed:
- Flip scissor box when the YNegate bit is set.
  - Fixes in-game UI in Bloons TD 5.
  - Fixes menus being cut off in the YouTube app.
  - May fix similar issues in games using OpenGL on the Switch.

## 1.0.7143 - 2021-12-28
### Fixed:
- Fix GetHostByNameRequestWithOptions and GetHostByAddrRequestWithOptions.
  - Allows the Twitch app to boot further, but it still doesn't work as it requires unimplemented SSL functions.

## 1.0.7142 - 2021-12-27
### Fixed:
- Use minimum stream sample count on SDL2 audio backend.
  - Fixes "New audio stream setup with a sample count of ..." log spam followed by massive slowdown in some games, such as Final Fantasy VII, when using the SDL2 audio backend. 

## 1.0.7141 - 2021-12-27
### Fixed:
- Fix wrong title language.
  - Fixes a regression introduced in 1.0.7131 that caused game titles to display in the wrong language (for example, Korean being displayed when British English was selected).

## 1.0.7140 - 2021-12-26 
### Fixed:
- Fix DMA copy fast path line size when xCount < stride.
  - Fixes some random crashes in the Youtube app.
  - Possibly fixes some other games that do DMA copy with linear source textures. 

## 1.0.7139 - 2021-12-26 
### Fixed:
- Fix missing default value of audio volume.
  - Volume level default is now set to 100% instead of 0.

## 1.0.7138 - 2021-12-26
### Fixed:
- Fix I2M texture copies when line length is not a multiple of 4.
  - Fixes some texture corruption on games using OpenGL on the Switch, such as subtitle text in Cat Girl Without Salad. 
  - Fixes a similar issue in the YouTube app.

## 1.0.7137 - 2021-12-26 
### Fixed:
- Fix GetAddrInfoWithOptions and some sockets issues.
  - A new "Enable guest Internet access" option has been added. When enabled, applications might try to access their servers. (This does NOT include Nintendo Switch Online servers.)
  - Allows the YouTube app to run. Requires "Enable guest Internet access".
  - Might improve games with network related issues.

## 1.0.7136 - 2021-12-26
### Fixed:
- Fix bug causing an audio buffer to be enqueued more than once.
  - Fixes audio in the YouTube app. Potentially fixes games with broken audio.

## 1.0.7135 - 2021-12-23
### Changed:
- Revert "sdl2: Update to Ryujinx.SDL2-CS 2.0.19" (1.0.7132).
  - Reverted as it was causing crashes on latest Windows 10 build for some people. 

## 1.0.7134 - 2021-12-23
### Changed:
- Remove PortRemoteClosed warning.
  - Removes the warning as the result is not really an error, but a normal result that is returned under normal operation, when a service session is closed. 

## 1.0.7133 - 2021-12-23
### Changed:
- misc: Update SPB to 0.0.4-build17.
  - Update to a new SPB version targeting .NET 6.

## 1.0.7132 - 2021-12-23
### Fixed:
- sdl2: Update to Ryujinx.SDL2-CS 2.0.19.
  - Fixes G-Shark gamepad.
  - Fixes broken motion controls on Linux.

## 1.0.7131 - 2021-12-23
### Fixed:
- Update to LibHac v0.14.3.
  - Support reading NCAs with sparse partitions. Fixes NSPs with FS entry offsets outside of the total NCA length being unable to boot.
  - Allow deleting read-only files and directories in LocalFileSystem. Fixes
Ryujinx saves getting corrupted if backed up using Google Drive.
  - Disable AesXtsFileSystem. Fixes
LibHac failing to decrypt some games on launch with AES-XTS keys error, such as Alien: Isolation or Pokkén Tournament DX Demo.
  - The IFileSystem interface has been updated for system version 12.0.0. Now it uses the Fs.Path type for paths instead of a Span<byte>.
  - LibHac now uses SharedRef<T> and UniqueRef<T> types which are similar to the std::shared_ptr and std::unique_ptr types used in Horizon. These help ensure resources are properly closed. FS IPC interfaces were updated to use these types.
  - Fix loading NCAs that don't have a data partition.
  - Ruined King: A League of Legends Story now goes in game.
  - Hextech Mayhem: A League of Legends Story now goes in game.
  - Fire Emblem: Shadow Dragon and the Blade of Light now goes in game
  - Lost in Random now goes in game.
  - Last Stop now goes in game.

## 1.0.7130 - 2021-12-23
### Added:
- Add Volume Controls + Mute Toggle (F2).
  - Adds volume controls to the Settings > System page, as well as a volume indicator in the bottom bar.
  - Clicking the volume indicator in the bottom bar or pressing F2 toggles mute. 

## 1.0.7129 - 2021-12-19
### Fixed:
- Fix for texture pool not being updated when it should + buffer texture fixes.
  - Fixes black vertex explosions on Dragon Quest XI S and possibly other UE4 games.
  - Fixes vertex explosions in Minecraft: Bedrock Edition.
  - Fixes black/flickering textures in SnowRunner, Balan Wonderworld Demo, SpongeBob SquarePants: Battle for Bikini Bottom, Ender Lilies and Yoshi's Crafted World (costume menu).
  - Improves rendering slightly in GTA San Andreas (Trilogy).

## 1.0.7128 - 2021-12-19
### Fixed:
- Add support for releasing a semaphore to DmaClass.
  - Fixes freezes in games that use OpenGL on the Switch (primarily GameMaker ones), such as Undertale, Idol Days, Yokai Watch 1, and Record of Lodoss War: Deedlit in Wonder Labyrinth.

## 1.0.7127 - 2021-12-19
### Added:
- Implement CSDB instruction.
  - Allows Monster Rancher 1 & 2 DX to go in-game.

## 1.0.7126 - 2021-12-19
### Changed:
- Use more intense lossless compression.
  - Compresses project images as much as possible while retaining the original quality.

## 1.0.7125 - 2021-12-15
### Changed:
- Remove debug configuration and schema.

## 1.0.7124 - 2021-12-14
### Changed:
- Remove unused empty Ryujinx.Audio.Backends project.

## 1.0.7123 - 2021-12-12
### Changed:
- misc: Sync Config.json default debug config.

## 1.0.7122 - 2021-12-08
### Fixed:
- Fix SUATOM and other texture shader instructions with RZ dest.
  - No known changes in games.

## 1.0.7121 - 2021-12-08
### Changed:
- Remove usage of Mono.Posix.NETStandard accross all projects.
  - Saves ~1.5MB on releases and removes an external C library.

## 1.0.7120 - 2021-12-08
### Fixed:
- Move texture anisotropy check to SetInfo.
  - Improves performance in certain games (mainly UE4) when anisotropic filtering is not set to Auto, such as Shin Megami Tensei V.

## 1.0.7119 - 2021-12-08
### Added:
- Implement remaining shader double-precision instructions.
  - Implements remaining double instructions: DMNMX, DSET and DSETP.
  - Implements remaining double-precision operations on MUFU instruction: RCP64H and RSQ64H.
  - Fix immediate operands on all double-precision instruction.
  - World War Z uses the DSET/DSETP instruction, however it still crashes upon entering gameplay. No other known changes in games.

## 1.0.7118 - 2021-12-08
### Fixed:
- misc: Fix alsoft.ini being present on Linux releases.
  - Removes alsoft.ini from future Linux releases, as it's only required in Windows (see changelog for 1.0.6783).

## 1.0.7117 - 2021-12-08
### Added:
- Implement UHADD8 instruction.
  - Allows No More Heroes and No More Heroes 2: Desperate Struggle to boot.

## 1.0.7116 - 2021-12-05
### Fixed:
- Fix FLO.SH shader instruction with a input of 0.
  - No known changes in games.

## 1.0.7115 - 2021-12-04
### Fixed:
- kernel: Improve GetInfo readability and update to 13.0.0.

## 1.0.7114 - 2021-12-04
### Changed:
- misc: Migrate usage of RuntimeInformation to OperatingSystem.

## 1.0.7113 - 2021-11-30
### Fixed:
- Fix Amiibo hanging since .NET 6 changes.
  - Fixes a regression introduced in 1.0.7111 where scanning an Amiibo would cause the emulator to lock up.

## 1.0.7112 - 2021-11-29
### Fixed:
- Don't blow up everything if a DLC file is moved or renamed.
  - Fixes DLC manager crashing the emulator when DLC files have been moved or renamed, removing the need to delete a DLC.json file when this happens.

## 1.0.7111 - 2021-11-28
### Added:
- infra: Migrate to .NET 6.
  - Migrates projects and CI to .NET 6.
  - May slightly improve performance in some games.

## 1.0.7110 - 2021-11-28
### Fixed:
- kernel: Fix sleep timing accuracy.
  - Fixes softlocks and slow timer in Hyrule Warriors: Definitive Edition.
  - Greatly improves loading in Breath of the Wild 1.0.0.
  - Slightly improves performance in some games.

## 1.0.7109 - 2021-11-28
### Added:
- kernel: Add support for CFI.
  - No known changes in games.

## 1.0.7108 - 2021-11-24
### Added:
- account/ns: Implement 13.0.0+ service calls.
  - Animal Crossing: New Horizons 2.0.0 (and newer) no longer crashes on boot.
  - Dying Light no longer crashes on boot.

## 1.0.7107 - 2021-11-21
### Fixed:
- Better depth range detection.
  - Improves rendering in Bastion.

## 1.0.7106 - 2021-11-15
### Fixed:
- Nickname! - Init Amiibos with Profile's name!
  - Amiibo now use the name of the current user profile when the name of the owner is requested, instead of "No Name".

## 1.0.7105 - 2021-11-14
### Fixed:
- Fix shader integer from/to double conversion. 
  - Fixes the Invalid reinterpret cast from "F32" to "F64" exception that would happen on any shader using I2F or F2I instructions to convert between double and integer types.
  - Allows World War Z to boot into menus (the game is still not playable).

## 1.0.7104 - 2021-11-13
### Fixed:
- Limit Custom Anisotropic Filtering to only fully mipmapped textures.
  - Fixes graphical bugs caused by non-Auto Anisotropic Filtering, affecting games such as Astral Chain or Shin Megami Tensei V.
  - Allows changing Anisotropic Filtering while a game is running.

## 1.0.7103 - 2021-11-10 
### Added:
- Implement DrawTexture functionality.
  - Steel Assault now renders.
  - Final Fantasy VII now goes in-game.
  - Charge Kid rendering improved slightly.

## 1.0.7102 - 2021-11-10
### Fixed:
- Fix direct mouse access checkbox label.
  - Corrects the tooltip for direct mouse access.

## 1.0.7101 - 2021-11-08 
### Added:
- Support shader gl_Color, gl_SecondaryColor and gl_TexCoord built-ins.
  - Fixes black screens on games using OpenGL on the Switch, such as rRootage Reloaded and Dragon Quest III.

## 1.0.7100 - 2021-11-08
### Fixed:
- Fix bindless/global memory elimination with inverted predicates.
  - Fixes lighting issues on Disaster Report 4, and possibly other games.

## 1.0.7099 - 2021-11-08
### Fixed:
- Fix InvocationInfo on geometry shader and bindless default integer const.
  - Fixes a regression introduced in 1.0.7078. Worm Jazz is no longer missing graphics.
  - Fixes some shader compilation errors.
  - On AMD and Intel GPUs, fixes some UE4 games that showed a black screen due to a regression that broke geometry shaders.

## 1.0.7098 - 2021-11-04
### Fixed:
- Ensure syncpoints are released and event handles closed on channel close.
  - Fixes "Cannot allocate a new syncpoint!" error.
  - Fixes games that crashed with an "Out of handles!" exception, such as Legend of Mana.

## 1.0.7097 - 2021-11-03
### Fixed:
- Clamp number of mipmap levels to avoid API errors due to invalid textures.
  - Fixes character mods rendering black textures (such as the one for Mario Party Superstars). No known changes on commercial games.

## 1.0.7096 - 2021-11-01
### Fixed:
- hle: Make Ryujinx.HLE project entirely safe.
  - Followup of the changes in 1.0.7089.

## 1.0.7095 - 2021-11-01
### Fixed:
- When waiting on CPU, do not return a time out error from EventWait.
  - Fixes timeouts introduced in 1.0.7082.
  - Fixes crashes on Tokyo Mirage Sessions #FE Encore.

## 1.0.7094 - 2021-10-29
### Changed:
- ci: Disable macOS x64 build on Appveyor.
  - Reduces Appveyor build time significantly.
  - The platform will still be built on Github Actions.

## 1.0.7093 - 2021-10-28
### Added:
- Add support for fragment shader interlock.
  - Fixes flickering lights in Super Mario Party and Mario Party Superstars.

## 1.0.7092 - 2021-10-28
### Added:
- Add support for the brazilian portuguese language code. 
  - Brazilian Portuguese can now be selected in the "System Language" dropdown.

## 1.0.7091 - 2021-10-24
### Fixed:
- Kernel: Fix inverted condition on permission check of SetMemoryPermission syscall.

## 1.0.7090 - 2021-10-24
### Fixed:
- Preserve image types for shader bindless surface instructions (.D variants).
  - Make format unknown for surface atomic if bindless and not sized.

## 1.0.7089 - 2021-10-24
### Fixed:
- HLE: Improve safety. 
  - Makes timezone implementation safe. Improves various parts of the code that were previously unsafe.
  - Add an util function that handles reading an ASCII string in a safe way.

## 1.0.7088 - 2021-10-24
### Fixed:
- Kernel: Clear pages allocated with SetHeapSize. Previously, all new pages allocated by SetHeapSize were not cleared by the kernel, which could cause weird memory corruption.
  - Add support for custom fill heap and ipc value.

## 1.0.7087 - 2021-10-24
### Fixed:
- Fixup channel submit IOCTL syncpoint parameters.
  - Fixes the parameters that are passed to the "submit" function.
  - No changes expected on games.

## 1.0.7086 - 2021-10-24
### Fixed:
- misc: Fix IVirtualMemoryManager.Fill ignoring value. This is required for future kernel fixes.
  - No changes to emulator functionality.

## 1.0.7085 - 2021-10-23
### Added:
- Kernel: Add resource limit related syscalls.
  - Fix register mapping being wrong for SetResourceLimitLimitValue.
  - Used only by homebrew and system apps.

## 1.0.7084 - 2021-10-23
### Added:
- Kernel: Implement SetMemoryPermission syscall.
  - Fix KMemoryPermission not being an unsigned 32 bits type and
add the "DontCare" bit (used by shared memory, currently unused in
Ryujinx).
  - Used only by homebrew and system apps.

## 1.0.7083 - 2021-10-23
### Added:
- Kernel: Add missing address space check in SetMemoryAttribute syscall.

## 1.0.7082 - 2021-10-19
### Fixed:
- Fix race when EventWait is called and a wait is done on the CPU.
  - Fixes the "Invalid Event at index X" error being printed in some games.
  - Fixes a crash in Marvel Ultimate Alliance 3, New Pokémon Snap (on boot), Persona 5 Scramble when loading the first level, and some games that crashed while playing videos.

## 1.0.7081 - 2021-10-18
### Fixed:
- Fix shader 8-bit and 16-bit STS/STG.
  - Fixes broken interior lighting in The Witcher 3.

## 1.0.7080 - 2021-10-18
### Added:
- Add workaround for Nvidia driver 496.13 shader bug.
  - Fixes flipped upside-down games and a large variety of rendering errors caused by the new drivers.

## 1.0.7079 - 2021-10-18
### Added:
- Add an early 'TailMerge' pass.
  - No changes expected on games.

## 1.0.7078 - 2021-10-18
### Fixed:
- Add initial tessellation shader support.
  - Fixes sand not rendering in Luigi's Mansion 3.

## 1.0.7077 - 2021-10-17
### Fixed:
- Add missing U8/S8 types from shader I2I instruction.
  - Fixes a regression introduced in 1.0.7069 where in some cases an exception would be thrown when emitting code for a shader.

## 1.0.7076 - 2021-10-17
### Fixed:
- Extend bindless elimination to work with masked and shifted handles.
  - Combined with the change in 1.0.7073, makes Hades render almost correctly.
  - Improves rendering in The Witcher 3.

## 1.0.7075 - 2021-10-17
### Added:
- Implement SHF (funnel shift) shader instruction.
  - Improves rendering on Cotton/Guardian Saturn Tribute games, and potentially other games.

## 1.0.7074 - 2021-10-13
### Fixed:
- Fixes a regression introduced on version 1.0.7067 that caused some games using the foreground software keyboard applet and the Mii editor to crash.

## 1.0.7073 - 2021-10-12
### Fixed:
- Fixes an issue of Vulkan (from the guest) draw methods by forcing the state to be dirty when the indexed draw registers are written to.
  - Only affects games using the Vulkan API as other APIs do not use those registers.

## 1.0.7072 - 2021-10-12
### Fixed:
- Enqueue frame before signalling the frame is ready.
  - Fixes performance lowering after some loading transitions in Link's Awakening and Xenoblade DE.

## 1.0.7071 - 2021-10-12
### Changed:
- Don't force scaling on 2D copy sources since it only needs to scale if the texture already exists and was scaled by rendering or something else. 
  - This will also avoid the destination being scaled if the source wasn't. The copy can handle mismatching scales just fine.
  - This prevents scaling artifacts in GMS games, and maybe others (not Super Mario Maker 2, that has another issue).

## 1.0.7070 - 2021-10-12
### Added:
- Added Vp8 codec support.
  - Fixes videos in Diablo II, TY The Tasmanian Tiger and probably more games.

## 1.0.7069 - 2021-10-12
### Changed:
- Rewrite shader decoding stage.
  - Changes the way how shader instructions are decoded by using a separate struct per instruction variant. This may be a bit wasteful, but we beleive it's the best way to avoid some errors, and also to avoid special handling on the instruction implementation.
  - Now all the shader instructions are on the table (not all of them are actually implemented, of course), this should facilitate future work when we need to actually implement those instructions.
  - Fixes inexistent fields in one of the double instructions.
  - Fixes SAT using the FTZ bit in one of the half instruction.
  - Fixes wrong bit in TLD.B AOFFI.
    - Fixes some rendering in Jump Force and probably other games.

## 1.0.7068 - 2021-10-12
### Added:
- Implemented GetConfig of spl service.
  - Fixes startup crash in some homebrews.

## 1.0.7067 - 2021-10-12
### Changed:
- Implemented the inline software keyboard without input pop up dialog in the GUI since a way to display the text is already provided by the games.
  - Supports non-ASCII text, selection, copy and paste, overwrite mode, toggling input (on and off so keyboard players can input text correctly),  the new Calc format used by newer games.
  - Fixes some software keyboard issues in Monster Hunter games and more.

## 1.0.7066 - 2021-10-08
### Changed:
- Optimize the JIT linear scan register allocator.
  - The speed of PPTC compilation is greatly improved, in some cases taking half of the time compared to the previous version.
  - First run or runs with PPTC disabled have also been improved, now taking less time to reach the peak performance.

## 1.0.7065 - 2021-10-07
### Fixed:
- Implement the VIC X8B8G8R8 output pixel format.
  - Fixes missing videos (black screen) on Metroid Dread title screen, menus, new ability guides, area change loading screens and more.

## 1.0.7064 - 2021-10-07
### Fixed:
- Reregister flush actions when taking a buffer's modified range list.
  - Fixes a regression introduced in 1.0.7061, where buffer flush would not happen for data written before buffers were joined.

## 1.0.7063 - 2021-10-05
### Changed:
- Enable branch tightening when PPTC is enabled.
  - Slightly better JIT code generation with PPTC enabled.
  - PPTC cache size was reduced by a few KB as a result.

## 1.0.7062 - 2021-10-05
### Fixed:
- Fixes wrong name size on DisplayInfo structure.
  - Fixes a regression introduced on version 1.0.7041 that caused Dragon Ball Xenoverse 2, and maybe other games to crash on boot.

## 1.0.7061 - 2021-10-04
### Changed:
- Reduces cost for range list creation and inheritance.
  - Fixes potential performance regression introduced on version 1.0.7044.

## 1.0.7060 - 2021-10-04
### Fixed:
- Allow textures to be used without having a sampler pool set.
  - Improves rendering on Cotton Guardian Force Saturn Tribute.

## 1.0.7059 - 2021-10-04
### Fixed:
- Fixes a bug introduced on version 1.0.7052 that could cause a memory leak and eventually a crash playing H264 videos.

## 1.0.7058 - 2021-09-28
### Added:
- Added the ability to signal a write as "precise" on the tracking, which signals a special handler (if present) which can be used to avoid unnecessary flush actions, or maybe even more. For buffers, precise writes specifically do not flush, and instead punch a hole in the modified range list to indicate that the data on GPU has been replaced.
  - Fixed regressions from a previous change (in Mario + Rabbids Kingdom Battle, Rune Factory 4 and more).

## 1.0.7057 - 2021-09-28
### Fixed:
- Force copy when auto-deleting a texture with dependencies.
  - Fixes broken lighting caused by pausing in SMO's Metro Kingdom. May fix some other infrequent issues.

## 1.0.7056 - 2021-09-28
### Fixed:
- Only make render target 2D textures layered if needed.
  - Fixed The Legend of Heroes: Zero no Kiseki which is now playable.

## 1.0.7055 - 2021-09-28
### Added:
- Added a set of optimizations to the HybridAllocator which increases the throughput of LCQ and usually shaves a couple of seconds from boot time.

## 1.0.7054 - 2021-09-28
### Fixed:
- Use normal memory store path for DC ZVA as an optimized way to clear memory in homebrew applications.

## 1.0.7053 - 2021-09-28
### Added:
- Implemented/Stubbed some clkrst service calls which are needed by some homebrew.

## 1.0.7052 - 2021-09-28
### Fixed:
- Use separate contexts per channel and decode frames in DTS order.
  - Decoding multiple videos at once no longer causes image corruption.
  - As a result of the hack removal, H264 video playback should be smoother now, without duplicate frames (please note that the game may still decide to duplicate frames or not present anything if the decoding is too slow, YMMV).
  - Some minor issues like a few games flashing a green frame when the video starts have also been fixed.
  - Add missing field_pic_order_in_frame_present_flag flag to the stream PPS. Fixes decoding errors on Layton's Mystery Journey, but the video is still not rendered properly due to VIC Issues.
  - Add new Trim method on NVDEC's SurfaceCache to allow cached frames to be freed. It is called every time a context is destroyed. Cache access now uses a lock to make it thread safe, as Trim may be called from outside the NVDEC thread.
    - Fixed some videos in Hatsune Miku: Project DIVA Mega Mix and No More Heroes 3.

## 1.0.7051 - 2021-09-28
### Fixed:
- Fixed PTC count table relocation patching introduced in a previous change where by 2 different count table entry addresses were used for LCQ functions.

## 1.0.7050 - 2021-09-28
### Added:
- Stubbed some irs service calls which are needed to get some games playable or bootable.
  - Night Vision and Spy Alarm are now bootable (but still unplayable due to the lack of the IR data).

## 1.0.7049 - 2021-09-28
### Fixed:
- Fixed an issue where scales might not be properly updated on games that uses compute.
  - Fixed resolution scale issues on Ni no Kuni 2.

## 1.0.7048 - 2021-09-28
### Fixed:
- Updated the game compatibility infos in README file.

## 1.0.7047 - 2021-09-19
### Added:
- Adds a method to PhysicalMemory that attempts to write all cached resources directly, so that memory tracking can be avoided. The goal of this is both to avoid flushing buffer data, and to avoid raising the sequence number when data is written, which causes buffer and texture handles to be re-checked.
  - Improves performance on Xenoblade 2 and DE, which were flushing buffer data on the GPU thread when trying to write compute data.
  - May improve performance in other games that write SSBOs from compute, and update data in the same/nearby pages often.

## 1.0.7046 - 2021-09-19
### Added:
- Implements an augmented interval tree based off of the existing TreeDictionary and uses it for the MultiRangeList. This greatly speeds up texture overlap checks, as they can't use the non-overlapping fast path that buffers and tracking handles can use. Like the tree dictionary, it is based on a red-black tree and is self balancing.
  - Speed up texture/view creation and notifying textures that they have been unmapped, which might reduce stuttering in unreal engine games.

## 1.0.7045 - 2021-09-19
### Added:
- Uses new subgroup extension (that AFAIK were introduced for SPIR-V) if the old ARB_shader_ballot extension is not supported. This is required for Vulkan. Additionally, this benefits Intel on OpenGL as they don't support the ARB_shader_ballot extension on the proprietary driver for some reason, but does support the new extensions.
  - Astral Chain and probably some other games works on Intel OpenGL now.

## 1.0.7044 - 2021-09-19
### Added:
- Changes the RangeList to cache the Address and EndAddress within the list itself rather than accessing them from the object's properties.
  - Greatly improves performance in Super Mario Odyssey (~1.25x), Xenoblade (required some WIP code for now) and most other GPU limited games.
  - Improvement will generally depend on how many buffers the game binds and how many draws it does.

## 1.0.7043 - 2021-09-19
### Fixed:
- Set texture/image bindings in place rather than allocating and passing an array.

## 1.0.7042 - 2021-09-19
### Fixed:
- Amadeus: Fixes regression from 1.7040 on ListAudioDeviceName.

## 1.0.7041 - 2021-09-19
### Fixed:
- Unified values and accurated implementation of resolutions in vi service.
  - am calls GetDefaultDisplayResolution / GetDefaultDisplayResolutionChangeEvent have more informations on what the service does.
  - vi:u/vi:m/vi:s GetDisplayService are now accurate.
    - IApplicationDisplay GetRelayService, GetSystemDisplayService, GetManagerDisplayService, GetIndirectDisplayTransactionService, ListDisplays, OpenDisplay, OpenDefaultDisplay, CloseDisplay, GetDisplayResolution are now properly implemented.
  - Some other calls are cleaned or have extra checks accordingly to RE.
- Additionnaly, IFriendService have some wrong aligned things, and `pm:info` service placeholder was missing. 

## 1.0.7040 - 2021-09-19
### Added:
- Amadeus: Implements all the changes made with REV10 (audio service) on 13.0.0.

## 1.0.7039 - 2021-09-18
### Fixed:
- Pause/Resume entry in Action menu now is properly disabled after switching to fullscreen mode.
- An issue with the Pause changes was fixed that caused Ryujinx to not be properly close.

## 1.0.7038 - 2021-09-15
### Fixed:
- Fixes a regression introduced in 1.0.7034, when you try to extract data from games dump.

## 1.0.7037 - 2021-09-14
### Fixed:
- FPS monitor now shows instantaneous FPS rather than any form of weighted average.
- Frametime has been added as a metric with a 2 decimal place precision factor.
- All performance metrics now update every 750ms rather than 1000ms.

## 1.0.7036 - 2021-09-14
### Fixed:
- Add Linux Unicorn (for Tests) patch and description.

## 1.0.7035 - 2021-09-14
### Fixed:
- HOS project cleanup.

## 1.0.7034 - 2021-09-14
### Fixed:
- Replace FileChooserDialog with FileChooserNative.
  - Fixes a crash when you add a drive as folder.

## 1.0.7033 - 2021-09-13
### Fixed:
- Refactor PtcInfo.
  - Reduces the coupling of PtcInfo and the backend by moving relocation tracking to the backend. RelocEntrys remains as RelocEntrys through out the pipeline until it actually needs to be written to the PTC streams. Keeping this representation makes inspecting and manipulating relocations after compilations less painful.

## 1.0.7032 - 2021-09-11
### Fixed:
- Account for negative strides on DMA copy.
  - Math.Abs is used on the stride to calculate the size, to ensure it is positive.
  - If stride is negative, the base offset is adjusted to the real start offset of the copy.
- Changed the flush call on InlineToMemory to use the GPU memory manager rather than the physical one, to account for non-contiguous memory.
  - Idol Days no longer crashes when trying to open the log or load/save the game, although it does have other issues there that don't seem to be caused by this change.

## 1.0.7031 - 2021-09-11
### Added:
- Implements GetVaRegions in nv service.
  - Fixes a crash on Quake which can progress further, now it crashes due to Sockets issues.

## 1.0.7030 - 2021-09-11
### Fixed:
- Fixes ICommonStateGetter GetDefaultDisplayResolution returned resolution while using Docked Mode.
  - Fixes Tsukihime -A piece of blue glass moon- rendering and probably some other games.

## 1.0.7029 - 2021-09-11
### Added:
- Added "Pause Emulation" option which could be found at menu "Actions > Pause Emulation" or using F5 hotkey.

## 1.0.7028 - 2021-09-11
### Fixed:
- Lift textures in the AutoDeleteCache for all modifications.
  - Fixes lighting breaking when switching levels in Tony Hawk Pro Skater 1+2 and potentially some more UE4 games.

## 1.0.7027 - 2021-09-11
### Fixed:
- Fixes single quote key incorrectly mapped in our GTK3 code.

## 1.0.7026 - 2021-09-11
### Fixed:
- Fixes time played staying at 0 second when "Stop Emulation" is pressed.

## 1.0.7025 - 2021-09-11
### Fixed:
- Remove error dialog when files encountered weren't of a valid type.

## 1.0.7024 - 2021-09-02
### Fixed:
- Fixes shaders using the TXQ instruction failing to compile if more than 2 dimensions are being read.
  - Fixes some (but not all) lighting issues on Tony Hawk's Pro Skater 1 + 2, and other UE4 games.

## 1.0.7023 - 2021-08-31
### Added:
- Implements support for the shader image atomic instructions.
  - Fixes object interaction not animating on Yoshi Crafted World in some levels.
  - Fixes missing lighting on several UE4 games, such as Bravely Default 2, Tony Hawk's Pro Skater 1 + 2, No More Heroes 3, Densha de Go!! and more.
  - Fixes missing facial animations on several UE4 games, such as Bravely Default 2 and Trials of Mana.

## 1.0.7022 - 2021-08-30
### Fixed:
- Fixes shader shuffle up instruction, when the source thread ID is out of range.
  - Fixes vertex explosions on Marvel Ultimate Alliance 3.

## 1.0.7021 - 2021-08-29
### Fixed:
- Improves handling of multi-draw with indirect count on HLE macros, for cases where the start draw is non-zero.
  - No visible changes expected, as no game is known to hit this case so far.

## 1.0.7020 - 2021-08-29
### Fixed:
- Fixes a bug that would cause textures that do not overlap, but is assumed to overlap because gaps on the memory region where the data is located is not taken into account, to be removed from the cache, causing data loss.
  - Fixes "white screen" issue on several Unreal Engine 4 games, including Yoshi Crafted World, Disaster Report 4, No More Heroes 3, JUMP FORCE Deluxe Edition and more.
  - Some instances of glowing objects were also fixed.
  - Note that this does not fix all texture issues with those games, but they are greatly improved now.

## 1.0.7019 - 2021-08-29
### Fixed:
- Fixes a case where threads would not wait until the GPU written data is flushed if more than one thread was trying to access it at the same time.
  - Fixes a regression introduced on version 1.0.7016 that caused Catherine Full Body to crash randomly with guest memory corruption.

## 1.0.7018 - 2021-08-27
### Changed:
- Avoid redundant texture scale updates.
  - Minor performance improvements on some games, most notably Xenoblade Chronicles: Definitive Edition.

## 1.0.7017 - 2021-08-26
### Added:
- Added support for attribute indexing, required by Donkey Kong Country Tropical Freeze, and a few other games.
  - This improves the rendering on some Donkey Kong Country Tropical Freeze levels.

## 1.0.7016 - 2021-08-26
### Added:
- The Graphic Abstraction Layer is now multithreaded.
  - Allows more finer controls over vendor drivers.
    - Allows to disable NVIDIA threaded optimization and remove stuttering related to it.
  - Allows multithreaded shader compilation at runtime and reduce stuttering when multiple shaders can be build at the same time.
  - This can be enabled or disabled via an option in the settings called "Backend Threading". The default option is "Auto", which always means on right now, but could change for some vendors or backends.
  - Consult the [pull request](https://github.com/Ryujinx/Ryujinx/pull/2501) for more details.

## 1.0.7015 - 2021-08-26
### Added:
- Implement MSR instruction for A32.
  - Pocket Rumble is now playable.

## 1.0.7014 - 2021-08-26
### Added:
- Added support for HLE macros allowing to improve macro efficiency.
  - For now, the only HLE macro function implemented is MultiDrawElementsIndirectCount, used by Monster Hunter Rise.

## 1.0.7013 - 2021-08-26
### Fixed:
- Remove missing unicorn files included in the Tests project.
  - Fixes build warning.

## 1.0.7012 - 2021-08-26
### Fixed:
- Updates to the 0.13.3 bugfix release of LibHac and removes the workaround introduced in PR #2576.
  - Fixes regression: SD card saves will now be placed in /Nintendo/save instead of /save/Nintendo.

## 1.0.7011 - 2021-08-26
### Changed:
- Added fallbacks for all Audio backends.
  - SDL2 is now the default audio backend, then OpenAL, then SoundIO. 

## 1.0.7010 - 2021-08-26
### Fixed:
- Swap BGR565 components by changing the format.
  - Fixes regression on some homebrew using a BGR565 framebuffer that stopped rendering.

## 1.0.7009 - 2021-08-26
### Fixed:
- Update to Ryujinx.SDL2-CS 2.0.17 (Fix runtime issues on Gentoo)

## 1.0.7008 - 2021-08-20
### Fixed:
- Adds a workaround for a Libhac issue where an exception is thrown when trying to delete an inexistent folder recursively.

## 1.0.7007 - 2021-08-20
### Fixed:
- Fixes spelling on some UI dialogs.

## 1.0.7006 - 2021-08-20
### Fixed:
- Allows swapping R and B components on BGR565 and BGRA5551 texture formats.
  - Fixes swapped red/blue issue on Pokkén Tournament DX.
  - Fixes swapped red/blue issue on Super Smash Bros Ultimate, on the stages with large monitor screens, such as Pokémon Stadium and the Boxing Ring.

## 1.0.7005 - 2021-08-20
### Fixed:
- Changes disabled vertex attribute value to (0, 0, 0, 1).
  - Fixes a regression in Super Mario Odyssey that caused some plants in the Wooded Kingdom to render black.

## 1.0.7004 - 2021-08-20
### Changed:
- Removes overlapping textures from the texture cache, if the overlapping texture is not view compatible with the existing one, and its data has been modified.
  - Greatly reduces memory usage in Xenoblade Chronicles: Definitive Edition and Xenoblade Chronicles 2, in areas with high usage (like Gormott).
  - Fixes crashes and performance issues caused by the system running out of memory.

## 1.0.7003 - 2021-08-20
### Fixed:
- Fixes errors from reading the SD card when encryption keys have changed.
  - This caused an error when launching Super Smash Bros. Ultimate with an old SD card save directory.

## 1.0.7002 - 2021-08-20
### Fixed:
- Fixes wrong base level calculation when copying data to slices of 3D textures.
  - Fixes 3D texture data not being properly updated in some rare cases.
  - The bug was observed on Super Mario Odyssey. Other games using 3D textures might be affected too.

## 1.0.7001 - 2021-08-20
### Fixed:
- Fixes an assert that was happening on debug builds since version 1.0.7000, due to an optimization creating a constant operand with the wrong type.
  - Should not have any visible effect on games as the bug did not cause wrong code generation.

## 1.0.7000 - 2021-08-17
### Changed:
- Optimizes JIT memory allocations by using an arena allocator, along with other optimizations.
  - Greatly improves PPTC compilation speeds, reducing the total duration by around 20%-60% depending on the game.
  - Lowers memory usage when rebuilding PPTC.
  - Reduces stutters and time taken to reach peak performance with PPTC disabled and on the first run (before PPTC is built).
  - Fixes a bug that could cause incorrect code to be generated in some rare cases, where a shift value was overwritten with an incorrect value.

## 1.0.6999 - 2021-08-17
### Fixed:
- Fixes a crash that could happen when mounting save data if the keys or SD seed changed.

## 1.0.6998 - 2021-08-17
### Fixed:
- Allows transform feedback data to be flushed when accessed from CPU.
  - Fixes some vertex explosions on SNK Heroines: Tag Team Frenzy.

## 1.0.6997 - 2021-08-12
### Changed:
- Updates the LibHac dependency to version 0.13.1. This improves the accuracy of the emulator file system implementation, and solve some file system and save related issues on games. See below for a more detailed list of changes.
  - Refactor `FsSrv` to match the official refactoring done in FS.
  - Change how the `Horizon` and `HorizonClient` classes are handled. Each client created represents a different process with its own process ID and client state.
  - Add FS access control to handle permissions for FS service method calls.
  - Add FS program registry to keep track of the program ID, location and permissions of each process.
  - Add FS program index map info manager to track the program IDs and indexes of multi-application programs.
  - Add all FS IPC interfaces.
  - Rewrite `Fs.Fsa` code to be more accurate.
  - Rewrite a lot of `FsSrv` code to be more accurate.
  - Extend directory save data to store `SaveDataExtraData`
  - Extend directory save data to lock the save directory to allow only one accessor at a time.
  - Improve waiting and retrying when encountering access issues in `LocalFileSystem` and `DirectorySaveDataFileSystem`.
  - More `IFileSystemProxy` methods should work now.
  - Probably a bunch more stuff.

## 1.0.6996 - 2021-08-12
### Changed
- Improves error message when the prod.keys file is present, but the keys are outdated.
  - Now the "Ryujinx was unable to parse the provided firmware. This is usually caused by outdated keys." message is presented if the keys are outdated when installing a new firmware.

## 1.0.6995 - 2021-08-12
### Fixed
- Fixes a regression that could cause the same compute shader to be compiled over and over again when shader cache was enabled, causing a large performance drop in some games.
  - Fixes performance regression in Hyrule Warriors: Ages of Calamity, and probably other games that uses compute shaders.

## 1.0.6994 - 2021-08-11
### Fixed
- Reverts changes from version 1.0.6987.
  - Fixes regression on The Legend of Zelda: Breath of the Wild (flickering trees) and Monster Hunter Stories 2: Wings of Ruin (invisible huts), probably more.

## 1.0.6993 - 2021-08-11
### Fixed
- Initialize render scales to 1 on the OpenGL backend.
  - Fixes a regression introduced on 1.0.6989 where some games would have a solid colour instead of the correct texture due to the scale value being 0.

## 1.0.6992 - 2021-08-11
### Fixed
- Unify GpuAccessorBase and TextureDescriptorCapableGpuAccessor.
  - Fixes regression introduced in 1.0.6990 that was causing shader TDR.

## 1.0.6991 - 2021-08-11
### Fixed
- Workaround for cubemap view data upload bug on Intel.
  - Fixes eyes rendering of Hatsune Miku.

## 1.0.6990 - 2021-08-11
### Fixed
- Fixes another bug on Intel where gl_FrontFacing returns incorrect values (it seems to be flipped?), the solution here is casting the bool to float and then bitcasting to integer and checking if its non-zero.
  - Fixes rendering of mario mustache on Super Mario Odyssey on Intel (affects both Vulkan and OpenGL).
- Added 2 new functions to the IGpuAccessor interface, used to check if the host has the vector indexing bug (present on AMD) and the front facing bug (present on Intel).
- LDC now uses vector indexing of the form data[offset >> 2][offset & 3] on NVIDIA and Intel, which produces better codegen (and makes shaders easier to read).
- Functions that just returns a host capability on GpuAcessor and CachedGpuAccessor were moved to a common base class to avoid duplication and bugs. In fact, one of them (the one to check the texture shadow LOD capability) was missing from the CachedGpuAccessor, which likely means those shaders were broken on shader cache rebuild on the vendors/drivers that does not support the extension (as the default interface implementation returns true). Now this is fixed.

## 1.0.6989 - 2021-08-11
### Changed
- Use "Undesired" scale mode for certain textures rather than blacklisting.
  - Games that reuse depth stencil between a lot of unrelated draws to textures of different sizes will no longer blacklist from scaling forever. (Bayonetta 2)
  - Textures that are detected as being atlas-like or dof-like will not be locked out of scaling forever - if a depth stencil target is bound when drawing, they can gain res scale. This might result in more 3D UI elements seeing resolution scale. (Xenoblade DE menus, though they're still heavily antialiased)
  - Some other games that randomly blacklist to 1x, or don't scale at all may now work.
  - The approach for blur/dof texture detection has been updated to take into account width alignment, as it can greatly alter the aspect ratio. This fixes small textures failing to detect, which would have cascaded across mipmap texture views and forced textures to scale.
  - Render target scale is now only sent to the backend when its value has changed, rather than each time the scales are evaluated.
  - Scissor and Viewport are only recalculated when the value changes too.

## 1.0.6988 - 2021-08-11
### Fixed
- Make sure attributes used on subsequent shader stages are initialized.
  - Fixes Shadows not working on Zelda Link's awakening (Intel and AMD).
  - Fixes Hatsune Miku eyes being black (Intel and AMD).
  - Fixes Shader failing to compile on Yo-kai Watch 4 (all vendors, no visible effect though?).
  - Probably more...

## 1.0.6987 - 2021-08-11
### Changed
- Improving the speed of vertex buffer updates in some specific cases, where the vertex buffer size is very large. This calculates the vertex buffer size from the max index on the index buffer when the game provided size is too large (above a given threshold), and when the index buffer is small enough.
  - This improves the speed of Super Mario Galaxy, however it appears that this game had a performance regression after range tracking, so the speed seems mostly back to what it was before that. The menu transition however is faster than what it was even before range tracking.

## 1.0.6986 - 2021-08-11
### Fixed
- Do not dirty memory tracking region handles if they are partially unmapped.
  - Fixes crash when loading a save on Dragon Quest XI S.

## 1.0.6985 - 2021-08-11
### Changed
- Replace BGRA and scale uniforms with a uniform block (required for Vulkan).

## 1.0.6984 - 2021-08-11
### Changed
- Improves ServiceNotImplementedException by removing the need to pass in whether the command is a Tipc command or a Hipc command to the exception constructor.

## 1.0.6983 - 2021-08-11
### Added
- Use a new approach for shader BRX targets:
  - Fixes several graphical glitches on Hatsune Miku Project DIVA MEGA 39's.
  - Fixes Bowwow being a white glowing ball on Zelda's Link Awakening.
  - Fixes reflection bug on Cadence of Hyrule.
  - And more...

## 1.0.6982 - 2021-08-04
### Added
- Implement (non-HD) vibrations support:
  - Implement vibration calls of hid service accurately to reverse engineering.
  - You can enable/disable rumble in the controller settings window.
  - HD rumble values are converted to non-HD vibration values, you can choose the multipliers for rumble in the controller settings window.
- Tested working controller are DualSense (PS5), Xbox One, Xbox 360, ProController but working on probably more controllers. Users reports rumble doesn't work on real JoyCons, this will be fixed later if confirmed.

## 1.0.6981 - 2021-08-04
### Fixed:
- Fixes a regression introduced in #2411:
  - Alt key no longer focuses the menu bar. That functionality wasn't really relevant to the original intent of #2411, and the main purpose of the PR remains usable. Focus on Alt is something will might fix later.
  - This reworks the entire flow of how the "Show UI" hotkey works. Note that it is specifically a "Show UI" hotkey, and hiding the UI still has to be done via the Actions menu, as we don't want users to trigger it by accident:
  - The key is now configurable.
  - The key now defaults to F4. Several annoyances was found with Alt, as it's part of the language-switching combination and also getting in the way of taking a (regular, non-Ryujinx) screenshot. Something that's not commonly used made more sense. Of course, due to the previous point above, users are welcome to switch it back to Alt if they are so inclined.
  - Fixing a problem with the implementation of the KeyboardHotkeyState enum which would cause it to break were we to add any more hotkeys.

## 1.0.6980 - 2021-08-04
### Fixes:
- XInput devices provides axis data with square ranges (ie +-32767). Moving the sticks to diagonal ends means that it will have the max range values for both axes. This causes fast motion of player characters in games that do not clamp their input.
  - This fixes it by clamping the input to a circle. Fixes The Legend of Zelda: Skyward Sword HD when Link sprinting without using up stamina when the controller sticks are at diagonals.

## 1.0.6979 - 2021-08-04
### Fixes:
- Makes more copies respect non-contiguous GPU virtual memory regions, instead of assuming it is contiguous. After this, the main thing missing will be support for non-contiguous buffers, which will be more complicated, and will be done on a separate PR.
- This also fixes a bug that noticed on I2M, where the copy would be incorrect for block linear textures, if destination X was not a multiple of 16. This was fixed by aligning the start of the vector copy, which should start and end of a multiple of 16. We are not aware of any games that uses it with a X value that is not a multiple of 16 though (it is usually 0), so maybe nothing was affected by this bug.

## 1.0.6978 - 2021-08-04
### Added:
- Improving reporting for cheats and updating the cheat instructions to match Atmosphere's implementation. Those are:
  - A warning is now issued when the cheat tries to write to code region instead of requiring log analysis in debug mode.
  - The cheat names are now printed in the log for better error detection and support.
  - Implemented new addressing modes Alias and Aslr.
  - Implemented else instruction for conditionals.
- Also, with "PPTC with ExeFS Patching" merged, it is now safe to enable cheats to write to code regions (with the aforementioned warning). This is a preparation for the upcoming full support, but does not mean that all cheats will work (some of them may start working).

## 1.0.6977 - 2021-08-04
### Fixed:
- Fixes some audio related issues that caused the emulator to hang or crash at exit, by making audio backend disposal thread safe.
  - Fixes deadlock (causing the emulator to not respond) at exit with the OpenAL backend.
  - Fixes crash at exit with the SDL2 backend due to a double free.
  - Fixes a crash at exit (only when the emulator window was closed) caused by a NRE on window disposal.

## 1.0.6976 - 2021-07-24
### Added:
- Implement an option to hide status and menu bar
  - The option can be found in the Actions menu. You can press alt to make them appears again.

## 1.0.6975 - 2021-07-24
### Fixed
- Fixes a bug where the right JoyCon is not retrieved from Cemuhook and that the right JoyCon motion shared memory is cleared after update.
  - This should allow right JoyCon to work in The Legend of Zelda: Skyward Sword HD.

## 1.0.6974 - 2021-07-19
### Changed:
- Further optimizes texture and buffer flush, by reducing the amount of data copies required.
  - Texture layout conversion methods can now write to guest memory directly, in some cases.
  - Methods to get data from GPU now returns the span of the range if a persistent buffer is being used, instead of allocating and doing a copy.
  - Improves the performance on The Legend of Zelda: Skyward Sword, Pokémon Sword/Shield, and likely other games that does texture flushes every frame.

## 1.0.6973 - 2021-07-18
### Changed:
- Fixes a performance regression introduced on version 1.0.6970, by switching to the old flush method on affected drivers.
  - Only Linux AMD drivers and the Intel Windows and Linux drivers are affected, NVIDIA is not affected at all.
  - For the affected drivers, The Legend of Zelda: Skyward Sword HD and the other affected games are as fast as they were before.

## 1.0.6972 - 2021-07-18
### Changed:
- Improves drastically the code generation of the audren's DSP.
  - This may reduce CPU usage on the audio processing side and result in a better CPU time allocation.

## 1.0.6971 - 2021-07-18
### Changed:
- Improves shader tools command line by adding support for target language and API.
  - No direct user changes.

## 1.0.6970 - 2021-07-16
### Changed:
- Improves performance of buffer and texture flushes by using a different approach.
  - Greatly improves performance of The Legend of Zelda: Skyward Sword HD.
  - Pokémon Sword/Shield is also improved, however it is still slower than the LDN 2.3 build.
  - Xenoblade Chronicles 2 is sligthly improved.
  - Any other game that does a lot of flushes per frame should be faster aswell.

## 1.0.6969 - 2021-07-14
### Fixed:
- Fixes a bug where data on textures copied using the DMA engine could be lost.
  - Fixes texture corruption (usually visible as black portraits or garbled sprites) on Legend of Mana. Other games might be affected too.

## 1.0.6968 - 2021-07-14
### Fixed:
- Allows draws and compute dispatch without a texture pool and sampler pool being set.
  - Fixes regression on Tales of Vesperia, where the game would crash at boot.
  - An error will be logged if the game attempts to draw with texture or image access without having the pools set.

## 1.0.6967 - 2021-07-14
### Fixed:
- Fixes a bug where the transfer memory handle was not being closed on nvservices, resulting in a handle leak and failure to create a transfer memory at the same region on the guest.

## 1.0.6966 - 2021-07-13
### Changed:
- Revert LibHac update
  - There have been multiple reports of save being destroyed. The issue is being investigated and the update will be rolled again once fixed.

## 1.0.6965 - 2021-07-13
### Fixed:
- Fixes build error of the headless project caused by changes on version 1.0.6964.

## 1.0.6964 - 2021-07-13
### Changed:
- Updates the LibHac dependency to version 0.13.1. This improves the accuracy of the emulator file system implementation, and solve some file system and save related issues on games. See below for a more detailed list of changes.
  - Refactor `FsSrv` to match the official refactoring done in FS.
  - Change how the `Horizon` and `HorizonClient` classes are handled. Each client created represents a different process with its own process ID and client state.
  - Add FS access control to handle permissions for FS service method calls.
  - Add FS program registry to keep track of the program ID, location and permissions of each process.
  - Add FS program index map info manager to track the program IDs and indexes of multi-application programs.
  - Add all FS IPC interfaces.
  - Rewrite `Fs.Fsa` code to be more accurate.
  - Rewrite a lot of `FsSrv` code to be more accurate.
  - Extend directory save data to store `SaveDataExtraData`
  - Extend directory save data to lock the save directory to allow only one accessor at a time.
  - Improve waiting and retrying when encountering access issues in `LocalFileSystem` and `DirectorySaveDataFileSystem`.
  - More `IFileSystemProxy` methods should work now.
  - Probably a bunch more stuff.

## 1.0.6963 - 2021-07-12
### Changed:
- Optimizes the GPU Inline-to-Memory engine transfer operations.
  - Might reduce stutters and improve performance a little on games using the OpenGL API on the Switch.

## 1.0.6962 - 2021-07-12
### Fixed:
- Fixes a regression introduced on version 1.0.6957 that caused shaders using rectangle textures to fail to build in some cases.
  - The Touryst now renders properly once again.

## 1.0.6961 - 2021-07-11
### Changed:
- Refactor GPU 3D engine to more closely match the hardware, in addition to fixing bugs.
  - Now all the 3D engine state is per-channel, rather than shared. This completes the work started with the initial GPU channel support.
  - New state modification tracking and host state update method, cleaner and more efficient than the old one.
  - Optimized `DeviceState` register read and write functions.
  - Proper channel state initialization using the same values as the official OS, instead of guessed values.
  - Fixes a bug where the host state was not being updated on changes to the `YNegate` register.
    - Fixes upside down rendering on Cat Girl Without Salad: Amuse Bouche, Dragon Quest Builders, 20XX, Asterix & Obelix XXL2, BLADE ARCUS Rebellion from Shining, and many more.
    - Fixes black screen on Game Tengoku CruisinMix Special (happens when you start a new game). The title can now be considered playable with minor transparency issues.
  - Implement missing `PrimitiveTypeOverrideEnable` register (thanks to ByLaws for testing).
    - Fixes Turok 2 menus rendering.

## 1.0.6960 - 2021-07-11
### Fixed:
- Fixes a bug on the kernel virtual memory allocation function, where an address outside of the requested range could be returned.
  - Fixes crashes on Disaster Report 4, Garfield Kart Furious Racing, and likely more games that crashes/aborts early in the boot process.

## 1.0.6959 - 2021-07-10
### Added:
- Implements CreateApplicationAndRequestToStart of am service.
  - Allow games to restart by themselves if needed. You can now change the Super Smash Bros. Ultimate language in game (Note: Restart doesn't work with OpenAL audio backend due to another issue).

## 1.0.6958 - 2021-07-10
### Fixed:
- Fixes some misc bugs in writable region write-back.
  - No changes expected on games.

## 1.0.6957 - 2021-07-08
### Fixed:
- Fixes resolution scaling when `textureSize` is used with a scaled texture on a compute or pixel shader.
  - Fixes glitches caused by resolution scaling on Monster Hunter Stories 2: Wings of Ruin (visible in battles and a few other places), Monster Hunter Rise (character selection screen on the demo, and a few other places on the full game), and likely more games.
  - Note: Monster Hunter Rise is still not properly scaled in-game, using a resolution mod is still recommended for the best results.

## 1.0.6956 - 2021-07-07
### Fixed:
- Fixes a regression introduced on version 1.0.6894 (POWER update) that caused some games to crash with a invalid memory region exception.
  - Wonder Boy: The Dragon's Trap, FINAL FANTASY X/X-2 HD Remaster and more are once again playable.

## 1.0.6955 - 2021-07-07
### Changed:
- Refactored GPU 2D, DMA, I2M and Compute engines emulation code to more closely match real hardware, with state structures now being auto-generated from official headers.
  - No changes expected on games.

## 1.0.6954 - 2021-07-06
### Added:
- A new front-end has been added to Ryujinx: Ryujinx.Headless.SDL2.
  - This is a minimalist variant of the emulator without a GUI that can be started and configured via command line.
  - **This is available on a separated release zip.** (see **ryujinx-headless-sdl2-{version}** variants on Appveyor)
  - **This doesn't have any updater.**
  - For more information on the options available run it with ``--help``.

## 1.0.6953 - 2021-07-06
### Added:
- Allows the target language and API to be passed to the translator. Will be used by the Vulkan and SPIR-V backend in the future.

## 1.0.6952 - 2021-07-06
### Added:
- Adds a portable screenshot folder to save images when portable mode is enabled. Also adds a few error checks.

## 1.0.6951 - 2021-07-06
### Fixed:
- Fixes an issue in GetShrinkedGamepadName which crash the controller window if the controller name is equal to the limited length.

## 1.0.6950 - 2021-07-06
### Fixed:
- Fixes nifm service where IsDynamicDnsEnabled isn't supported on Linux.

## 1.0.6949 - 2021-07-06
### Fixed:
- Fixes some inconsistencies introduced in aoc service (1.0.6942).
  - Fixes booting issues of Fire Emblem Three House, Super Robot Wars, Diablo 3 and more games.

## 1.0.6948 - 2021-07-06
### Fixed:
- Start a game with -f argument doesn't tick "Start Games in Fullscreen Mode" anymore.

## 1.0.6947 - 2021-07-06
### Added:
- Implement 12.0.0 hwopus service calls InitializeEx and GetWorkBufferSizeEx.
  - Games built with 12.0.0+ SDK and using hwopus service are now bootable/playable.

## 1.0.6946 - 2021-07-03
### Fixed:
- Honour copy dependencies when switching render target.
  - Fixes UI not being rendered on the Mii Editor (only AMD and Intel Windows drivers are affected).
  - Fixes dialog boxes and menus not rendering on New Pokémon Snap (only AMD and Intel Windows drivers are affected).

## 1.0.6945 - 2021-06-29
### Fixed:
- Fixes a wrong check introduced in 1.0.6942.
  - Pokémon Sword / Shield (and probably other games) can now use DLCs again.

## 1.0.6944 - 2021-06-29
### Fixed:
- Fixes IPC sessions not being disposed at emulation end.
  - This fix possible leaks (memory, opened files, ect) at emulation end.

## 1.0.6943 - 2021-06-29
### Added:
- Initial support for separate GPU address spaces was added.
  - Super Smash Bros Ultimate story mode is now playable.

## 1.0.6942 - 2021-06-29
### Changed:
- Cleanup AOC service and implement some stub calls in AM service.
  - Tony Hawk’s Pro Skater 1+2 is now bootable.

## 1.0.6941 - 2021-06-28
### Added:
- Support for taking screenshot was added.
  - You can take screenshot by pressing F8.
  - Screenshots are saved in your pictures folder in the "Ryujinx" subdirectory.
  - This support resolution scaling. (example: if you configured a 8K resolution your screenshot will be 8K)

## 1.0.6940 - 2021-06-28
### Added:
- Support for running the Mii Editor applet was added.
  - Requires installed firmware 4.0.0+.
  - Mii Editor applet must be launched outside of a game.

## 1.0.6939 - 2021-06-25
### Changed:
- Implements custom (greater than 1) line width support, along with line smoothing support.
  - Fixes incorrect line thickness on the grid that shows on Mario Golf: Super Rush.

## 1.0.6938 - 2021-06-25
### Fixed:
- Fixes unwritten shader output values, which was previously using a value of 0 instead of 1.
  - Fixes missing/invisible geometry on Monster Hunter Stories 2: Wings of Ruin (Trial Version).

## 1.0.6937 - 2021-06-24
### Fixed:
- Fixes some shader compilation failures on shaders using texture depth compare with a LOD parameter and 2D or Cube array textures. Those shaders requires an extension, which is now enabled. On GPUs where the extension is not supported, the LOD parameter is removed.
  - Fixes lighting issues on Mario Golf Super Rush.

## 1.0.6936 - 2021-06-24
### Fixed:
- Stubs GetAlbumFileList0AafeAruidDeprecated and GetAlbumFileList3AaeAruid in caps service.
  - World of Light in Super Smash Bros. Ultimate is now playable.

## 1.0.6935 - 2021-06-23
### Changed:
- Improves game searching when you start typing something while browsing the game list. You can now searching by TitleID and keyword (For example, allows to type "odyssey" and find Super Mario Odyssey).

## 1.0.6934 - 2021-06-23 
### Changed:
- Implements direct mouse support, similar to the direct keyboard support. This enables games and homebrew that support USB mouse to have that option enabled.
  - Touchscreen is disabled when direct mouse is enabled. Also, the real cursor is hidden while inside the client area (GTK seems to reset the mouse cursor state often, so you will see the mouse pop in once in a short while).

## 1.0.6933 - 2021-06-23
### Changed:
- Implementing supports for multiple GPU channels, enabling games to have separate GPU state. This is usually used when videos are played, as some games creates a separate channel for that. Before this change, a single channel was used for everything, which resulted in crashes as the state ended being corrupted.
  - Fixes rendering of Doukoku Shoshite..., Skullgirls 2nd Encore, COTTOn Reboot!, Dragonball Xenoverse 2 and more.

## 1.0.6932 - 2021-06-23
### Changed:
- This greatly speeds up games that constantly resize buffers, and removes stuttering on games that resize large buffers occasionally.
  - Large improvement on Super Mario 3D All-Stars. Slowdown now is just due to the creation of the OGL buffer resources. (#1663 needed for best performance)
  - Improvement to Hyrule Warriors: AoC, and UE4 games. These games still stutter in general due to texture creation/loading.
  - Small improvement to other games, potential 1-frame stutters avoided.
  - ForceSynchronizeMemory, which was added with POWER, is no longer needed. Some tests have been added for the MultiRegionHandle.

## 1.0.6931 - 2021-06-23
### Changed:
- Implements GetDeviceNickName and SetDeviceNickName in settings service.
  - Animal Crossing Island Transfer Tool is now bootable.

## 1.0.6930 - 2021-06-23
### Changed:
- Implements CreateUserInterface/CreateSystemInterface and stubs Initialize/IsNfcEnabled in nfc service.
- Implements CreateDebugInterface, CreateSystemInterface and GetRegisterInfo2 in nfp service.
  - Fixes a wrong size in RegisterInfo struct.

## 1.0.6929 - 2021-06-23
### Changed:
- Enables the single file publish feature at the project level to embed the managed dependencies on the executable, and remove some unused dependencies/files.

## 1.0.6928 - 2021-06-23
### Fixed:
- Fixes wrong TouchPoint Attribute in the hid shared memory and wrong main window focus value.
  - Fixes Fullscreen hotkey which needed minimize the window one time before.
  - Fixes Touch input in Mini Metro, Umineko no Naku Koro ni Saku and probably more games.

## 1.0.6927 - 2021-06-23
### Fixed:
- The component order of the instruction is the inverse of the vector returned by textureQueryLod.
  - Fixes blurry graphics on Mario + Rabbids Kingdom Battle, caused by the shader sampling from the wrong texture level (due to the incorrect LOD value).

## 1.0.6926 - 2021-06-23
### Changed:
- Implement VORN (register) Arm32 instruction.
  - MushihimeSama is now bootable.

## 1.0.6925 - 2021-06-23
### Fixed:
- Fixes an issue preventing some outputs from being passed to the pixel shader when geometry shader passthrough is enabled. 
  - Fixes missing graphics on Game Builder Garage, Nintendo Labo Toy-Con 04: VR Kit and possibly other games. (Note: Does not fix missing apple bug on Game Builder Garage.)

## 1.0.6924 - 2021-06-23
### Changed:
- Implement GetPlayerLedPattern, SetNpadJoyHoldType, GetNpadJoyHoldType, IsVibrationDeviceMounted (Needed by Super Mario Odyssey) in hid service.
- Implement GetLastActiveNpad, GetNpadSystemExtStyle, GetAppletFooterUiType and stub ApplyNpadSystemCommonPolicy in hid:sys service.

## 1.0.6923 - 2021-06-23
### Changed:
- Unbind input keys in the controller window by middle-clicking while an input is selected.

## 1.0.6922 - 2021-06-22
### Fixed
- Implement SaveSystemReport and SaveSystemReportWithUser in prepo services.

## 1.0.6921 - 2021-06-22
### Fixed
- Implement GetSharedFontInOrderOfPriorityForSystem in pl service.

## 1.0.6920 - 2021-06-22
### Fixed
- Fixes multiple inconsistencies in mii services.

## 1.0.6919 - 2021-06-23
### Changed:
- Kernel: Implement SVC MapTransferMemory and UnmapTransferMemory.

## 1.0.6918 - 2021-06-22
### Fixed
- Remove size checks for IPC buffer type 0x21/0x22.
  - Fixes a bsd service issue with homebrews and some games included Knockout City.

## 1.0.6917 - 2021-06-21
### Fixed
- Fix a bug that caused one of the account service functions to return an invalid user id if more than one user profile was configured on the emulator.
- Fixes a softlock on Shantae Half-Genie Hero title screen if more than one user profile was present. Might fix similar user profile related issues on other games.

## 1.0.6916 - 2021-06-21
### Changed
- Implement all known AppletMessage values. The new values are not used right now, but might be in the future.
- No expected changes.

## 1.0.6915 - 2021-06-20
### Fixed
- When the (separate) sampler bindless handle comes from the offset 0 of the constant buffer, it was being ignored which caused the wrong sampler to be used. This correct the bug by adding 1 to the offset on the shader translator, and then subtracting 1 on the GPU emulator to ensure that it is never 0 if a separate bindless sampler is used.
  - Fixes rendering issues in Final Fantasy XII The Zodiac Age.

## 1.0.6914 - 2021-06-19
### Changed
- Stub hid service call: IsFirmwareUpdateAvailableForSixAxisSensor needed by Game Builder Garage (Ignore missing services isn't required anymore).
- Stub irs service call: CheckFirmwareVersion needed by Nintendo Labo Toy-Con 03: Vehicle Kit.

## 1.0.6913 - 2021-06-16
### Changed
- Loading the default controller profile once again sets the controller type to Pro Controller. When Miria released, the function was changed to load Joycon Pair; this update reverts that change.

## 1.0.6912 - 2021-06-14
### Changed
- Shader decoding is now ended when reaching a block that starts with an infinite loop.
  - Fixes Dark Devotion hanging on boot at a plain white screen. The game now renders graphics, though they are unfortunately upside down.

## 1.0.6911 - 2021-06-14
### Changed
- Moved touchscreen updates to the input project. Code refactoring only; no changes in emulator behavior.

## 1.0.6910 - 2021-06-10
### Changed
- Increased the height of the settings window in the main GUI. Now all options are able to be viewed & modified without any scrolling.

## 1.0.6909 - 2021-06-09
### Fixed
- Fixed a sampler leak on exit by making TextureBindingsManager disposable and calling the dispose method in the TextureManager.

## 1.0.6908 - 2021-06-09
### Fixed
- The GPU subchannel state is no longer cleared on BindChannel.
  - Fixes a long-standing regression introduced by the addition of GPU syncpoints (PR 980) that was causing a crash on New Super Lucky's Tale.

## 1.0.6907 - 2021-06-09
### Changed
- Added support for bindless textures with separate constant buffers for texture and sampler.
  - Fixes Final Fantasy XII black screen on boot. The game is now playable though not 100% perfect.

## 1.0.6906 - 2021-06-02
### Changed
- Updated README.MD with latest motion/audio/SDL2 information as well as current game compatibility statistics.

## 1.0.6905 - 2021-06-02
### Fixed
- Fixed a shader bug with mixed PBK and SSY addresses on the stack.
  - Fixes pink sky on Dead or Alive Xtreme 3.

## 1.0.6904 - 2021-06-02
### Fixed
- Resolved a bug involving texture blit off-by-one errors that caused the destination textures to have a black border.
  - Fixes overly bright lighting on Fast RMX.
  - Fixes incorrect Mii character face rendering on Mario Kart 8 Deluxe.
  - Fixes a blue or transparent bar appearing at the top of the screen in Kirby Star Allies with resolution scaling enabled.

## 1.0.6903 - 2021-06-02
### Changed
Oops! Looks like quite a few of you are still using Dinput controllers. 
- Reverted the specific change that fixed the rare emulator hang on launch issue for now while we look into alternative fixes.
  - Fixes Dinput controllers not being recognized by the emulator.

## 1.0.6902 - 2021-06-02
### Changed
- Updated SDL2-CS.
  - Fixes motion controls not working in Linux.
  - Fixes a rare situation where the emulator could hang on launch for an undetermined period of time.

## 1.0.6901 - 2021-06-02
### Changed
- Now uses quads on OpenGL hosts when supported.
  - Improves OpenGL performance in Xenoblade Chronicles DE/2, Fast RMX, and potentially other games.

## 1.0.6900 - 2021-06-01
### Changed
- Changed the clear alpha channel to be applied on the bound framebuffer instead of clearing the alpha channel by its handle.
  - Fixes the infamous "black screen" bug occurring on AMD GPUs since driver 21.4.1.

## 1.0.6899 - 2021-05-31
### Fixed
- Fixed a bug in the shader translator where it would try to normalize image load/store colors.
  - Resolves a crash while loading a race in MotoGP 21. This title now reaches full gameplay but still suffers from graphical corruption.

## 1.0.6898 - 2021-05-30
### Fixed
- Fixed a logging regression where an incorrect function name would be included in the trace if the function had its name stripped.

## 1.0.6897 - 2021-05-30
### Fixed
- Fixed an inverted low/high mask value on GetThreadCoreMask32 syscall.
  - Allows Game Tengoku CruisinMix Special to boot further.

## 1.0.6896 - 2021-05-29
### Changed
- Implemented a multi-level function table.
  - Greatly improves performance in ACA NEOGEO, SEGA AGES, Arcade Archives, and some NES/SNES Online games. FPS increases of up to 65% were observed during testing. Note that this will really only impact those whose systems were unable to reach the game's intended FPS before, as disabling vsync in these games will unfavorably alter the game speed if FPS rises past what was intended by the game developer.
  - Improves overall JIT performance to a small degree, with minor reductions in boot time and increases in game frame rates (~5% on average where improvements are observed).
  - May improve performance in games that previously had inexplicably low frame rates.

## 1.0.6895 - 2021-05-25
### Changed
- Implemented all changes made in audren REV9 on 12.0.0.

## 1.0.6894 - 2021-05-24
### Changed
- POWER Update: implemented a new host mapped memory manager for major performance improvements across the board. Fastest option is now set by default.
  - Increases FPS by significant margins in most games/scenarios (except where emulated GPU-limited).
  - Reduces PPTC compilation times by roughly half.
  - Reduces boot time of most games by 30-50%.
  - Reduces size of JIT cache.
    - Resolves "JIT Cache Exhausted" crashes.
  - Resolves "AcquireSemaphore" crashes on all Ryzen CPUs known to exhibit the issue.
  - Resolves slow character movement speed in the monastery in Fire Emblem: Three Houses.
  - Noticeably improves/shortens "spool-up" period when first playing a game (note: does not negate the need to compile shaders).

## 1.0.6893 - 2021-05-24
### Changed
- Improved accuracy of reciprocal step ARM CPU instructions.
  - Fixes a bug where character clothing would be incorrectly warped in Rune Factory 5.

## 1.0.6892 - 2021-05-24
### Fixed
- Fixed incorrect default value for constant vertex attributes.
  - Improves rendering in some SD GUNDAM G GENERATION CROSS RAYS games.
- Fixed dumping of shaders containing bindless texture references.
  - Fixes a regression introduced in 1.0.6802 (PR 2145). This is a developer feature, no expected changes to emulator behavior.

## 1.0.6891 - 2021-05-24
### Changed
- Improved texture selection by comparing the aligned size of the largest mip level when considering sampler resize.
  - Fixes graphical errors and crashes in various Unity games that use render-to-texture.
  - Fixes an internal CLR error in Rune Factory 5.
  - Potentially improves infrequent graphical errors and crashes in Mario Kart 8 Deluxe.

## 1.0.6890 - 2021-05-21
### Changed
- Changed to a new approach for out of bounds blit.
  - Fixes invalid memory region crashes on Rune Factory 5 and Shantae.

## 1.0.6889 - 2021-05-21
### Added
- Implemented another Depth32F texture variant.
  - Along with the previous merge and the one following, greatly improves rendering on Yo-kai Watch 1.

## 1.0.6888 - 2021-05-21
### Fixed
- Fixed non-independent blend state entries being missing from the state table.
  - Fixes broken blend on some OpenGL games such as Code of Princess EX.

## 1.0.6887 - 2021-05-20
### Changed
- Extended information printed when the guest crashes or breaks execution. This may be useful for troubleshooting purposes.

## 1.0.6886 - 2021-05-20
### Added
- Implemented a new keyboard backend to the Ryujinx.Input.SDL2 project. This is currently unused.

## 1.0.6885 - 2021-05-20
### Fixed
- Fixed a regression that had broken resolution scaling in the Hyrule Warriors/Fire Emblem Warriors series of games.

## 1.0.6884 - 2021-05-20
### Fixed
- Fixed a regression introduced in 1.0.6878 (PR 2290) where buffer and texture information from one vertex shader was not propagated to the other after they were merged.

## 1.0.6883 - 2021-05-20
### Fixed
- Fixed a regression introduced in 1.0.6878 (PR 2290) where the constant buffer array size would be incorrect on games that use non-constant constant buffer slots.

## 1.0.6882 - 2021-05-20
### Added
- Adds a dynamic query in Linux to locate the installation of the ffmpeg root path.
  - Fixes nvdec-related crashes on Linux distros that do not use /libs as the ffmpeg root path.
  - Advises the user to install ffmpeg if it is not found.

## 1.0.6881 - 2021-05-20
### Changed
- Assigned _backgroundContext before starting its working thread.
  - Fixes a random chance for an embedded game to crash on launch.

## 1.0.6880 - 2021-05-20
### Changed
- Minor optimization to CPU emulation code.

## 1.0.6879 - 2021-05-20
### Added
- Added VIC/ORR Vd.T, #imm fast paths.

## 1.0.6878 - 2021-05-19
### Changed
- Refactored shader resource description creation and moved it out of the GLSL backend to the translator. No expected changes to emulator behavior.

## 1.0.6877 - 2021-05-19
### Changed
- Shader recompilation/rebuilding triggered at boot-time (such as in the case of a driver upgrade of shader code change) is now multi-threaded.
  - Reduces boot-time shader recompilation time by up to 75%.

## 1.0.6876 - 2021-05-19
### Fixed
- Fixed an issue with bindless textures when CbufSlot is not equal to the current TextureBufferIndex.
  - Fixes random chance of screen color flickering in Super Mario Party.

## 1.0.6875 - 2021-05-16
### Changed
- LocalVariable is now allowed to be assigned more than once.
  - Allows flow controls such as loops and if-elses with LocalVariables participating in phi nodes.

## 1.0.6874 - 2021-05-16
### Changed
- Moved the Windows Intel/AMD view format workaround out of the backend and replaced it with copy dependencies.
  - Significantly improves FPS on Intel iGPUs and AMD GPUs in Windows. Please test share your results!

## 1.0.6873 - 2021-05-16
### Changed
- Decoupled the Ryujinx configuration instance from all Ryujinx subprojects and moved directly to the Ryujinx project. No expected changes in emulator behavior.

## 1.0.6872 - 2021-05-14
No changes.

## 1.0.6871 - 2021-05-13
### Changed
- Miscellaneous x86 code generation optimizations.
  - Has potential to increase performance, but there are no known examples of improved games currently.

## 1.0.6870 - 2021-05-13
### Changed
- Implemented support for PPTC to stay enabled during runtime even if exeFS mods are activated.

## 1.0.6869 - 2021-05-11
### Fixed
- Fixed a race condition in SM initialization that could occur in rare situations when booting a game, causing it to crash.

## 1.0.6868 - 2021-05-11
### Fixed
- Fixed a specific core migration bug on the scheduler that could occur during context switching.
  - There are no currently known triggers for this bug; as such, there are no expected changes to emulator behavior.

## 1.0.6867 - 2021-05-08
### Fixed
- Fixed a minor bug in GTK3 keyboard mapping.

## 1.0.6866 - 2021-05-07
### Fixed
- Fixed a regression introduced in 1.0.6860 (PR 2260) that caused embedded games (in game collections such as Psikyo Shooting Stars Bravo) to display a single color in the entire window instead of the intended graphics.

## 1.0.6865 - 2021-05-07
### Fixed
- Fixed the default value for GraphicsConfig.MaxAnisotropy. No expected changes in emulator operation.

## 1.0.6864 - 2021-05-05
### Changed
- Corrected a couple of issues regarding SM instances and TIPC.
  - SM was previously instanced once and reused on all sessions. This could cause inconsistency on the service initialization. 
  - TIPC replies now match what is generated on original hardware.

## 1.0.6863 - 2021-05-05
### Added
- Implemented SDL2 audio backend.
  - Resolves most audout-related audio quality issues that occur with either OpenAL or SoundIO.
  - Considered safe to be used as the primary audio backend, but is not yet set as default; setting SDL2 as the default audio backend will happen in the future.
Please test this new audio backend and report your results! Options > Settings > System tab > Audio Backend dropdown.

## 1.0.6862 - 2021-05-05
### Changed
- Redirected ffmpeg-related log output to mitigate unnecessary console/log activity.

## 1.0.6861 - 2021-05-05
### Changed
- Cleaned up the nsd service and implemented/stubbed some associated service calls.
  - GetSettingName is removed because of a bad previous implementation (doesn't seem to be used by any games).
  - SetChangeEnvironmentIdentifierDisabled, WriteSaveDataToFsForTest, DeleteSaveDataOfFsForTest, and IsChangeEnvironmentIdentifierDisabled are stubbed.
  - GetApplicationServerEnvironmentType is implemented.

## 1.0.6860 - 2021-05-03
### Added
- Implemented a base for a possible future Vulkan integration with the current GTK3 UI.

## 1.0.6859 - 2021-05-03
### Fixed
- Fixed an issue that caused Linux to be unable to use FFmpeg since 1.0.6857.

## 1.0.6858 - 2021-05-02
### Changed
- Cleaned Discord Precense
  - Removed hardcoded title list and special icons for them.
  - Added a buttton to https://ryujinx.org/
  - Updated to latest version.

## 1.0.6857 - 2021-05-02
### Changed
- Updated to FFmpeg 4.4.0 

## 1.0.6856 - 2021-05-02
### Changed
- Rewrited HID shared memory management
  - This have no impacts on inputs.

## 1.0.6855 - 2021-05-01
### Fixed
- Fixed a bug that caused buffer memory modified shaders to not be flushed in certain cases.
  - Fixes a bug in New Pokémon Snap causing photos to not be identified.
  - Fixes a regression in Monster Hunter Rise where insects were invisible.

## 1.0.6854 - 2021-04-30
### Changed
- Changed logger to include certain values that were previously only written in the console.

## 1.0.6853 - 2021-04-30
### Changed
- Increased the Amiibo internal scan delay from 50ms to 125ms.
  - Fixes Amiibo scanning in Hyrule Warriors: Age of Calamity and Fire Emblem: Three Houses.

## 1.0.6852 - 2021-04-26
### Fixed
- Fixed a bug in GetClockSnapshot that was causing the steady clock timepoint to fail to be written.
  - Resolves a soft-lock occurring in early splash screens on Shantae. The game is now playable.

## 1.0.6851 - 2021-04-26
### Fixed
- Fixed unsolicited input (buttons pressing themselves/analog directions without user input) in all games known to exhibit the issue, including Mega Man 11, Crash Bandicoot 4, Black Legend, Balan Wonderworld, ADVERSE, Effie, and many other UE4 games.

## 1.0.6850 - 2021-04-24
### Fixed
- Fixed a typo in NpadIdType (changed uint to int).
  - Resolved a regression causing a crash on launch in Bayonetta 2 and possibly other games with similar HID calls.

## 1.0.6849 - 2021-04-24
### Fixed
- Fixed IsRegionInUse check on NV memory allocator. This was a non-fatal error calling the AllocSpace ioctl on a few games.

## 1.0.6848 - 2021-04-24
### Fixed
- Cleaned up various incorrect types in code from 2018 across the Ryujinx.HLE project.

## 1.0.6847 - 2021-04-23
### Added
- Implemented custom user profile emulation.
  - Simply click on Options > Manage User Profiles.
  - Profiles cannot be edited/managed while a game is running.
  - The "RyuPlayer" profile is the default user which cannot be deleted, as it contains all of the original save files for your games. However, the name and picture can be changed.
  - WARNING: Save data is specific to each user profile so if you delete a profile, the save data under that profile is also deleted!!
 
(For a more in-depth explanation of how the feature works, see the original PR description here: https://github.com/Ryujinx/Ryujinx/pull/2227)

## 1.0.6846 - 2021-04-22
### Changed
- Cleaned up the mm:u services, replacing previously unknown values with those that are now known.

## 1.0.6845 - 2021-04-20
### Changed
- Keyboard input is no longer queried if a controller is not set/selected.
  - Fixes a possible crash if raw keyboard input a.k.a. Direct Keyboard Access is enabled.

## 1.0.6844 - 2021-04-20
### Changed
- Changed clip distances to only be enabled if they are actually written to on the vertex shader.
  - Fixes flashing triangles, seemingly occurring only on Intel iGPUs, on games that use custom clip distances (most first party games).
See before & after screenshots below of Animal Crossing: New Horizons on an Intel iGPU:
Before: https://i.imgur.com/KegGaAw.png
After: https://i.imgur.com/mwZP4w5.png
Try out your favorite first party games on Intel iGPUs and please report to us the new results!

## 1.0.6843 - 2021-04-18
### Changed
- Miscellaneous CPU emulation optimization.

## 1.0.6842 - 2021-04-18
### Fixed
- Added a missing parentheses around low pass z computation, affecting low pass base gain on delay effect in mono.
  - Fixes incorrect audio volume changes when going indoors in FEZ.

## 1.0.6841 - 2021-04-18
### Changed
- Improved shader global memory to storage optimization pass.
  - Reduced code size.
    - May improve compile times as a result.
  - Improved code execution speed (probably only matters for integrated/mobile GPUs).
  - Reduced the number of bindings used (mitigates out of bindings compilation error on drivers with a low limit, like Intel iGPUs that only support 16 max).
  - Better buffer management (no need to sync/write track unused buffers).

## 1.0.6840 - 2021-04-17
### Changed
- Divdided up Intel HwCapabilities identification into IntelWindows and IntelUnix as the respective drivers present significant differences, and certain specific processing or workarounds should only be applied to one but not the other.

## 1.0.6839 - 2021-04-17
### Changed
- Modified audren to handle out of bounds read on empty delay lines.
  - Fixes a crash on launch occurring on FEZ. The game now boots properly.

## 1.0.6838 - 2021-04-17
### Fixed
- Fixed a bug in the Intel view copy workaround to take the texture target from the storage rather than the view, when using the storage handle for the copy.

## 1.0.6837 - 2021-04-17
### Fixed
- Fixed a controller applet related softlock occurring in Mario Kart 8 Deluxe while navigating multiplayer menus.

## 1.0.6836 - 2021-04-15
### Changed
- Subtracted haptic and sensor initialization from the SDL2 implementation as they are not needed.
  - Fixes an issue that could occur in certain Windows 10 environments with group policy set in a way that prevented the emulator from launching.

## 1.0.6835 - 2021-04-14
### Added
- Stubbed IApplicationFunctions ExtendSaveData
  - Fixes a missing service crash in Minecraft (cartridge/retail version).

## 1.0.6834 - 2021-04-14
### Changed
- Fixed a regression introduced on 1.0.6826 (PR 2186) regarding the IManage Resolve/ResolveEx calls.
  - Fixes crashes in The Savior's Gang, 1971 Project Helios, Chess Ultra, and NBA 2K Playgrounds 2.
- Stubbed ISslContext GetConnectionCount.
  - Resolves missing service crashes in Monopoly, Legendary Fishing, and Quiplash 2.

## 1.0.6833 - 2021-04-14
### Changed
- Miria has arrived! As a preparation for the upcoming new UI and for Vulkan, this update removes OpenTK 3 dependency entirely.
- Switched to OpenTK 4 for OpenAL implementation and mark OpenAL implementation as obsolete.
- Switched to OpenTK 4 for the Ryujinx.Graphics.OpenGL project.
- The emulator now uses SPB for context creation and manipulations instead of OpenTK 3.
  - Currently only WGL and GLX backend are supported. (no regressions compared to old implementation)
- Switched to SDL2 for controller input.
  - Controllers can now be hot-plugged without any constraints. No need to click any "refresh" buttons.
  - Motion controls now work on supported controllers without the need of external tools. (Legacy Cemuhook integration is still present if desired.)
  - DS4, DS5, Pro Controller and Single Joycons are natively supported. (Joycon pairs are not yet natively supported and outside the scope of this PR; Cemuhook integration can be used for joycon pairs in the meantime.)
  - Rumble API is exposed **while still not in use for now** (outside the scope of this PR).
- Switched to GTK3 for keyboard input.
- Individual keyboard support was removed (meaning there is no list of keyboards to choose from anymore; only "All Keyboards" is shown as an option).

## 1.0.6832 - 2021-04-13
### Changed
- Applied lossless image compression to various image resources within the GUI, saving a whopping 69KB.

## 1.0.6831 - 2021-04-13
### Added
- Added initial support for 12.x IPC system.
  - Also adds support for the new SM commands ids available on TIPC.

## 1.0.6830 - 2021-04-13
### Changed
- Added several new items to logging, for troubleshooting and log analysis purposes.
- Now logs hotkey and UI menu item changes while a game is running.

## 1.0.6829 - 2021-04-12
### Changed
- Miscellaneous PPTC optimizations to handle games with large exeFS.
  - PPTC can now handle any size of JitCache;
  - Allows to avoid memory peaks due to the resizing of the internal MemoryStream array (and its possible waste), its allocation in the LOH region of the heap; and allows to reduce the size of the .cache file if many translation invalidations are involved (LowCq -> HighCq over several runs).
  - Added an outer header structure and added the hashes for both this new structure and the existing "inner" header structure;
  - Hashes are now handled on a per-section basis and no longer for the entire uncompressed stream.
  - In games with a large exeFS, this "resolves System.IO.IOException: Stream was too long." and "Insufficient memory to continue the execution of the program." error messages. Does *not* resolve "JIT Cache exhausted" error. This will be resolved in a future PR.

## 1.0.6828 - 2021-04-12
### Added
- Added an AccountManager class (based on AccountUtils class).
  - Adds a "default profile values" which were the old hardcoded ones.
  - The image profile is moved to the Account service folder.
  - The hardcoded UserId for the savedata is now using the AccountManager last opened one.
  - The DeviceId in Mii service is changed to the right value (checked by REd sys:set call).
  - Miscellaneous cleanup.
  - Lays some groundwork to be able to move forward with implementing Custom User Profiles.

## 1.0.6827 - 2021-04-12
### Fixed
- Fixed sub-image copies on Intel iGPUs in OpenGL.
  - Resolves some glaring graphical bugs in games, on recent Intel iGPUs (those that support Open GL4.5 or higher), including Mario Kart 8 Deluxe and Captain Toad: Treasure Tracker.
  - These changes only apply to Intel iGPUs.

## 1.0.6826 - 2021-04-12
### Added
- Implemented GetCurrentNetworkProfile and stubbed several ssl services.
  - nifm IGeneralService GetCurrentNetworkProfile is implemented (fixes #643) and now blocked games boot further.
  - nifm GetLocalInterface() helper and DnsSetting struct have been fixed to return the right values.
  - ssl ISslService have been cleaned up.
  - ssl ISslContext have been cleaned up, CreateConnection and ImportClientPki have been stubbed (fixes #1289).
  - ssl ISslConnection is partially stubbed, which make some games playable, see the attached screenshots.
  - nsd IManager Resolve and ResolveEx have been fixed using the right buffer type.
  - Fixes missing service crashes for over 20 tested games. These can now proceed further in the boot process, and many are now playable.

## 1.0.6825 - 2021-04-12
### Fixed
- Fixed a bug in SurfaceFlinger when closing a layer, and refactored selection of the current layer being rendered.
  - Star Wars: Republic Command and Shadow Gangs now proceed further in the boot process.

## 1.0.6824 - 2021-04-08
### Changed
- Auto-updating has been once again enabled in portable mode configurations.
  - NOTE: if you are currently using portable mode, please download this update manually from the link above or from https://ryujinx.org/download

## 1.0.6823 - 2021-04-07
### Fixed
- Fixed PermissionLevel names within the FriendService.

## 1.0.6822 - 2021-04-07
### Fixed
- Fixed a bug with the CRC32 intrinsic where the JIT was not forcing a copy when a constant value is used as an input.
  - Resolves an issue where the emulator could crash while rebuilding PPTC during a boot of Monster Hunter Rise.

## 1.0.6821 - 2021-04-07
### Added
- Added an option to manually trigger Github actions.

## 1.0.6820 - 2021-04-07
### Changed
- Added a temporary fix for Windows nuget issues/fix git hashes for PRs.

## 1.0.6819 - 2021-04-04
### Added
- Exposes an option on the UI to increase the amount of the emulated Switch memory from 4GB to 6GB.
  - Since there are no known retail Switch consoles with 6GB of RAM, this option has been placed under the Hacks section next to the "Ignore Missing Services" option.

## 1.0.6818 - 2021-04-03
### Changed
- Debug builds posted by github-actions on pull requests are now hidden.

## 1.0.6817 - 2021-04-02
### Changed
- No longer force flush commands on sync creation for NVIDIA GPUs as they don't seem to need it.
  - Fixes a minor performance regression in Monster Hunter Rise and possibly other games.

## 1.0.6816 - 2021-04-02
### Changed
- Miscellaneous code optimizations to improve StoreToContext emission.
  - Reduces register pressure, code size and compile time a little bit.

## 1.0.6815 - 2021-04-02
### Changed
- Updated README.MD to reflect new OpenGL requirements, game compatibility statistics, and mods/cheats support.

## 1.0.6814 - 2021-04-02
### Changed
- Miscellaneous code optimizations to reduce allocation during SSA construction.

## 1.0.6813 - 2021-04-02
### Changed
- Changed the Pro Controller image used in the controller setup UI for improved button clarity.

## 1.0.6812 - 2021-04-02
### Changed
- Changed behavior of render targets in use to prevent them from falling out of the auto delete cache. This bug was discovered while developing Vulkan (would cause a crash if a freed texture was used).
- Cleaned up some ordering of related code for better readability.

## 1.0.6811 - 2021-04-02
### Fixed
- Updated the Tamper Machine module with the following fixes:
  - Fixed a crash that could occur while applying runtime mods/cheats to an unpacked game.
  - Fixed an inconsistency in sleep timings and adjusted the duration to more closely match Atmosphere's.

## 1.0.6810 - 2021-04-02
### Added
- Implemented shader HelperThreadNV/gl_HelperInvocation.
  - Fixes flickering textures on Monster Hunter Rise.
  - OpenGL requirements for the emulator have been raised to OpenGL 4.5 minimum (previously 4.4).

## 1.0.6809 - 2021-03-29
### Changed
- Command flushes are now forced after creating a syncpoint.
  - Alleviates "sync object timeout" errors on AMD and Intel GPUs.

## 1.0.6808 - 2021-03-29
### Changed
- Modified the DNS blacklist to be case-insensitive.

## 1.0.6807 - 2021-03-29
### Changed
- Optimized PrintRoSectionInfo code.
  - Reduces game load time by a small amount. May not be noticeable in many cases.

## 1.0.6806 - 2021-03-27
### Added
- Stub ILibraryAppletAccessor RequestExit in AM service. 
  - Fix a softlock in Monster Hunter Rise when you press "Private Policy" at the beginning.
  - Fix a softlock in Monster Hunter Generations Ultimate after a multiplayer session.

## 1.0.6805 - 2021-03-27
### Fixed
- Fix ZN flags set for shader instructions using RZ.CC destination.
- Fixed a bug on pixel shaders with calls where it would set the output pixel values before every return.

## 1.0.6804 - 2021-03-27
### Changed
- Added credit to AmiiboAPI in the emulator's About window as well as in the README.MD file.
- Fixed an incorrect warning code in an am service. 

## 1.0.6803 - 2021-03-27
### Added
- Implemented the TamperMachine module, which fully supports runtime mods & all Atmosphere style cheats (except game pause/resume).
  - The standalone Cheat Engine software is no longer needed.
  - Cheats use the same folder as mods.
  - See https://github.com/Ryujinx/Ryujinx/pull/1928 for usage details and links to cheat repos.

## 1.0.6802 - 2021-03-26
### Changed
- Moved the bindless check stopgap from translation to decode phase, and disables cache-related processing early.
  - Fixes Monster Hunter Rise 1.1.1's issue with Ryujinx's shader cache. You may now enable it while using this version of the game.

## 1.0.6801 - 2021-03-25
### Added
- Implemented SaveScreenShot calls:
  - caps:u IAlbumApplicationService (32) SetShimLibraryVersion
  - caps:c IAlbumControlService (33) SetShimLibraryVersion
  - caps:su IScreenShotApplicationService (32) SetShimLibraryVersion
  - caps:su IScreenShotApplicationService (203/205/210) SaveScreenShotEx0/SaveScreenShotEx1/SaveScreenShotEx2
- Enabled in-game screenshot functionality in Animal Crossing: New Horizons, and Monster Hunter Rise, using ImageSharp to save the raw screenshot data to a JPG file.
  - There is currently a bug in Monster Hunter Rise that requires spamming the 'A' button in order for the screenshot function to work the first time. This is being worked on and will hopefully be fixed soon!
- To retrieve screenshots:
    1. Click on File > Open Ryujinx Folder.
    2. Drill down to the sdcard -> Nintendo -> Album folder.
    3. Screenshots will be saved in dated subfolders e.g. %AppData%\Ryujinx\sdcard\Nintendo\Album\2021\03\26\2021032601020300-0123456789ABCDEF0123456789ABCDEF.jpg

## 1.0.6800 - 2021-03-25
### Added
- Implemented CPU instructions: Sqdmulh_Ve & Sqrdmulh_Ve Inst.s with tests.
  - Fixes missing opcode crash on Monster Hunter Rise.

## 1.0.6799 - 2021-03-25
### Added
- Implemented SetRequestExitToLibraryAppletAtExecuteNextProgramEnabled and added a placeholder for the ectx services.
  - Fixes a missing service crash on CARRION, The Witch and The 66 Mushrooms, Pixel Game Maker Series Werewolf Princess Kaguya, Monster Hunter Rise v1.1.1, and any other/future game created with Nintendo SDK 11.x.

## 1.0.6798 - 2021-03-24
### Changed
- Cleaned up sfdnsres service implementation and added several related services:
  - Implemented GetAddrInfoRequest. Partially implemented GetHostByNameRequestWithOptions, GetHostByAddrRequestWithOptions and GetAddrInfoRequestWithOptions.
    - Fixes missing service crashes on over 100 tested games. Many games that could not boot before are now playable; some cannot go in-game if designed to rely on a connection to the internet (which is blocked).
  - Added a DNS blacklist to prevent games from reaching Nintendo online services.
- Reduces code differences between master and the LDN build.

## 1.0.6797 - 2021-03-22
### Changed
- Optimized the operation of & code for the GUI progress reporting (PPTC & Shader Cache loading bars).
  - Fixes an issue that could cause a string of GTK-related code warnings to pop-up in the console upon opening the emulator.

## 1.0.6795/1.0.6796 - 2021-03-20
### Changed
- Adjusted some CI build configurations.

## 1.0.6794 - 2021-03-19
### Changed
- The shader cache now detects and avoids caching shaders that use bindless textures.
  - Prevents corruption of the shader cache that could cause a crash on launch in games that have bindless textures (mostly Unreal Engine 4 games).
  - This is a temporary stopgap solution to resolve shader cache issues until proper bindless support is implemented.

## 1.0.6793 - 2021-03-18
### Fixed
- Improved linear texture compatibility rules.
  - Resolves an issue where small or width-aligned (rather than byte aligned) textures would fail to create a view of existing data. Creates a copy dependency, as size change may be risky. View layout compatibility is now determined by the stride shifted by the level, rather than a stride caculated from the level's width. Linear textures are considered copy compatible when they have matching stride.
    - Fixes missing lens flare in Mario Kart 8 Deluxe and Splatoon 2.
    - Fixes an issue causing Cross Code to boot to a black screen.

## 1.0.6792 - 2021-03-18
### Changed
- Removed the IIpcService.cs interface references as it is no longer needed or used.

## 1.0.6791 - 2021-03-18
### Added
- Added more items to standard logs for troubleshooting purposes.
  - Now logs Docked/Handheld state/toggling, selected audio backend, and Vsync status/toggling.

## 1.0.6790 - 2021-03-18
### Added
- Implemented ApplicationErrorArg to the Error Applet.
  - This was already implemented in the LDN build and as such has already undergone sufficient testing.
  - Reduces code differences between the LDN build and master.

## 1.0.6789 - 2021-03-18
### Changed
- Reworded some pop-up dialog boxes for better clarity of the messages to the end user. No emulator functionality changes.

## 1.0.6788 - 2021-03-18
### Added
- Added Amiibo scan emulation of all Amiibos.
  - Uses a self-hosted fork of the AmiiboAPI RESTful API. No need to scan any bin files!
  - Amiibo can be trained in Super Smash Bros.
To scan an Amiibo:
1. Go to the Amiibo-specific scanning location or in-game menu option in a supported game.
2. Click on the Ryujinx Actions menu header > Scan an Amiibo. That's it!

## 1.0.6787 - 2021-03-16
### Changed
- Improved the grammar in a code comment. No emulator functionality changes.

## 1.0.6786 - 2021-03-15
### Changed
- Improved portable mode operation:
  - Implemented an auto-enabling of portable mode if the user places a subfolder named "portable" beneath the Ryujinx program folder. If detected, Ryujinx will automatically use it as the default location for all system files (keys/PPTC/shaders etc.).
    - Using this method, the Ryujinx program folder is now fully able to be moved around at will without needing to use any special shortcuts or command line parameters, and will still retain portable functionality. Thanks to a previous enhancement to the auto-update function, the "portable" subfolder will be preserved during auto-update processes.

## 1.0.6785 - 2021-03-14
### Fixed
- Fixed a typo in a debug assert message within the OpenAL implementation details.

## 1.0.6784 - 2021-03-14
### Changed
- The active audio device is now reported as a TV, rather than internal speakers.
  - Fixes noticeably poor audio quality in Pokémon Sword and Shield, and potentially other games.
  - May also enable 5.1 audio output on games where it was not functioning properly before.

## 1.0.6783 - 2021-03-13
### Changed
- Implemented an override to the openal-soft audio output mode to fix a potential loss in audio quality while using the OpenAL backend if Windows audio output was in headphone mode.

## 1.0.6782 - 2021-03-13
### Fixed
- Fixed a Github actions warning. No emulator code changes.

## 1.0.6781 - 2021-03-10
### Fixed
- ILibraryAppletAccessor handles are now closed on disposal.
  - Fixes an issue where if a game was calling the controller applet multiple times it could result in an "out of handles" crash.

## 1.0.6780 - 2021-03-09
### Fixed
- Fixed lineSize for LinearStrided to Linear conversion.
  - Fixes a possible crash when width is greater than stride, which can happen due to alignment when copying textures with the copy buffer method. The only currently known game where this had occurred is Bravely Default II.

## 1.0.6779 - 2021-03-09
### Changed
- Emulator now allows bindless handles to be found for image/texture instructions with predicates, when the assignment of the texture handle is within the same predicate.
  - Fixes character shadows and black, soulless eyes on Bravely Default II.
  - Fixes broken rendering in the Billiards and Shooting Gallery mini-games in 51 Worldwide Games.
  - Probably fixes other broken rendering in games with bindless textures.
  - Resolves conflicts between bindless textures and shader cache that previously required shader cache to be purged or disabled prior to each boot of certain affected games.
    - For affected games (such as Super Mario Party, 51 Worldwide Games, and many newer UE4 games) you may purge the shader cache once. Note: not all UE4 games are yet shader cache compatible.

## 1.0.6778 - 2021-03-08
### Fixed
- Reworked Buffer Textures to create their buffers in the TextureManager, then bind them with the BufferManager later.
  - Fixes an issue where a buffer texture's buffer could be invalidated after it is bound, but before use.
- Fixed width unpacking for large buffer textures. The width is now 32-bit rather than 16.
- Forced buffer textures to be rebound whenever any buffer is created, as using the handle id wasn't reliable, and the cost of binding isn't too high.
- The sum of these fixes vertex explosions and flickering animations in UE4 games. May affect games that use ImageStore, as now those textures are flushed on read/write.
  - Resolves all known lighting issues in Fire Emblem: Three Houses.

## 1.0.6777 - 2021-03-07
### Changed
- Modified the component mask to be flipped if the target is BGRA.
  - On its own, should not result in any visible changes. Requires better bindless texture handling in order for visual improvements to be realized (such as fixing the shadows in Braveley Default II battles).

## 1.0.6776 - 2021-03-06
### Changed
- Removed unused physical region memory tracking.
  - Accelerates memory unmap/remap of virtual addresses that were once used for GPU resources, as well as reduce the cost of creating new tracking handles.
    - Reduces load times and non-shader related stutter in games that perform many unmap/remap operations such as Unreal Engine 4 games, among others.
  - Tracking regions/handles are now notified about an unmap operation before they are actually unmapped.
Example of non-shader related stutter being improved by this update:
Before
https://cdn.discordapp.com/attachments/728011297857339422/817785701834817566/bd2_master.mp4

After
https://cdn.discordapp.com/attachments/728011297857339422/817785806307590144/bd2_pr.mp4


## 1.0.6775 - 2021-03-06
### Changed
- Improved handling for unmapped GPU resources.
  - Fixed a memory tracking bug that would set protection on empty PTEs (caused some buffer tracking crashes).
  - When a texture's memory is (partially) unmapped, all pool references are forcibly removed and the texture must be rediscovered to draw with it. This will also force the texture discovery to always compare the texture's range for a match.
  - RegionHandles now know if they are unmapped, and automatically unset their dirty flag when unmapped.
  - Partial texture sync now loads only the region of textures that has been modified. Unmapped memory tracking handles cause dirty flags for a texture group handle to be ignored.
  - Significantly improves emulator stability in newer UE4 games such as Bravely Default II.
  - Fixes texture swaps in Bravely Default II. Note: this game still suffers from some graphical issues such as random vertex explosions, missing facial animations, and missing shadows.
  - Improves emulator stability in Super Smash Bros. Ultimate.
  - Fixes a regression causing a crash on launch in Contra: Rogue Corps. The game is once again playable.

## 1.0.6774 - 2021-03-04
### Fixed
- Fixed SetStandardSteadyClockInternalOffset permission check.

## 1.0.6773 - 2021-03-02
### Changed
- Added loading bars at the bottom of the main window for pre-boot host shader cache building and PPTC translation operations to give users a visual indicator of boot progress. 
  - Removed associated console entries for both of these activities. Rebuilding shaders after an invalidating event will show both in the console and in the loading bar.

## 1.0.6772 - 2021-03-02
### Added
- Added fast paths in the audio renderer for AArch64 in all current fast paths.

## 1.0.6771 - 2021-03-02
### Changed
- Improved efficiency of "Hide Cursor on Idle" operation to minimize overhead.

## 1.0.6770 - 2021-03-02
### Changed
GPU:
- Fixed various issues with view compatibility, synchronization and creation.
- Greatly improved texture view creation, keeping it within a strict storage-view hierarchy. (no view-views)
  - Fixes a memory leak in Hyrule Warriors: Age of Calamity. Its VRAM usage is now rather low. :)
- Reworked texture memory tracking to use a structure called a "Texture Group".
  - There is one texture group for each storage texture, and views of that storage cover a subset of its "Texture Group Handles".
    - A handle can represent one or more sub-image, which can be a mip level, array layer, cubemap face or 3d texture slice.
    - This allows memory tracking to be shared between views, which is good as they also share internal data.
  - This fixes issues where cpu texture invalidation would be missed or repeat sync when using multiple views of the same texture.
  - Affected games:
    - Fixed swapping textures in Xenoblade Chronicles: Definitive Edition, Xenoblade 2, MH:GU, potentially other games.
- Introduces "Copy Dependencies" between handles of a texture group - indicating that their contents must be copied to another texture after modification.
  - Allows copies between two textures that are view compatible, but have different storages.
  - Replaces two old copy-on-create methods that were used for rendering to 3D and compressed textures.
    - Also removes the workaround for keeping the copied data in these textures, which was to disable memory tracking for them entirely.
    - This fixes colour ramps in a large number of first party games such as Super Mario Odyssey, where they would use the first rendered version of the 3D texture and look incorrect on future levels/rooms.
  - Affected games:
    - Fixes nearly all issues with cubemaps/lighting in Mario Kart 8 Deluxe.
    - Fixes issues in Splatoon 2 where lighting would be unusually dark on the first load of the plaza, or on random stages.
    - Fixes issues in Splatoon 2 where the time remaining or menu button text would be missing or incorrect.
    - Fixes a lot of issues with textures in A Hat In Time (Unreal Engine 3)
    - Fix issues with textures in Yoshi's Crafted World, and generally other Unreal Engine 4 games
      - Bravely Default 2 requires its own set of gpu memory management fixes, coming some point soon.
    - Fixes issues with DOF in Animal Crossing: New Horizons (as well as Copy Dependencies)
    - Pikmin 3's intro video is now visible. Any possible issues with the Koppad have been thwarted.
    - Probably a lot more.
  - Should greatly decrease chance of GPU memory becoming corrupted by a texture flush.
- Reworked size calculation for mipmapped 3D textures.
  - Fixes fog, waves, water caustics, mario dirt overlay and much more in Super Mario Odyssey (also needs copy dependencies)

For a screenshot collection, see https://github.com/Ryujinx/Ryujinx/pull/2001#issuecomment-782771370

## 1.0.6769 - 2021-03-01
### Fixed
- Fixed a regression in SignalMemoryTracking, introduced in 1.0.6763 (PR 2044), that could cause a black screen on the Monster Hunter Rise Demo.

## 1.0.6768 - 2021-02-28
### Changed
- Revised SystemInfo:
  - Extract CPU name from CPUID when supported.
  - Linux: Robust parsing of procfs files
  - Windows: Prefer native calls to WMI
  - Remove unnecessary virtual specifiers
- Reduces application startup time by roughly 1 second.

## 1.0.6767 - 2021-02-28
### Fixed
- Modified the SoundIO session implementation to be lock-free.
  - Fixes a rarely occurring random crash related to SoundIO introduced in 1.0.6732 (PR 2007).
  - Mildly improves performance while using SoundIO.

## 1.0.6764 - 2021-02-28
### Changed
- Switched ci to use Github artifacts for PRs. No emulator code changes.

## 1.0.6763 - 2021-02-28
### Fixed
- Fixed virtual address overflow near ulong limit.
  - Creates an overflow-safe way of counting pages for affected functions and replaces the address-based loop in IsRangeMapped with a page-based loop.

## 1.0.6762 - 2021-02-28
### Changed
- Updated wording in the auto-updater.

## 1.0.6761 - 2021-02-28
### Changed
- Improved heuristic for showing the software keyboard.
  - Fixes an inline keyboard soft-lock that occurred in God Eater 3 when changing the codename of your character.

## 1.0.6732 - 2021-02-25
### Changed
- Haydn: Part 1 (based on reverse engineering of audio 11.0.0)
  - Complete reimplementation of audout and audin.
    - Audin only has a dummy backend at this time.
  - Dramatically reduces overall CPU usage in both audio backends (50% CPU usage reduction on average with SoundIO backend - your mileage may vary). May improve FPS in situations where the CPU was previously maxed out.
  - Audio Renderer now initializes its backend on demand instead of keeping two up all the time.
  - All audio backend implementations are now in their own project.
  - Ryujinx.Audio.Renderer was renamed to Ryujinx.Audio and as such appropriately refactored.
  - Resolves a missing audin service crash in FUZE4.
  - Resolves an audout-related crash on launch in OniNaki.

## 1.0.6714 - 2021-02-24
### Fixed
- Modified the auto-updater to preserve user execute permissions in Unix/Linux environments.

## 1.0.6690 - 2021-02-23
### Changed
- Modified the auto-updater behavior to only purge Ryujinx files when installing a new update.
  - Allows "portable mode" relative paths beneath the Ryujinx executable or other subfolders to be safely used as data directories. Make sure to wait until after this update is installed before changing your portable mode paths!

## 1.0.6687 - 2021-02-23
### Fixed
- Fixed the unwanted propagation of a relocatable constant in a specific case.
  - Resolves a particular PPTC-related crash presenting a "failed to encode constant" error.

## 1.0.6682 - 2021-02-22
### Changed
- Updated README.MD to include the latest game compatibility list counts.

## 1.0.6680 - 2021-02-22
### Added
- The auto-updater now uses multiple download threads, noticeably reducing download time in most cases.

## 1.0.6674 - 2021-02-22
### Added
- Implemented VCNT instruction.
  - Fixes a missing opcode crash on Valkyria Chronicles, which now goes in-game.

## 1.0.6670 - 2021-02-21
### Changed
- PPTC & Pool Enhancements:
  - Fixed memory instability / excessive memory spikes in some "heavy" games after loading/saving .cache files (fixes issue reported by users);
  - Fixed limitation of loading/saving large .cache files (fixes issue reported by users);
  - Reduced memory usage when loading/saving .cache files;
  - Ptc.Load & Ptc.Save now use XXHash128, which is 10 times faster than MD5;
  - Fixed redundant saving / log spamming of .info files (fixes issue reported by users);
  - Added a simple PtcFormatter library for deserialization/serialization, which does not require reflection, in use at PtcJumpTable and PtcProfiler; improves maintainability and simplicity / readability of affected code.
  - Improved handling of Pools (Slim) for PPTC, allowing to halve the number of pools in use and thus reducing memory usage and slightly increasing the translation speed (you save ~1 second every 1k translations (for a CPU with 4+4 cores); so for 30k translations you save ~30 seconds (for the same CPU));
  - BitMap pools are now limited during use and disposed after use;
  - Pools Limiter is now configurable.

## 1.0.6667 - 2021-02-21
### Changed
- Converted Copy operations into Fill operations instead of adding one in HybridAllocator.
  - Reduces code size and register pressure.

## 1.0.6662 - 2021-02-21
### Added
- Implemented SetLcdBacklighOffEnabled service call.
  - Fixes a missing service crash that could occur in Super Smash Bros. Ultimate vault menus.

## 1.0.6659 - 2021-02-20
### Changed
- Miscellaneous input handling refactoring.
  - Resolves myriad input mapping issues including phantom button presses while mapping DirectInput devices.

## 1.0.6635 - 2021-02-19
### Changed
- Windows now recognizes Ryujinx as a DPI-aware application. Also fixes DPI scaling in other operating systems.
  - Fixes menus and controller configuration screens being too cramped or cutting off parts of the window.

## 1.0.6634 - 2021-02-19
### Changed
- Ryujinx now allows modding of AddOnContent (DLC) RomFS.

## 1.0.6631 - 2021-02-19
### Changed
- Modified the "Ignore Missing Services" option to take effect immediately, even during emulation.

## 1.0.6630 - 2021-02-19
### Fixed
- Fixed another issue introduced in the IPC refactoring changes involving returned buffer sizes. These are now provided explicitly in GetClientId calls.
  - Resolves a crash in Horizon Chase Turbo, Doom, and potentially other games with similar calls.

## 1.0.6604 - 2021-02-17
### Fixed
- Fixed an issue introduced in the IPC refactoring changes involving returned buffer sizes. These are now provided explicitly in GetFirmwareVersion calls.
  - Resolves some crashes occurring in homebrew.

## 1.0.6587 - 2021-02-16
### Fixed
- Fixed a performance regression introduced in 1.0.6582 (PR 1987) involving memory tracking. The read/write flags had been inadvertently inverted.

## 1.0.6582 - 2021-02-16
### Changed
- Addresses are now properly validated when the PTE is loaded from the page table.
  - Any invalid CPU memory addresses will now print an InvalidMemoryRegionException instead of just showing AccessViolationException on the console.
- Address validation has been moved inside the EmitPtPointerLoad function, rather than doing the check before calling it.

## 1.0.6575 - 2021-02-15
### Added
- Added an option to hide the mouse cursor on inactivity. No more pesky mouse cursor while you're playing!
  - This option can be enabled in Options > Settings > General tab > "Hide Cursor On Idle".

## 1.0.6551 - 2021-02-11
### Added
- Implemented GetSystemSessionId and added associated prepo permission levels.
  - Fixes a missing service crash on launch on Super Mario 3D World + Bowser's Fury.

## 1.0.6548 - 2021-02-11
### Changed
- Corrected joy-con image aspect ratio.

## 1.0.6546 - 2021-02-10
### Changed
- Enabled multithreaded decoding of VP9 NVDEC videos.
  - IImproves performance on several first party intro videos, providing noticeably smoother video & audio, included in the following titles: Super Smash Bros. Ultimate, Pokémon Let's Go Eevee/Pikachu, The Legend of Zelda: Link's Awakening, Fire Emblem: Three Houses, Tokyo Mirage Session #FE Encore, Animal Crossing: New Horizons, and Mr. Driller DrillLand.

## 1.0.6545 - 2021-02-10
### Changed
- Updated joy-con images in GUI for better visibility.

## 1.0.6544 - 2021-02-10
### Changed
- Improved inline keyboard compatibility.
  - Implements a new keyboard request used by Monster Hunter Rise Demo.
  - Fixes a softlock or crash on Monster Hunter Generations Ultimate in certain situations when using the keyboard.
  - Fixes a crash in Dark Souls Remastered if entering a player name for a second time that is shorter than the first.

## 1.0.6540 - 2021-02-10
### Changed
- Edited the global.json file to allow the use of dotnet sdk 5.0.xxx rather than locking it to 5.0.100.

## 1.0.6532 - 2021-02-09
### Changed
- The emulator now automatically loads a default configuration if an invalid configuration is detected.

## 1.0.6529 - 2021-02-09
### Added
- Implemented ISystemSettingsServer.IsUserSystemClockAutomaticCorrectionEnabled service call.
  - Enables functionality in some homebrew applications.

## 1.0.6521 - 2021-02-07
### Fixed
- Fixed non-contiguous IPC memory copies.
  - Fixes a specific crash on Bravely Default II Demo, Balan Wonderworld Demo, and possibly other games introduced in 1.0.5899 (PR #1458)

## 1.0.6520 - 2021-02-07
### Changed
- Optimised JIT code generation to reduce register utilisation.
  - This change may provide a minor improvement in code compilation time and quality.

## 1.0.6519 - 2021-02-07
### Changed
- Simplified code generation when using multiple vertex shader programs.
  - This is a code style change, and should not have any impact on emulator performance.

## 1.0.6518 - 2021-02-07
### Changed
- Fixed the updater application icon on Linux.

## 1.0.6517 - 2021-02-07
### Changed
- Disabled partial JIT invalidation on un-map.
  - Fixes a significant performance regression in some games introduced by 1.0.6096 (PR #1518).

## 1.0.6516 - 2021-02-07
### Added
- Added support for the ETC2 (RGB) texture format.
  - Fixes corrupt textures in Vegas Party.

## 1.0.6471 - 2021-02-01
### Changed
- Disabled flushing of multisample textures.
  - Fixes a specific crash on Super Bomberman R, fault - milestone one, Leisure Suit Larry, and possibly other untested games.

## 1.0.6469 - 2021-01-31
### Changed
- Miscellaneous refactoring of shader call code. No expected changes in emulator behavior.

## 1.0.6455 - 2021-01-29
### Added
- Added support for geometry shader passthrough.
  - Improves rendering Marvel Ultimate Alliance 3. Note: the game is still not playable due to other issues.

## 1.0.6453 - 2021-01-29
### Changed
- Updated the text label for the PPTC toggle in the emulator settings window to improve user experience.

## 1.0.6452 - 2021-01-29
### Added
- Added a texture/sampler descriptor cache for faster pool invalidation.
  - Potentially improves performance in games that have stutter caused by texture pool invalidation.
  - Fixed a regression in Mario Kart 8 Deluxe introduced in 1.0.6337 (PR 1905) that would evict a course's cube-map array and shadow map from the pool while playing.

## 1.0.6441 - 2021-01-27
### Added
- Added support for multiple destination operands on the IR rather than just one.
  - As shader changes occurred, shader caches have been gracefully invalidated; the next time a game is launched the cache will automatically rebuild at boot time.

## 1.0.6440 - 2021-01-27
### Fixed
- Lowered precision of estimate instruction results to match ARM behavior.
  - Fixes a logic bug in Catherine: Full Body preventing progression of gameplay.
  - Fixes a logic bug freezing most controller input in Slayaway Camp: Butcher's Cut, Friday the 13th: Killer Puzzle, and Out Of The Box.

## 1.0.6432 - 2021-01-26
### Added
- Support shader F32 to bool re-interpretation

## 1.0.6429 - 2021-01-26
### Fixed
- Fixed a regression introduced in 1.0.6420 (PR 1948) that would generate invalid code for atomic SSBO operations.
  - Fixes regression on Persona 5 Scramble where it could slow to a crawl and/or crash before or at the title screen.
  - Fixes regression on Monster Hunter Rise Demo where some objects were rendered completely black.

## 1.0.6426 - 2021-01-26
### Changed
- Made some simple changes on the OpenGL backend to significantly reduce the number of redundant calls.
  - Has potential to offer a minor improvement to performance depending on the game.

## 1.0.6425 - 2021-01-26
### Fixed
- Changed the implementation of conditional rendering to actually compare the values on memory even if they don't come from queries (instead of just returning false).
  - Improves rendering Marvel Ultimate Alliance 3. Note: the game is still not playable due to other issues.

## 1.0.6424 - 2021-01-26
### Changed
- Ryujinx will now re-check for keys before verifying a firmware install. The user will no longer have to close & reopen the application in order for keys to be recognized on initial setup/clean install.

## 1.0.6423 - 2021-01-26
### Fixed
- Fixed a regression that broke compute shader code dumping.
  - This is a developer-only function and does not affect emulator operation during gameplay.

## 1.0.6421 - 2021-01-26
### Added
- Add support for shader atomic min/max operations.
  - Fixes missing graphics on Disgaea 6 Demo.

## 1.0.6419 - 2021-01-26
### Added
- Implemented a prfm instruction variant.
  - Fixes a missing opcode crash in Edna & Harvey: Harvey's New Eyes and Deponia.

## 1.0.6418 - 2021-01-26
### Changed
- Increase the controller input window size to prevent the controller input window from scrolling.

## 1.0.6407 - 2021-01-24
### Changed
- Prevent the display from sleeping whilst a game is running on Windows.

## 1.0.6406 - 2021-01-24
### Added
- Added vector fast paths for VCLZ ARM instructions.

## 1.0.6405 - 2021-01-24
### Changed
- Modified storage buffer to allow out of bounds access by binding the entire buffer rather than just the range that the game says its using.
  - Fixes overly bright lighting in Yo-kai Watch 4/++ and other Yo-kai games.

## 1.0.6404 - 2021-01-24
### Changed
- Updated the controller images in the input mapping UI for better visibility across multiple themes.

## 1.0.6403 - 2021-01-24
### Changed
- Implemented a workaround for Github Actions windows-latest restore failures. No emulator code changes.

## 1.0.6392 - 2021-01-23
### Changed
- Changed the behavior of exact texture matches to now compare the physical regions if the virtual address is not the same, and allows a match if the virtual addresses are different yet mapped to the same physical region.
  - Fixes a regression on Rune Factory 4 Special and New Super Mario Brothers U Deluxe introduced in 1.0.6337 (PR 1905).

## 1.0.6391 - 2021-01-23
### Fixed
- Fixed TZName parsing in TZIF footer.
  - Fixes incorrect timezone offset seen in games such as Animal Crossing: New Horizons.

## 1.0.6389 - 2021-01-22
### Fixed
- Fixed an inverted read only flag in transfer memory creation.
  - Fixes an issue with the inline swkbd implementation.

## 1.0.6373 - 2021-01-20
### Fixed
- Fixed an issue preventing the SL + SR buttons from being mapped properly.

## 1.0.6369 - 2021-01-19
### Fixed
- Fixed a regression introduced in 1.0.6351 (PR 1929) that caused swkbd prompts to softlock or crash the respective game when called.

## 1.0.6367 - 2021-01-19
### Added
- Implemented Fmaxnmp & Fminnmp Scalar instructions.
  - Fixes a missing opcode crash in Mortal Kombat 11. The game is still not playable due to rendering issues.

## 1.0.6355 - 2021-01-18
### Changed
- Enabled parallel ASTC decoding by default.
  - Mitigates some ASTC texture load related stutter on games with ASTC textures.

## 1.0.6354 - 2021-01-18
### Fixed
- Fixed a regression introduced in 1.0.6327 (PR 1911) that caused Kirby Star Allies to crash on boot, as the game was trying to use an invalid min LOD value, leading to an out of range exception.

## 1.0.6353 - 2021-01-18
### Fixed
- Fixed a crash on exit of the emulator and a crash on stopping emulation, both occurring on Linux.
  - Resolves an issue preventing embedded games from launching on Linux (as launching embedded games first stops emulation, which was crashing the emulator).

## 1.0.6352 - 2021-01-18
### Changed
- Reduced temporary copy/fill buffer size from 1GB to 16MB.
  - Fixes a possible out of memory exception if the user is already low on RAM during game load/startup. Does not have any significant impact other than that.

## 1.0.6351 - 2021-01-18
### Added
- Implemented ILibraryAppletCreator::CreateHandleStorage call, and 
  - Fixes the am IStorage Write ReadOnly check.
  - Fixes a regression introduced in 1.0.6291 (PR 1868) that caused Monster Hunter Generations Ultimate to crash on launch in certain scenarios.

## 1.0.6348 - 2021-01-18
### Changed
- Changed joystick inputs to be treated as in a circular zone instead of a square zone.
  - Fixes diagonal analog joystick input not working when mapped to keyboard controls.

## 1.0.6346 - 2021-01-18
### Fixed
- Fixed the missing Ryujinx icon in Linux that has been missing since the GUI refactor.

## 1.0.6341 - 2021-01-17
### Changed
- Implemented lazy flush-on-read for Buffers (SSBO/Copy). This allows SSBO data to be written back to guest memory when it's needed.
  - Fixes flickering in Link's Awakening.
  - This also allows data written into an SSBO to be used as part of a draw command, or by other operations within the GPU. This is required for MH: Rise Demo.
- As part of lazy flushing, when a page is dirtied by CPU, it is assumed that the most recently written SSBOs are not the target of the CPU write, and are not updated.
  - Fixes particle effects that were broken or constantly restarted their animation in many first party games. See the PR for visual examples.
- Greatly speed up buffer copies via two new paths (direct cpu copy, or lazy buffer flush) chosen depending on whether the buffer has been written to before.
  - Mostly affects performance in Unity games and Pokémon (which has other issues).
  - A combination of all changes has fixed vertex explosions in Unity games.
  - Hyrule Warriors vertex explosions are somewhat reduced (but can still happen)
- Fixed a bug with Memory Tracking where write tracking (dirty flags) could be lost after read tracking (flush) was triggered.
  - This fixes a potential crash in Mario Kart 8, where texture data could be flushed at an inappropriate time.

## 1.0.6337 - 2021-01-17
###  Added
- Added support for GPU textures mapped at non-contiguous CPU regions as some games require them, such as the Monster Hunter Rise Demo and some UE4 games.
  - Improves rendering on Monster Hunter Rise Demo and many Unreal Engine 4 games.

## 1.0.6327 - 2021-01-15
### Fixed
- Fixed mipmap base level being ignored for sampled textures and images. This change allows the correct mipmap level to be accessed from the shader.
  - Improves shadow rendering on Monster Hunter Rise Demo.
  - Fixes the black faces/other corruption in Catherine: Full Body. The game now renders correctly.

## 1.0.6324 - 2021-01-14
### Added
- Added a menu option to toggle the prompt displayed when closing the emulator while a game is playing. This can be found in Options > Settings and is called 'Show "Confirm Exit" Dialog'. This option is enabled by default.

## 1.0.6318 - 2021-01-13
### Fixed
- Fixed a bug in the LOP3 shader causing a condition to be read from the wrong bits.
  - As shader changes occurred, shader caches have been gracefully invalidated; the next time a game is launched the cache will automatically rebuild at boot time.

## 1.0.6311 - 2021-01-13
### Changed
- Changed the SurfaceFlinger android-fence callback to be called immediately when the fence is invalid.
  - Fixes an exception when launching homebrew.

## 1.0.6308 - 2021-01-12
### Added
- Implement shader CC mode for ISCADD, X mode for ISETP and fix STL/STS/STG with RZ
  - This adds support for a number of additional shader instruction encodings.
  - This resolves a number of issues with Monster Hunter: Rise Demo, and potentially other games.

## 1.0.6307 - 2021-01-12
### Added
- Implement clear buffer
  - Fixes an issue where certain GPU buffers were not being cleared when using specific NVN features.
  - This resolves a number of issues with Monster Hunter: Rise Demo, and potentially other games.

## 1.0.6301 - 2021-01-12
### Added
- Added a simple pools limiter.
  - Reduces emulator memory usage. The amount of memory usage savings are dependent on the game but test results showed an average of 50% reduction.
  - Avoids memory peaks on launch; spikes nearing or equaling the amount of your RAM should no longer occur.
  - Further reduces game load times, with the amount of time saved varying game to game. Average time reduction of 10-15%.
  
## 1.0.6291 - 2021-01-11
### Added
- Added support for inline software keyboard.
  - Enables Monster Hunter Generations Ultimate and Gnosia to go in-game without a save file, fixes a crash in menus on Dark Souls Remastered, and allows Fate EXTELLA/LINK to enter a custom player name.

## 1.0.6288 - 2021-01-11
### Changed
- Disabled the "Simulate Wake-up" function from being able to be executed while a game is not running.
  - Resolves an error message & potential crash in the emulator if this function is used while not running a game.

## 1.0.6286 - 2021-01-10
### Changed
- Only attempt to parse/load "Common" ticket type.
  - Fixes an issue loading NSPs dumped using nxdumptool with a specific option enabled. 

## 1.0.6283 - 2021-01-10
### Added
- Stubbed IsFreeCommunicationAvailable service call.
  - Fixes a missing service crash in Monster Hunter Rise Demo. The game now boots without having to enable 'Ignore Missing Services'.

## 1.0.6281 - 2021-01-10
### Fixed
- Fixed an issue with compute reserved constant buffers not being updated when, in fact, they should have been.
  - Fixes a bug on Monster Hunter Rise Demo where the screen would randomly turn black with white elements due to compute reading values from the wrong SSBO.
  - Fixes vertex explosions on Super Smash Brothers Ultimate.

## 1.0.6276 - 2021-01-10
### Fixed
- Fixed a recent code typo that broke the auto-updater.\
- DOWNLOAD THIS UPDATE MANUALLY!

## 1.0.6269 - 2021-01-09
### Fixed
- Fixed remap ioctl when the handle value is 0.
  - Fixes an invalid address crash on Monster Hunter Rise Demo.

## 1.0.6260 - 2021-01-08
### Added
- Stubbed PresetLibraryAppletGpuTimeSliceZero service call.
  - Resolves missing service crash on boot on Monster Hunter Rise Demo. Note that the game is still not playable at this time.

## 1.0.6259 - 2021-01-08
### Changed
- Added support for conditional on BRK and SYNC shader instructions.
  - Improves rendering on Monster Hunter Rise Demo, but there are still other bugs preventing most objects from being drawn.
  - As shader changes occurred, shader caches have been gracefully invalidated; the next time a game is launched the cache will automatically rebuild at boot time.

## 1.0.6250 - 2021-01-08
### Changed
- Refactored GUI code. This is part 1 of a multi-part GUI code cleanup.
  - Subscribers to the $10 or $20 monthly Patreon tiers are now listed in the emulator's Help > About section. Thank you for your support!

## 1.0.6248 - 2021-01-07
### Changed
- Updated README.MD to reflect recent emulator changes.

## 1.0.6245 - 2021-01-07
### Fixed
- Updated the missing sample timestamp in DebugPad.
  - Fixes a regression introduced in the HID Sharedmem Rework (PR 1003) that caused several games not to boot. These games now boot again.

## 1.0.6235 - 2021-01-04
### Added
GPU:
- Implemented some missing texture formats.
  - Improves rendering in Psikyo Shooting Stars Alpha and Bravo, Sky Gamblers - Afterburner, and possibly other games that use these texture formats.

## 1.0.6229 - 2021-01-04
### Added
- Implemented Pmull_V instructions with Clmul fast path for the "1/2D -> 1Q" variant & Sse fast path and slow path for both the "8/16B -> 8H" and "1/2D -> 1Q" variants; with Test.

## 1.0.6215 - 2021-01-03
### Fixed
- Fixed a regression introduced by 1.0.6176 (PR 1766) affecting unpacked games.

## 1.0.6213 - 2021-01-02
### Changed
- Refactored & cleaned up account services implementation.

## 1.0.6212 - 2021-01-02
### Fixed
- Fixes a regression introduced in 1.0.6122 (PR 1741) that caused issues with homebrew apps/games not always using fences.

## 1.0.6209 - 2021-01-02
### Added
- Implemented apm:p service call. This seems to be used only by homebrew at this time.

## 1.0.6200 - 2021-01-01
### Changed
- Cleaned up/removed long <-> ulong casts from Nvservices code.
  - Code cleanup only. No emulator functionality change.

## 1.0.6196 - 2021-01-01
### Changed
- Updated KAddressArbiter implementation to 11.x kernel.
  - Update Wait/SignalProcessWideKey implementation to match changes made on official 11.0 kernel.
    - They now store a bool at the key address indicating if the number of threads waiting the condition variable is > 0. Games targeting firmware 11.0 or newer needs this to work properly (no games are know to target it so far).
  - Update SignalAndModifyIfEqual implementation to match changes made on official 7.0 kernel.
    - The way how the value is modified changed. Games targeting firmware 7.0 or newer might need this to work properly.
  - Fix a bug where SignalToAddress would use the old priority even if the thread priority was updated after it started waiting (I'm not sure if this was a bug that was present on 6.x kernel or just an oversight).
  - Simplified the code by sharing the function used to wake matching threads and remove them from the list. The `InsertSortedByPriority` function was also removed since it sorts by priority when looking for threads now.
  - Based on mesosphere implementation. 

## 1.0.6194 - 2021-01-01
### Changed
- Profiled Persistent Translation Cache (PPTC) is now enabled by default.

## 1.0.6190 - 2021-01-01
### Changed
- Update copyright headers for 2021.
  - Happy new Year!

## 1.0.6182 - 2020-12-30
### Changed
- Redistribute updated OpenAL binary.
  - WWe now include a copy of OpenAL out-of-the box with Ryujinx. This removes the need to manually download and install OpenAL. We've also moved from using the fork provided by openal.org to the fork provided by openal-soft.org which is still maintained, and has had 1000's of improvements over the old version. This should improve OpenAL audio issues slightly in some games that suffered previously.

## 1.0.6176 - 2020-12-29
### Added
- Implemented the ability to add new executables when running a game. This allows more possibilities for game modding.

## 1.0.6144 - 2020-12-26
### Changed
- Auto-updater restart after update function now only requires a single click on the "Yes" button.

## 1.0.6141 - 2020-12-24
### Fixed
- Miscellaneous error message verbiage fix. No change in emulator functionality.

## 1.0.6134 / 1.0.6136 - 2020-12-24
### Changed
- Free up memory allocated by Pools (via GC) during any translations at boot time (due to PPTC) and when closing a title.

## 1.0.6127 - 2020-12-17
### Changed
- Fixed Vnmls_S instruction.
- Improved Vfma_S, Vfms_S & Vfnma_S, Vfnms_S instructions performance.
- Added Vfms_V instruction.

## 1.0.6125 - 2020-12-17
### Changed
- Miscellaneous PPTC optimizations to increase resilience and reduce overhead. Note for users: existing .info (profiling) files will be invalidated.
  - Reduction of the size of both the .info and the .cache files.
  - Faster deserialization/serialization (implies reduced loading/saving times).
  - Saving of JitCache memory.
  - Improved Logs.

## 1.0.6122 - 2020-12-17
### Changed
- Interrupt GPU command processing when a frame becomes ready, presenting it immediately.
  - Greatly improves frame pacing in games that do not wait for a present before starting to draw the next frame (and run below full speed)
  - Examples: Xenoblade Chronicles: Definitive Edition, Xenoblade 2
- Vsync event and surface flinger consumption now happens at exact timings (eg. 16.6667ms) rather than rounding to the nearest millisecond (16/17ms)
  - Greatly improves games that rely on the vsync event for timing, such as Link's Awakening, or unity games that aren't tied to frame count.
  - Should result in less framerate fluctuation.
  - Improves frame consistency in windowed mode, though it can still get out of sync and double frames. Exclusive fullscreen mode should be perfect.
- Overhauled Vsync off mode. Rather than simulating a vsync every 1ms, it will now simulate a vsync every time a frame is produced. This results in higher max framerates.
  - Alongside, the artificial 60fps limit has been removed. If you disable your vsync using driver config, or have a high refresh rate screen, you can now go over 60fps.
  - With a 60hz display and driver vsync enabled, you can disable guest vsync to pass through the host vsync signal. This may result in smoother windowed mode gameplay.
- FIFO% now takes a running total of processing time and total time, then calculates the % immediately before reporting it. This is more accurate.
  - Before, it would take % values for each "frame", then average all of them. This was inaccurate when our "frame" boundary failed, or frames had uneven cost.

## 1.0.6119 - 2020-12-16
### Added
- Implemented IsLargeResourceAvailable service call.
  - Fixes missing service crashes in Immortals Fenyx Rising (still crashes due to other issues) and Death Tales (now playable).

## 1.0.6107 - 2020-12-16
### Changed
- Changed the order of termination processes to terminate the application first instead of the services first.
  - Fixes needless service crashes & hangs occurring on emulator shutdown.

## 1.0.6105 - 2020-12-16
### Added
- Implemented VRINTX.F32/VRINTX.F64 instructions.
  - Resolves missing opcode crashes on Spirit Hunter: NG, Fairy Fencer F: Advent Dark Force, Cabela's: The Hunt - Championship Edition, STURMWIND EX, Megadimension Neptunia VII, Baldur's Gate and Baldur's Gate II: Enhanced Editions, Planescape: Torment and Icewind Dale: Enhanced Editions, Little Inferno, Prinny Can I really Be the Hero, Prinny 2 Dawn of Operation Panties Dood, Human Resource Machine, 7 Billion Humans, and TY the Tasmanian Tiger. Most of these titles now go in-game.

## 1.0.6096 - 2020-12-16
### Changed
- Modified JIT cache to be cleared on exit.
- Miscellaneous CPU JIT cache operational cleanup & bugfixes.

## 1.0.6086 - 2020-12-15
### Added
- Implemented aspect ratio options that can be selected either through the Options > Settings > Graphics menu or by clicking through the different options on the bottom status bar. Note: non-16:9 will give games a stretched or squeezed appearance unless also using mods that change the expected resolution of the game.

## 1.0.6082 - 2020-12-15
### Added
- Implemented a wake-up (resume) message/event. This can be triggered while in-game by navigating to Options > Simulate Wake-up Message.
  - Allows the game The World Ends with You -Final Remix- to proceed past a point in the game where it prompts the end user to put the Switch to sleep and then wake it back up.

## 1.0.6069 - 2020-12-14
### Added
- Implemented VFMA (Vector) instructions.
  - Fixes missing opcode crashes on TY the Tasmanian Tiger, Sky Gamblers: Storm Raiders, No more Heroes, No More Heroes 2 Desperate Struggle, Sphinx and the Cursed Mummy, and Valkyria Chronicles.

## 1.0.6062 - 2020-12-14
### Fixed
- Fixed pre-allocator shift instruction copies. No known impact in games.

## 1.0.6052 - 2020-12-13
### Fixed
- Fixed a regression introduced in 1.0.5090 (PR 1413) regarding the STREX instruction implementation that caused Sonic Forces to fail to boot.

## 1.0.6051 - 2020-12-13
### Changed
- Improved shader cache resilience by supporting read-only mode if the cache.zip archive is already opened (i.e. if the game is launched in a second instance of the emulator).

## 1.0.6050 - 2020-12-13
### Fixed
- Corrected the type of NSO executable sizes.
  - Fixes the following games which used to hang forever on boot: Hatsune Miku: Project DIVA Megamix (non-JP version), Super Chariot, Death Mark, Darkest Dungeon, Dairoku: Ayakashimori, CHAOS CODE -NEW SIGN OF CATASTROPHE-, Doukoku Soshite..., Air Missions: HIND, and possibly other (untested) similarly coded games in the switch library. These games now boot and most go in-game.

## 1.0.6047 - 2020-12-12
### Fixed
- Corrected the GetNintendoAccountUserResourceCacheForApplication stub.
  - Fixes a regression introduced in 1.0.6045 (PR 1808).

## 1.0.6045 - 2020-12-11
### Fixed
- Updated fixed-size output buffer functions to write the correct sizes on the pointer buffer descriptors.
  - Fixes a regression introduced in 1.0.5899 (PR 1458).

## 1.0.6043 - 2020-12-11
### Fixed
- Fixed an issue where GL queries could end up failing to return a value after a previous 0-draw query.
  - Resolves a potential multi-second hang/freeze in Luigi's Mansion 3 and possibly other similarly coded games.

## 1.0.6027 - 2020-12-10
### Changed
- Cleaned up the GPU memory allocator code.

## 1.0.6020 - 2020-12-10
### Changed
- Modified allocator code to check if the aligned address and its requirements exceed the maximum allowed address, with a solution if the results are true.
  - Fixed a regression introduced in 1.0.6004 (PR 1722) that caused Asterix & Obelix XXL: Romastered to crash on boot.

## 1.0.6006 - 2020-12-09
### Changed
- Fixed the ngct services placeholder which was incorrect.
- Stubbed IService Match and Filter calls, as well as IServiceWithManagementApi Match and Filter calls.
  - Resolves missing service crashes in Horace, which is now playable.

## 1.0.6005 - 2020-12-09
### Changed
- Modified ThreadPool process handling to keep it active so that there is never a reason to terminate the GateThread.
  - Raises FPS from 57-58 to 60 in games where the game should have been pegged at 60FPS already.

## 1.0.6004 - 2020-12-09
### Changed
- Modified GPU memory allocation by marking memory as available in an implementation of a Red-Black-Tree affectionately christened a TreeDictionary.
  - Improves memory allocation and reduces time for certain GPU memory related operations.

## 1.0.6003 - 2020-12-09
### Changed
- Rewrote scheduler context switch code.
  - Now uses a lock to prevent the thread from being scheduled in two cores at once, like the official OS does.
  - Fixed thread CurrentCore value being updated ahead of time. Now it is only updated after the thread is switched to the new core.
  - Fixed bugs on some yield functions that could cause the scheduler to select the wrong thread.
  - Fixed bugs that would cause KThread and KSession reference counts to be decremented below 0. For KThread, it could cause a exception since the thread was removed from the KProcess thread list twice (only observed in single core mode before the changes).
  - Two asserts were added to ensure the reference count is not decremented below 0, or incremented after the object has been "destroyed".
  - Fixed race on unmap client buffer function (IPC related, not scheduler related, but its a small, simple change as was affecting the tests here as well, so I decided to just fix it).

Other improvements:
- Core idle time is now properly reported to the guest instead of just returning 0 (I am not sure if games can actually read that).
- GetCurrentThread and GetCurrentProcess functions were simplified, now it uses a thread local variable instead of looping through all core contexts and try finding the current thread.
- Context switch speed was improved. This is in part thanks to the use of ManualResetEventSlim, that greatly improves the speed on context switches in quick succession, and in part to the simplification of the function.
- The dummy thread and process were removed. Now GetCurrentThread and GetCurrentProcess just returns null if called from a non-guest or non-service thread.
  - Prevents bugs caused by external threads messing with the scheduler.
  - A new function was added that allows creating a guest process/thread from a external thread, this is used to start service faux processes.
- Allow service threads to run in parallel again.
  - They can be still be blocked by kernel in some cases, like when waiting for IPC messages for example, however they are no longer scheduled to cores, which means that they are free to run in parallel.
  - The YieldUntilCompletion function was removed as it is no longer needed.
  - This matches the behavior before ipc-part2, and fixes issues caused by this specific ipc-part2 change, like the audio crackling on SMO etc.

Other changes:
- Single core mode was removed. Now there is only multi core mode that is on by default.
  - The GUI checkbox was removed.
  - It is worth noting that the single core mode was not working anyway due to the bug mentioned before.

## 1.0.5995 - 2020-12-08
### Added
- Implemented IApplicationFunctions GetHealthWarningDisappearedSystemEvent call.
  - Fixes a missing service issue in Mario Kart 8 Deluxe Chinese version.

## 1.0.5979 - 2020-12-07
### Changed
- Fixed a regression introduced in IPC2 (PR 1458) where data written by a service would not mark regions as dirty, and reads from the service would not trigger flushes from textures.
  - Fixes vertex explosions after one race in Mario Kart 8 Deluxe.

## 1.0.5975 - 2020-12-07
### Added
- Implemented VFNMA CPU instruction.
  - Fixes missing opcode crash on launch in Valkyria Chronicles. Note: this game still does not boot due to other issues.

## 1.0.5960 - 2020-12-07
### Added
- Added support for guest Fz (Fpcr) mode through host Ftz and Daz (Mxcsr) modes (fast paths).
  - Fixes a bug in Luigi's Mansion 3 where a player would get stuck trying to go to floor B2 (or load a save game that places you on floor B2).

## 1.0.5959 - 2020-12-07
### Added
- Added the Ryujinx build version to the log file names generated during runtime.

## 1.0.5942 - 2020-12-03
### Changed
- Texture target is now extracted from Info for quick access
  - Reduces costs when committing texture bindings.

## 1.0.5941 - 2020-12-03
### Added
- Implemented VFNMS.F32/64 instructions.
  - Resolves missing opcode crash on Goat Simulator. Note: this game still crashes due to other issues.

## 1.0.5940 - 2020-12-03
### Changed
- Added a draw count to mitigate unnecessary use of glFlush operations. If no draws have occurred between when a query begins and ends, a glFlush will no longer be added to the queue.
  - Performance improvements can be observed in Super Mario Odyssey's Metro Kingdom or when resolution scaling is active, and other games that had similar bottlenecks previously.

## 1.0.5939 - 2020-12-03
### Changed
- Changed uses of QueryModified to now pass a cached delegate.
- Changed buffer tracking to use simple tracking rather than smart, as in practice smart tracking does not seem to be faster.
  - Combined, these changes nearly halve buffer tracking time in Super Mario Odyssey Metro Kingdom's initial view. Future PRs will help unlock more tangible performance boosts.

## 1.0.5937 - 2020-12-03
### Changed
- This PR is a follow-up to 1.0.5915 and ensures the proper closing of copy handles that are passed by the guest and should be closed.

## 1.0.5915 - 2020-12-02
### Fixed
- Modified the audio WorkBuffer transfer memory handle to close properly.
  - Fixes a regression introduced in 1.0.5899 (PR 1458) that caused a crash or hang on Rune Factory 4 Special and potentially other similarly coded games.

## 1.0.5913 - 2020-12-02
### Changed
- Created a single guest process per IPC message processor, to alleviate issues introduced in 1.0.5899 (PR 1458).
  - Fixes out of memory crashes on Pokémon Sword/Shield and other games encountering this same error.
  - Fixes bad audio on some games after 1.0.5899.

## 1.0.5900 - 2020-12-01
### Fixed
- Fixed a typo in TapFrame logic.
  - Resolves a crash on boot in Pang Adventures.

## 1.0.5899 - 2020-12-01
### Changed
- This is part 2 of an intended 4 part IPC (Inter-Process Communication) refactor. Part 2: HLE services now use the ReplyAndReceive syscall to receive IPC requests, rather than having special handling on the kernel that would call the service function directly after a call to SendSyncRequest by the game.
  - This represents a more accurate approach to these processes, as it attempts to more closely mimic how the Switch OS behaves.

## 1.0.5897 - 2020-12-01
### Changed
- Added a forced early Z test register.
  - Resolves broken interior volumes on Xenoblade Chronicles: Definitive Edition and Xenoblade Chronicles 2.

## 1.0.5895 - 2020-12-01
### Added
- Added a button option to "Remove All" in the DLC and Title Update management windows.

## 1.0.5888 - 2020-12-01
### Added
- Added the ability for a user to launch games in fullscreen mode. 
  - This can be enabled in the options menu or by using a commandline option of "--fullscreen".

## 1.0.5885 - 2020-12-01
### Fixed
- Added missing guest GPU accessor to the hashes computation for shader cache.
  - Existing shader caches will be preserved and migrated to a new version with this update.

## 1.0.5883 - 2020-12-01
### Fixed
- Fixed a warning of the SystemInfo class constructor for macOS. Cleaned up the info / Info at the end of specific OS class names.

## 1.0.5880 - 2020-12-01
### Fixed
- Corrected a parsing issue of the MaxAnistropy field that could cause a crash on different system locales.

## 1.0.5835 - 2020-11-27
### Added
- Added a preference system to selection of matching textures, where it will pick the "most perfect" match available in the texture cache.
  - Fixes white screen issue that appears immediately after loading in The Legend of Zelda: Breath of the Wild.

## 1.0.5834 - 2020-11-27
### Changed
- Disabled resolution scaling on textures smaller than 8px on either width or height. It's very unlikely that textures this small (or thin) contain data that the end user really wants to scale.
  - Fixes overexposed in-game HDR in several Nintendo first-party titles when resolution scaling is enabled.

## 1.0.5833 - 2020-11-27
### Changed
- Added a check when loading the game list that ensures the datetime is valid in current culture.
  - Resolves a rare crash that could occur when sorting the game list by last played datetime if the host PC datetime had been modified.

## 1.0.5831 - 2020-11-27
### Changed
- Cleaned up unnecessary warnings and motion client code.

## 1.0.5816 - 2020-11-24
### Added
- Implemented IsRestrictionEnabled call of the pctl service.
  - Fixed an issue where the game Momotaro Dentetsu: Showa, Heisei, Reiwa mo Teiban! would not boot after a save had been created.

## 1.0.5815 - 2020-11-24
### Fixed
- Fixed IApplicationFunctions::GetSaveDataSize call of the am service.
  - Resolves a crash on boot on The Language of Love (which now goes in-game) and potentially other games that had been suffering from a similar issue.

## 1.0.5796 - 2020-11-21
### Changed
- Cleaned up IApplicationFunctions.
- Stubbed TryPopFromFriendInvitationStorageChannel.
  - Resolves missing service crashes in Mini Motor Racing X and Fight Crab, which are now playable.

## 1.0.5795 - 2020-11-21
### Fixed
- Fixed reverb 3d mono having the wrong delay line offset (was using -1 instead of 1). Added this value to be used by all channel variants.
  - Resolves a crash on boot in Resident Evil 6. This title now goes in-game.

## 1.0.5794 - 2020-11-21
### Changed
- Removed an incorrect debug assert within the shader cache code.

## 1.0.5793 - 2020-11-21
### Fixed
- Fixed an underflow in the setup of delay time within the delay effect.
  - Fixes a regression introduced in Amadeus causing a crash on boot on Shovel Knight: Treasure Trove. The game is once again playable.

## 1.0.5792 - 2020-11-21
### Fixed
- Fixed an incorrect id for call ListAudioInsAuto in IAudioInManager.

## 1.0.5783 - 2020-11-20
### Changed
- Implemented the following audout service calls: GetAudioOutBufferCount, GetAudioOutPlayedSampleCount, FlushAudioOutBuffers.
  - Resolves crashes therein, and enables the following titles to go in-game: Devil May Cry 2, Devil May Cry 3 Special Edition, Atelier Shallie: Alchemists of the Dusk Sea DX, and others that need these calls.
- Fixed SetAudioOutVolume and GetAudioOutVolume.

## 1.0.5782 - 2020-11-20
### Changed
- Allowed copy destinations to have a different scale from the source. This has the following effects on resolution scaling:
  - Now works in The Legend of Zelda: Link's Awakening (with some shadow artifacts).
  - No longer blacklists/stops working in some cutscenes in Super Mario Odyssey.

## 1.0.5778 - 2020-11-20
### Changed
- Compressed <-> uncompressed copies are now performed using pixel buffer objects.
  - Fixes most button text and large UI text in Splatoon 2. Remaining text issues in this game will be resolved in a future PR.
  - Fixes cubemap mip levels below 4x4 not being copied in Mario Kart 8 Deluxe. No visual impact at this time.
  - May improve Unreal Engine 3/4 games that contain black small mipmap levels. Does not fix them entirely.

## 1.0.5775 - 2020-11-19
### Added
- Added PTC decompression error check and treats it as a loading failure, allowing a fallback to the backup file instead of crashing.

## 1.0.5773 - 2020-11-19
### Added
- Added olsc:u service and stubbed some associated calls.
  - Fixes boot-time crash for Animal Crossing: New Horizons update version 1.6.0.

## 1.0.5763 - 2020-11-18
### Added
- Added click-to-toggle functionality for Vsync on/off and Docked/Handheld modes in the status bar (bottom of the Ryujinx window). Simply click once on the respective item in the status bar to toggle.

## 1.0.5761 - 2020-11-18
### Added
- Added the ability to use a keybinding to toggle between Docked and Handheld modes at any time. To toggle between Docked and Handheld, press the F9 key.

## 1.0.5756 - 2020-11-18
### Changed
- Modified buffer textures to restrict layout conversions from being performed.
  - Fixes possible memory corruption in games that use buffer textures e.g. Unreal Engine 4.

## 1.0.5755 - 2020-11-18
### Changed
- Added FP16/FP32 fast paths for Fcvt_S, Fcvtl_V & Fcvtn_V instructions.
- Modified HardwareCapabilities to use CpuId.

## 1.0.5754 - 2020-11-18
### Changed
- Updated & cleaned up code to take advantage of .NET 5 functions/bugfixes. No expected changes in any games.

## 1.0.5753 - 2020-11-18
### Fixed
- Fixed possible parsing errors of information on NSOs at load time.

## 1.0.5742 - 2020-11-17
### Changed
- Removed some redundant code related to OpenGL depth testing. Should not affect any games.

## 1.0.5740 - 2020-11-17
### Fixed
- Fixed a regression introduced in 1.0.5624 (PR 1670) that affected homebrew using nouveau, and possibly OpenGL games, where the full texture data was not copied.

## 1.0.5739 - 2020-11-17
### Changed
- Updated README.MD for clarity and a working .NET 5 build command.

## 1.0.5738 - 2020-11-17
### Fixed
- Fixed a regression introduced in 1.0.5674 (PR 1701 - Shader Cache implementation) that caused the Linux client to crash on startup.

## 1.0.5737 - 2020-11-17
### Fixed
- Fixed a possible crash at startup when cleaning up missing shaders.

## 1.0.5736 - 2020-11-17
### Fixed
- Resolved an issue causing the virtual address of texture descriptors not be cleaned up when caching, instead cleaning texture format and swizzle.
  - Should fix high duplication and possible texture corruption for certain games introduced with the advent of disk shader cache. 
**NOTE: This will invalidate all cache layers as this is a critical bugfix on the cache saving system.**

## 1.0.5727 - 2020-11-16
### Fixed
- Fixed a regression introduced in 1.0.5617 (PR 1647) that negatively affected performance in The Legend of Zelda: Link's Awakening.

## 1.0.5726 - 2020-11-15
### Fixed
- Fixed a regression introduced in 1.0.5718 (PR 1688) that enabled VR by default. This caused graphical issues in games such as Super Smash Bros. Ultimate when VR mode is not used.

## 1.0.5718 - 2020-11-15
### Added
- Implemented VR rendering in games supported by the Toy-Con VR Goggles.

## 1.0.5709 - 2020-11-15
### Added
- Added a missing error message for ApplicationNotFound.

## 1.0.5708 - 2020-11-15
### Changed
- Changed a menu option to be camel case where it had not been previously.

## 1.0.5707 - 2020-11-15
### Changed
- Stopped the GUI from prompting the user to disable debug features in debug builds.

## 1.0.5705 - 2020-11-15
### Changed
- Migrated project and CI to .NET 5. This update brings across the board improvements to JIT performance.
  - Minor FPS improvements in some games.
  - Significant performance increase in some NVDEC videos, especially on client CPUs that do not have hyperthreading. Up to 130% increase in performance was observed in Super Smash Bros. Ultimate intro video during testing.

## 1.0.5683 - 2020-11-12
### Fixed
- Fixed patch sets toggling for mods.

## 1.0.5682 - 2020-11-12
### Added
- Added an 'Apply' button in the Options menu. This allows setting & saving options without having to close the menu.

## 1.0.5678 - 2020-11-12
### Changed
- Modified size hints for render targets to use "Screen Scissor" instead of viewport 0's width.
  - Fixes a regression in Hyrule Warriors: Age of Calamity Demo cubemaps.

## 1.0.5674 - 2020-11-12
### Added
- Implemented a disk shader cache.
  - Progressively reduces stutter & FPS drops on subsequent play of a game.
  - Optimized shader compile process to be more efficient.

## 1.0.5667 - 2020-11-11
### Fixed
- Fixed a bug that caused Super Mario Odyssey to behave as if it was in handheld mode, even when Docked mode was enabled.

## 1.0.5659 - 2020-11-10
### Fixed
- Do not report unmapped pages as modified to the GPU.
  - Fixes a regression caused by range tracking (PR #1272) that could cause a few games (like Higurashi no Naku Koro ni Hou) to crash.

## 1.0.5655 - 2020-11-09
### Fixed
- Fix a bug that could cause data loss when copying on rendering to a texture.
  - Fixes color bleeding on Luigi's Mansion 3 caused by dynamic resolution change, improves reflections on Mario Kart 8 Deluxe.

## 1.0.5653 - 2020-11-09
### Changed
- Implement ATOM shader instruction and fix offset decoding on the ATOMS shader instruction.
  - Might improve rendering on games using this instruction, although no improvement was observed on games know to use them.

## 1.0.5650 - 2020-11-09
### Changed
- Simplify bindless textures handling.
  - Might cause minor changes to games using bindless textures, such as Super Mario Party.

## 1.0.5644 - 2020-11-08
### Changed
- Un-stubbed & implemented the following IPC calls:
  - nn::apm::IManager (fully implemented)
  - nn::apm::ISession (fully implemented)
  - nn::apm::ISystemManager (partially implemented)
- Fixed some incorrect calls in nn::appletAE::ICommonStateGetter

## 1.0.5643 - 2020-11-08
### Changed
- Modified shader code to use explicit binding points rather than calling the OpenGL 'glGet*Location' functions.
  - Should mildly increase binding performance.

## 1.0.5639 - 2020-11-07
### Fixed
- Update rasterizer discard before texture clears.
  - Fixes shadow trail bug on Xenoblade Chronicles 2.

## 1.0.5636 - 2020-11-06
### Added
- Added a check to ensure GPU commands are in the queue before continuing.
  - Fixes FIFO % being stuck at 50% on some games.

## 1.0.5634 - 2020-11-06
### Changed
- Updated README.md

## 1.0.5629 - 2020-11-06
### Changed
- Enabled expanded logging of NSO files: Module name, Libraries and SDK Version are now logged when they are available. Also cleaned up NsoExecutable class a bit.

## 1.0.5628 - 2020-11-06
### Fixed
- Fixed a regression introduced in 1.0.5584 (PR 1643) that caused the next boot of a just auto-updated emulator to try to launch itself as a game.

## 1.0.5626 - 2020-11-06
### Added
- Added support for single precision constants for double precision operations. No expected changes in any games.

## 1.0.5625 - 2020-11-06
### Changed
- Modified buffer textures to have their data inherited by using the same buffer storage (instead of matching aligned sizes).
  - Fixes a random crash in Hyrule Warriors: Age of Calamity Demo and may improve other games that use buffer textures.

## 1.0.5624 - 2020-11-06
### Fixed
- Corrected the bytes per pixel value being passed. This fixes memory corruption that occurs by too much data being copied in some UE4 games.
  - BRAVELY DEFAULT II Demo and Remothered: Broken Porcelain get further in the boot process, both able to reach the title screen now, before crashing. Other UE4 games may also benefit.

## 1.0.5617 - 2020-11-05
### Fixed
- Increased depth-stencil accuracy by modifying zeta formats to only be valid for depth-stencil render targets. No expected changes in any games.

## 1.0.5611 - 2020-11-05
### Fixed
- Miscellaneous CPU emulation code fix.

## 1.0.5604 - 2020-11-02
### Added
- Added seamless cubemap flag in sampler parameters.
  - Removes hard edges from cubemaps, and specifically improves low resolution cubemaps (used for glossy surfaces). Improvements are visible in Mario Kart 8 Deluxe.

## 1.0.5603 - 2020-11-02
### Changed
- Support resolution scaling on images. Correctly blacklist for SUST. Move logic out of the backend.
  - Fixes normal-map decals in Xenoblade Chronicles: Definitive Edition.
  - Should cause Paper Mario and Dead or Alive to force to 1x/native resolution instead of just breaking.
  - May fix other strange issues related to resolution scaling.

## 1.0.5597 - 2020-11-01
### Fixed
- Fixed compressed to non-compressed texture copy size. No expected changes in any games.

## 1.0.5596 - 2020-11-01
### Changed
- Removed unused texture and sampler pool invalidation code. No expected changes in any games.

## 1.0.5584 - 2020-10-29
### Changed
- Command line arguments are now preserved when the auto-updater restarts Ryujinx. This prevents unexpected/unwanted behavior that could delete files in a custom specified user folder.

## 1.0.5583 - 2020-10-29
### Changed
- Miscellaneous resolution scaling change: now scales the texture size before sending it to the OpenGL backend.
  - Resolution scaling now works on games that present BGRA textures such as Dragon Marked for Death among others.

## 1.0.5580 - 2020-10-28
### Added
- Added scaling for Texture2DArray when using TexelFetch.
  - Fixes resolution scaling in Hyrule Warriors: Age of Calamity Demo.

## 1.0.5579 - 2020-10-28
### Changed
- Implemented a stop-gap solution to avoid sampler conflicts on bindless samplers with the same name. This should suffice until proper bindless texture support is implemented.
  - Improves rendering in Super Mario Party.

## 1.0.5577 - 2020-10-28
### Changed
- Improved motion controls.
  - Reduces input lag.
  - Alt slots now work for paired joycons.
  - Fixes issue with input settings not saving unless default profile is loaded.

## 1.0.5573 - 2020-10-25
### Fixed
- Updated vertex buffer handle null checks to prevent draws with invalid states.

## 1.0.5569 - 2020-10-25
### Fixed
- Miscellaneous transform feedback fixes.
  - Fixes T-pose in SNK Heroines: Tag Team and black grass in Xenoblade Chronicles: Definitive Edition.

## 1.0.5568 - 2020-10-25
### Changed
- Modified ASTC texture data update handling to skip updates if the data did not change.
  - Improves performance on SNK Heroines and potentially other games that use ASTC textures similarly.

## 1.0.5567 - 2020-10-25
### Added
- Implemented CAL and RET shader instructions.
  - Fixes a regression introduced in 1.0.5514 (PR 1609) that could cause a crash during battle in Fire Emblem: Three Houses.

## 1.0.5553 - 2020-10-21
### Changed
- Removed Reflection.Emit's dependency on CPU and Shader projects.
  - These projects are now more readily compatible with any potential future AOT implementations.

## 1.0.5552 - 2020-10-21
### Changed
- Added a missing null check on image binding.
  - Resolves a regression introduced in 1.0.5549 (PR 1625) that could result in a crash.

## 1.0.5549 - 2020-10-20
### Fixed
- Fixed image binding format.
  - Resolves broken fire & ice effects in Kirby Star Allies as well as incorrect dark/black ground in Xenoblade Chronicles Definitive Edition.

## 1.0.5548 - 2020-10-20
### Fixed
- Changed buffer textures to ensure storage is set when binding an image.
  - Fixes Pascal (NVIDIA GTX 10-series) GPUs suffering a driver crash when booting Unreal Engine 4 games. Note: there are remaining issues with UE4 games to be addressed in the future.

## 1.0.5545 - 2020-10-17
### Fixed
- Miscellaneous geometry shader fix. No known changes in games.

## 1.0.5543 - 2020-10-16
### Changed
- Improved texture/buffer modification detection and flushing methods.
  - Fixes missing thumbnail pictures in many games as well as the passport photo on Animal Crossing: New Horizons.
  - Fixes broken logic in Snipperclips/Plus, Pooplers, Shanky: The Vegan's Nightmare and potentially other games that use similar logic.

## 1.0.5525 - 2020-10-13
### Fixed
- Fixed LOP3 (cbuf) shader instruction encoding.
  - Resolves rendering issues on DOOM 64. The game is now playable.

## 1.0.5523 - 2020-10-13
### Changed
- Replaced "Host FPS" counter with GPU Command Queue Load reading "FIFO %".

## 1.0.5522 - 2020-10-13
### Added
- Implemented several 32-bit CPU instructions.
  - Super Mario Galaxy is now bootable inside Super Mario 3D All-Stars.
  - Fixes missing opcode crashes on Dies irae Amantes amentes and Sky Gamblers: Storm Raiders. Note: neither of these games are able to go in-game still, but Sky Gamblers: Storm Raiders now boots, playing music briefly at a black screen.

## 1.0.5517 - 2020-10-13
### Fixed
- Fixed incorrect OpenGL BlendFunc enumeration values
  - The value of some OpenGL BlendFunc values were incorrect.
  - Fixes broken shadows in Super Mario Galaxy, and potentially other games with similar behaviour.

## 1.0.5516 - 2020-10-13
### Fixed
- Fixed output component register ordering on pixel shaders
  - In some instances, the incorrect register was being copied to an output component.
  - Improves rendering in Super Mario Galaxy, and potentially other games with similar behaviour.

## 1.0.5515 - 2020-10-12
### Fixed
- Fixed a error when dual source blend was used.
  - Fixes rendering inside the observatory on Super Mario Galaxy.

## 1.0.5514 - 2020-10-12
### Fixed
- Implemented LEA.HI shader instruction.
  - Fixes corrupted colors on some characters on Super Mario Galaxy (example: Rosalina), and other graphical issues. Might also fix graphical issues on other games.

## 1.0.5513 - 2020-10-12
### Fixed
- Implemented support for constant buffer slot indexing, with the LDC shader instruction.
  - Fixes some 3D models not rendering on Super Mario 3D All-Stars.

## 1.0.5499 - 2020-10-11
### Fixed
- Fixed NVDEC FFMPEG related crash that could occur when frame sizes change.
  - Resolves random crashes in Super Mario 3D All-Stars main menu/launcher. May also fix similar crashes in other games.

## 1.0.5496 - 2020-10-10
### Changed
- Disabled the async buffer in SurfaceFlinger.
  - Fixes a memory corruption on Super Mario All-Stars 3D, which now has improved compatibility but still does not go in-game without modifications. May also fix crashes on other games.

## 1.0.5493 - 2020-10-09
### Added
- Added a confirmation dialog prompt to the user when attempting to close the emulator while a game is being emulated.

## 1.0.5492 - 2020-10-09
### Fixed
- Fixed an issue where attempting to stop emulation while playing an embedded game within a multi-game collection would instead cause emulation to restart.

## 1.0.5485 - 2020-10-02
### Changed
- Improved BRX target detection heuristics.
  - Koi no Hanasaku Hyakkaen now renders properly. This may also potentially affect other games.

## 1.0.5480 - 2020-10-01
### Fixed
- Support 2D array ASTC texture decoding.
  - Fixes black objects on Donkey Kong Country: Tropical Freeze.

## 1.0.5476 - 2020-09-30
### Fixed
- Fixed a bug in GetStream. This function is not currently used but may be used in the future.

## 1.0.5468 - 2020-09-30
### Changed
- Miscellaneous legacy CPU code cleanup.

## 1.0.5459 - 2020-09-29
### Added
- Implemented motion controls.
  - See https://github.com/Ryujinx/Ryujinx/wiki/Ryujinx-Setup-&-Configuration-Guide#motion-controls for a usage guide.

## 1.0.5457 - 2020-09-29
### Changed
- Modified the auto-updater to not notify for an update if the Appveyor package is still building on the website.

## 1.0.5456 - 2020-09-29
### Changed
- Modified one-dimensional texture handling to be instead treated as two-dimensional textures with a height of 1.
  - Fixes fog/mist effects in Monster Hunter Generations Ultimate and potentially other one-dimensional texture situations.

## 1.0.5455 - 2020-09-29
### Added
- Implemented auto-updater functionality.
  - Ryujinx will now check on startup for the latest official master build and prompt the user to download & install it if a new version is found. It can also be performed by clicking Help > Check for Updates.
  - You may disable the 'Check for updates on launch' function in Options> Settings > General tab.

## 1.0.5442 - 2020-09-27
### Added
- Implemented a basic error applet.
  - Fixes crashes in REKT and Ghost Blade HD, both of which are now considered playable.
  - Adds certain necessary functionality for LDN.

## 1.0.5439 - 2020-09-26
### Changed
- Changed texture copy handling to avoid issues with overlapping textures.
  - Fixes a regression introduced in 1.0.5326 (PR 1408), resolving graphical issues in Professor Layton, Snack World, and potentially other games that use OpenGL on the guest.

## 1.0.5428 - 2020-09-25
### Changed
- Isolated more active services to their own threads: SurfaceFlinger processes, HID, and Time services.

## 1.0.5418 - 2020-09-23
### Changed
- Implemented small indexed draws and primitive topology override. This affects graphics emulation for games that use the Vulkan API on the Switch.
  - Enables graphics to be rendered on Turok 2, Doom 64, and other games that use the Vulkan API.
- Miscellaneous minor gpu fixes.

## 1.0.5417 - 2020-09-23
### Changed
- Return "NotAvailable" when no UserChannel data is present.
  - Fixes a crashing regression in Splatoon 2 and Super Kirby Clash (among possible others) introduced in 1.0.5396 (PR 1560).

## 1.0.5414 - 2020-09-23
### Changed
- Audio renderer services are now processed in a separate thread.
  - Fixes audio stutter in certain conditions introduced in 1.0.5402 (PR 1447).

## 1.0.5402 - 2020-09-21
### Changed
- This is part 1 of an intended 4 part IPC refactor. Part 1: Explicit IPC Servers to match Horizon IPC implementation and miscellaneous fixes.
  - Fixes Ryujinx application hang on certain games when emulation is stopped or when the application is commanded to exit.

## 1.0.5398 - 2020-09-21
### Fixed
- Fixed a texture bug revealed by 1.0.5326 (PR 1408).
  - Resolves graphical regressions in Hatsune Miku: Project DIVA Mega mix and a few other games.

## 1.0.5396 - 2020-09-20
### Added
- Implemented basic multi-program support.
  - Adds basic support for loading multiple NCA's. Improves support for Super Mario 3D All-Stars. 

## 1.0.5395 - 2020-09-20
### Changed
- Align register index between output targets on fragment shaders
  - Fixes behaviour in certain games where components would be incorrectly copied to fragment shader outputs. Improves Turok 2, and potentially other Vulkan-based games. 

## 1.0.5391 - 2020-09-19
### Added
- Stubbed/implemented ListQualifiedUsers and SetTouchScreenConfiguration calls.
  - Fixes missing service crashes in Clubhouse Games: 51 Worldwide Classics, Dr. Kawashima's Brain Training, Cyber Protocol, Bulletstorm: Duke of Switch Edition, Catherine Full Body, Truck & Logistics Simulator, CONTRA: ROGUE CORPS, Warhammer 40,000: Space Wolf, Borderlands 2: Game of the Year Edition, Our Two Bedroom Story, Grandia HD Collection, XCOM 2 Collection, Kissed by the Highest Bidder, Love Letter from Thief X, Baldur's Gate and Baldur's Gate II: Enhanced Editions, Planescape: Torment and Icewind Dale: Enhanced Editions, Psikyo Shooting Stars Alpha, Psikyo Shooting Stars Bravo, LA-MULANA 1&2, and possibly other games that are not yet tested in the Ryujinx game compatibility list.

## 1.0.5390 - 2020-09-19
### Changed
- Moved the "Open Logs Folder" function/button out from the application's Settings window and instead placed it under the main window File > menu.

## 1.0.5389 - 2020-09-19
### Added
- Stubbed/implemented GetCompletionEvent and AddPlayHistory calls.
  - Fixes missing service crash in Worms W.M.D.

## 1.0.5388 - 2020-09-19
### Added
- Stubbed several Begin/EndBlockingHomeButton calls.
  - Fixes network related crashes in ARMS.

## 1.0.5387 - 2020-09-19
### Added
- Stubbed SetShimLibraryVersion service call.
  - Fixes missing service crash in Puzzle Book.

## 1.0.5386 - 2020-09-19
### Fixed
- Fixes stack overflow crash in a few games, including Blaster Master Zero 2 and Terraria.

## 1.0.5383 - 2020-09-19
### Changed
- JIT optimization: Reorder blocks placing cold blocks at the end of the function.
  - Might improve speed of some games slightly.

## 1.0.5381 - 2020-09-19
### Fixed
- Better viewport flipping method.
  - Fixes upside down screen on some games on AMD, Intel and old NVIDIA GPUs. Example: Fire Emblem Three Houses on AMD.
- Better depth mode detection method.
  - Fixes lighting issues in a few games, including Zelda Link's Awakening and Burnout Paradise Remastered.

## 1.0.5374 - 2020-09-19
### Fixed
- Fixes threshold for control stick buttons reported to games.

## 1.0.5346 - 2020-09-12
### Fixed
- Fixes debug Config.json using resolution scaling 2x by default.

## 1.0.5341 - 2020-09-11
### Changed
- Miscellaneous CPU emulation code optimization.

## 1.0.5327 - 2020-09-10
### Fixed
- Allow swizzles to match with "undefined" components
  - Fixes motion blur and depth of field in Burnout Paradise.

## 1.0.5326 - 2020-09-10
### Fixed
- Write-back texture data from memory when it falls out of the cache, and perform untracked buffer write-back.
  - Fixes random texture corruption in Super Mario Odyssey (example: Black squares on Sand Kingdom).
  - Fixes black screen on Mario Kart 8 Deluxe in some courses.
  - Reduces or completely fix vertex explosions in some Unity games.
  - Improves performance of games that performs buffer copies (such as aforementioned Unity games, may also give a small boost to Pokémon games).

## 1.0.5306 - 2020-09-06
### Changed
- Miscellaneous CPU emulation code optimization.

## 1.0.5305 - 2020-09-06
### Fixed
- Fixed issue with music playing on only the left channel in several games using REV8 including Fairy Tail, SEGA AGES Sonic the Hedgehog 2, Family Mysteries: Poisonous Promises, and Harukanaru Toki no Naka de 7.

## 1.0.5292 - 2020-09-05
### Changed
- Removed redundant sentence in README.MD. No emulator code changes.

## 1.0.5271 - 2020-09-01
### Changed
- Updated LibHac to version 0.12.0. General improvements to system stability and backend file system fixes & enhancements.
  - Support reading NCA0 files and decrypted NCAs.
  - Improves the performance of some save data operations when large numbers of save data exist.

## 1.0.5270 - 2020-09-01
### Fixed
- Miscellaneous CPU code fixes.
  - Resolves a PPTC related crash during PPTC compilation.

## 1.0.5269 - 2020-09-01
### Fixed
- Miscellaneous shader instruction fixes.
  - Resolves incorrect dithering pattern in Super Mario Odyssey.

## 1.0.5266 - 2020-09-01
### Changed
- Reworked in-application user error prompts regarding keys & firmware to be more meaningful to the end user.
  - Replaces KEYS.MD pop-up with a more appropriate message including a link to the setup guide.

## 1.0.5264 - 2020-09-01
### Fixed
- Fixed a regression with texture compatibility checks introduced in build 1.0.5258 (PR 1482)

## 1.0.5258 - 2020-08-31
### Changed
- Miscellaneous GPU code refactoring/improvement.

## 1.0.5256 - 2020-08-31
### Changed
- Miscellaneous CPU code optimization.

## 1.0.5255 - 2020-08-31
### Added
- Implemented fixed point variants Scvtf_S_Fixed & Ucvtf_S_Fixed with Tests.
  - Resolves missing opcode errors in a particular Switch homebrew application.

## 1.0.5251 - 2020-08-30
### Changed
- Removed the unused Ryujinx.Debugger project.

## 1.0.5250 - 2020-08-30
### Added
- Ryujinx now allows launching with custom data directories i.e. "portable mode"

## 1.0.5249 - 2020-08-30
### Changed
- Cleaned up the FUNDING.yml file

## 1.0.5248 - 2020-08-30
### Changed
- Cleaned up and updated the readme file.
  - No emulator code changes.

## 1.0.5246 - 2020-08-29
### Fixed
- Fixed a page count calculation regression introduced in 1.0.4453 (PR 856).
  - Resolves a bug found in deko3d homebrew. There are no known games affected by the bug or this fix.

## 1.0.5239 - 2020-08-27
### Fixed
- Fixed inverted downmixing of center and LFE channels.
  - Resolves missing background music in Mario Tennis Aces, missing voices in Fire Emblem: Three Houses and Resident Evil: Revelations, and other 
 missing audio in similarly affected games. 

## 1.0.5221 - 2020-08-23
### Changed
- HID now allows reconfiguration of controllers during runtime! No need to restart emulation.
- Controller Applet now supports multiple controllers
  - Mario Tennis Aces console multiplayer now works properly. Other games that had similar issues with the controller applet should also be working now.
- Controller Applet now displays a Message dialog indicating config issues if any, and waits for user to correct them.
- HID now ignores Handheld config when Docked mode is enabled
- Auto-reassignment is dialed back (wasn't assigning valid configs most of the time anyway) to rely more on Controller Applet.
- Fun change: Adds official LED patterns to Player IDs
- Misc change: Hotkey toggles (such as Vsync) now only work when Emu window is focused.
- Controller Setup Window now only shows valid options for respective types e.g. prevents setting up Pro Controller to Handheld

## 1.0.5200 - 2020-08-19
### Fixed
- Fixed some build warnings and debug asserts caused by uninitialized fields on the VP9 decoder.
  - Does not affect gameplay or performance in any way.

## 1.0.5191 - 2020-08-18
### Added
- Implemented IManagerForApplication calls and IAsyncContext.
  - Fixes missing service crashes in many games, but nearly all of those games need further services implemented before they become bootable/playable.

## 1.0.5190 - 2020-08-18
### Changed
- Implemented software surround downmixing.
  - Fixes a crash when no audio renderer was created when stopping emulation.
- Disables support of 5.1 surround on OpenAL backend as Ryujinx cannot currently detect whether the hardware directly supports it.

## 1.0.5182 - 2020-08-17
### Changed
- Implemented all Switch audio renderer functions (code name Amadeus).
  - Resolves myriad audio issues, including: garbled audio in nearly every game that uses audren, softlock in Splatoon 2, slowness in NVDEC videos on Unity titles, loud effects that should be soft, super slow sounding audio during full speed gameplay, etc.  

Known issues: 
- Fire Emblem: Three Houses is missing voices in videos.
- Games that utilize two simultaneous audio renderers will likely have issues until the audio out interface is rewritten; Crash Team Racing is the only known game to suffer from this. 

## 1.0.5177 - 2020-08-14
### Added
- Added missing depth-color conversions in CopyTexture.
  - Resolves an openGL error message being spammed, and fixes the broken blur and performance regressions in Zelda: Link's Awakening after BGRA support was added. Note: there are still additional graphical glitches in this game.

## 1.0.5175 - 2020-08-13
### Fixed
- The Purge PPTC cache option now purges all versioned PPTC caches for a particular game; previously it was only purging the PPTC cache for the currently selected game version e.g. 1.0.3.

## 1.0.5173 - 2020-08-13
### Fixed
- Fixed MacroJIT SubtractWithBorrow Alu Reg Operation.
  - Resolves black screen & memory leak issues with Duke Nukem 3D: 20th Anniversary World Tour (and possibly other games), and a crash on launch in Waifu Uncovered. 

## 1.0.5171 - 2020-08-12
### Added
- Added VFMA/VFMS instructions.
 - Fixes missing opcode crashes on Duke Nukem 3D: 20th Anniversary World Tour, STURMWIND EX, Cabela's: The Hunt - Championship Edition, and Goat Simulator.
### Changed
- Fixed VCVT_FI & VCVT_RM. Added tests for VCVT_FI. Updated VRINT_RM & VRINT_Z.
  - Fixes missing graphics in several 32-bit titles including (but not limited to) SamuraiAces, and Duke Nukem 3D: 20th Anniversary World Tour.

## 1.0.5167 - 2020-08-12
### Fixed
- Fixed the InitializeBluetoothLe call which previously did not return any event handle.

## 1.0.5155 - 2020-08-09
### Changed
- Changed default audio backend to be OpenAL by default. If OpenAL is not found, it will default to SoundIO.
  - Resolves audio renderer crashes due to Dummy being selected by default.

## 1.0.5152 - 2020-08-09
### Fixed
- Incremented PPTC version, which was missed in 1.0.5144 (PR 1433).

## 1.0.5144 - 2020-08-08
### Fixed
- Miscellaneous CPU emulation fixes.

## 1.0.5143 - 2020-08-08
### Added
- Forwarded OpenSaveDataInfoReaderOnlyCacheStorage call to OpenSaveDataInfoReaderWithFilter.
  - Fixes a missing service crash in Mortal Kombat 11. The game now boots to the title screen.

## 1.0.5142 - 2020-08-07
### Added
- Added issue templates on the Ryujinx GitHub site. No emulator code was changed.

## 1.0.5140 - 2020-08-07
### Changed
- Renamed openGL debug logging option "performance" to "slowdowns" to reduce the likelihood of an end user, believing there to be some sort of associated performance gain in the emulator, errantly enabling the option.

## 1.0.5138 - 2020-08-06
### Changed
- Silenced several build warnings (for those who build their own version of Ryujinx) and performed minor code cleanup.

## 1.0.5131 - 2020-08-04
### Changed
- Miscellaneous CPU emulation code optimization. There should not be any noticeable changes in emulator performance.

## 1.0.5126 - 2020-08-03
### Changed
- Rewrote the logger to optimize operation and reduce unnecessary overhead. Also removed SendVibrationXXX logs from standard output; they are now only present if debug logging is enabled.

## 1.0.5123 - 2020-08-02
### Added
- Implemented a Macro JIT.
  - Improves the speed of GPU Macro execution by recompiling code on-demand; as a result, minor speed improvements may be seen in games that use instanced draws.

## 1.0.5122 - 2020-08-02
### Added
- Implemented software keyboard GTK frontend. 
  - Enables the user to enter a custom player name when prompted instead of having the default "Ryujinx" name hardcoded in, as well as input custom text any time the user is prompted throughout the game play experience.

## 1.0.5119 - 2020-08-02
### Added
- Facilitated OpenGL debug logging that can be configured via the GUI. This is for development use only.

## 1.0.5115 - 2020-08-01
### Added
- Implemented IServiceCreator::GetPlayHistoryRegistrationKey call.
  - Fixes missing service crashes on Diablo III: Eternal Collection, BLAZBLUE CENTRALFICTION, The Escapists 2, and other games that utilize this call.

## 1.0.5105 - 2020-07-31
### Added
- Added stub for ReadSaveDataFileSystemExtraDataWithMaskBySaveDataAttribute call.
  - Fixes missing service crash in Animal Crossing: New Horizons 1.4.0; "ignore Missing Services" no longer needs to be enabled.

## 1.0.5094 - 2020-07-30
### Fixed
- Fixed WMI exception errors on startup in edge cases e.g. where the WMI service is not running, etc.

## 1.0.5088 - 2020-07-30
### Changed
- Changed logging to print the guest stack trace on several crash conditions, which will provide necessary troubleshooting information.

## 1.0.5087 - 2020-07-29
### Changed
- Refactored shader translator ShaderConfig and reduced number of out args.
  - Improves code without changing any functionality.

## 1.0.5086 - 2020-07-29
### Changed
- Miscellaneous CPU emulation code optimization.

## 1.0.5072 - 2020-07-28
### Fixed
- Fixed a shader regression on Intel iGPUs (and possibly AMD GPUs) by reverting varying layout changes introduced in 1.0.4937 (PR 1370). NOTE: transform feedback is not going to work on Intel iGPUs in Windows.

## 1.0.5071 - 2020-07-28
### Added
- Implemented alpha test using legacy functions using an OpenGL compatibility profile. This will bridge the gap until alpha test is re-implemented via pixel shaders later on once a disk shader cache exists in Ryujinx.
  - Fixes alpha test issues on games including Mega Man 11 (black eyes, etc.).

## 1.0.5070 - 2020-07-28
### Added
- Implemented VIC BGRA output surface format.
  - Fixes swapped/incorrect colors during video decoding on games requiring it, including The Caligula Effect.

## 1.0.5049 - 2020-07-26
### Added
- Stubbed several eShop related calls.
  - Fixes related missing service crashes on Pokémon Café Mix, Dragon Quest XI, Dead by Daylight, Ninjala, Super Kirby Clash, and a few others.

## 1.0.5048 - 2020-07-26
### Added
- Implemented the following calls of IAudioInManager: ListAudioIns, ListAudioInsAUuto, ListAudioInsAutoFiltered.
  - Fixes related missing service crashes on 15+ games including Crysis Remastered, Torchlight 2, multiple Borderlands games, Baldur's Gate and Baldur's Gate II, Ion Fury, and Bioshock 2 Remastered.

## 1.0.5047 - 2020-07-26
### Changed
- Polygon offset clamp value is now set by the game if the host supports it. Should not affect any games.

## 1.0.5044 - 2020-07-25
### Added
- Implemented BGRA texture support.
  - Fixes incorrect texture colors (often manifesting as blue skin/blue tint issues) on affected games including (but not limited to) Valkyria Chronicles 4, Resident Evil 4, Onimusha Warlords, and Memories Off ~ Innocent Fille ~.

## 1.0.5034 - 2020-07-25
### Fixed
- Incremented PPTC version, which was missed in 1.0.5021 (PR 1410).

## 1.0.5030 - 2020-07-25
### Changed
- GPU memory access related code cleanup.

## 1.0.5021 - 2020-07-24
### Changed
- Minor CPU emulation fixes and code cleanup. 

## 1.0.5011 - 2020-07-23
### Added
- Updated LibHac to version 0.11.3.
  - Removes the timeout when deleting files from the local file system.

## 1.0.5010 - 2020-07-23
### Changed
- Implemented GPFifo and made other changes and improvements to GPFifoClass and GPFifo semaphore implementation, respectively.
- Added a fast path for guest constant buffer updates.
  - Brings significant performance boosts to games such as Diablo III: Eternal Collection that make heavy use of the functionality. 

## 1.0.5004 - 2020-07-23
### Fixed
- Fixed full-screen toggle issues.

## 1.0.5003 - 2020-07-23
### Added
- Implemented GetIndirectLayerImageRequiredMemoryInfo call from vi service.
  - Fixes missing service crashes in Dark Souls Remastered and God Eater 3.

## 1.0.5000 - 2020-07-21
### Added
- Implemented/stubbed some calls to the am service.
  - Fixes crashes in Daemon X Machina, Jump Rope Challenge, Fate/EXTELLA LINK, FIFA 19/20, Super Kirby Clash, and several other games.

## 1.0.4987 - 2020-07-20
### Changed
- Improved the display and sort order of time zones in Options > Settings > System tab.

## 1.0.4985 - 2020-07-20
### Changed
- Reconfigured audio backend GUI to select OpenAL by default (if installed), and Dummy as the fallback.
   - Fixes the inability to save any emulator settings until the audio backend had been selected.

## 1.0.4981 - 2020-07-20
### Changed
- Fixed GL errors related to Point size, and implemented more Point parameters.
   - Fixes some graphics effects in Super Mario Odyssey.

## 1.0.4980 - 2020-07-20
### Fixed
- Fixed an issue with IDeliveryCacheProgressService GetEvent introduced in 1.0.4948 (PR 1362).
   - Fixes a regression in Super Smash Bros. Ultimate.

## 1.0.4969 - 2020-07-19
### Fixed
- Implemented a small part missing from 1.0.4964 (PR 1397), now ensuring that all HLE ipc sessions will be disposed when needed.

## 1.0.4964 - 2020-07-19
### Changed
- Improved implementation of CreateTransferMemory and CloseHandle syscalls.
- Fixed session services not being disposed.

## 1.0.4963 - 2020-07-19
### Added
- Added VBIC, VTST, and VSRA 32-bit instructions.
  - Fixes missing opcode crashes in several 32-bit games.

## 1.0.4957 - 2020-07-17
### Changed
- No longer prints guest stack trace for svcBreak debug calls.
  - Fixes issues on some games that call svcBreak with the debug flag set.

## 1.0.4952 - 2020-07-17
### Fixed
- Miscellaneous ARM32 instruction fixes.
  - Fixes black screen issue on some 32-bit games.

## 1.0.4948 - 2020-07-16
### Changed
- Updates the WaitSynchronization syscall implementation to match what the kernel does. Should not affect any games.

## 1.0.4947 - 2020-07-16
### Added
- Added Vadd and Vsub Wide CPU instructions.
 - Fixes missing opcode crashes in Duke Nukem 3D: 20th Anniversary World Tour and other games.

## 1.0.4946 - 2020-07-16
### Changed
- Improve kernel IPC related syscalls. Should not affect any games.

## 1.0.4945 - 2020-07-16
### Fixed
- Fixed resource limit reserve taking too long.
  - Fixes games that suffered from the following error on boot: HLE.HostThread.0 KernelSvc PrintResult: SetHeapSize64 returned error ResLimitExceeded.

## 1.0.4941 - 2020-07-15
### Fixed
- Force transform feedback rebind after buffer modifications
  - Fixes grass on XC2 and possibly resolves TFB issues in other games.

## 1.0.4938 - 2020-07-15
### Fixed
- Corrected a decode exception condition introduced in 1.0.4725 (PR 1298).

## 1.0.4937 - 2020-07-14
### Added
- Implemented partial transform feedback support.
  - Fixes grass in Xenoblade Chronicles: Definitive Edition and resolves some TFB-related issues in other games.

## 1.0.4936 - 2020-07-14
### Fixed
- Fixes a crash involving the loading of mods when launching unpacked games.

## 1.0.4921 - 2020-07-13
### Changed
- Modified depth stencil format copy compatibility check to check for equivalent color formats.
  - Fixes broken fog on Pokémon Sword/Shield and Super Mario Odyssey.

## 1.0.4920 - 2020-07-13
### Changed
- Miscellaneous CPU instruction additions and fixes.
  - Fixes issues in FATE/Extella and improves behavior in Snipperclips/Snipperclips Plus.

## 1.0.4918 - 2020-07-13
### Fixed
- Miscellaneous CPU instruction optimizations.
  - Fixes issues in Monster Hunter (all versions) and Ni No Kuni (needs other instructions)

## 1.0.4916 - 2020-07-13
### Fixed
- Resolved a JIT issue where operand assignments were not getting cleaned up.

## 1.0.4914 - 2020-07-13
### Fixed
- Corrected a bug introduced in 1.0.4891 (PR 1359).

## 1.0.4909 - 2020-07-12
### Changed
- Updated README.md.

## 1.0.4906 - 2020-07-11
### Added
- Implemented initial support for FMV/in-game videos (NVDEC).

## 1.0.4902 - 2020-07-10
### Fixed
- Corrected bug introduced in 1.0.4893 (PR 1358).

## 1.0.4893 - 2020-07-10
### Changed
- Miscellaneous CPU optimization.

## 1.0.4891 - 2020-07-10
### Changed
- Miscellaneous CPU optimization.

## 1.0.4889 - 2020-07-10
### Added
- Implemented logical operation registers & functionality.
  - Fixes interior lighting volumes in Xenoblade Chronicles 2 and Xenoblade Chronicles: Definitive Edition.

## 1.0.4880 - 2020-07-09
### Added
- Implemented modding support based on Atmosphere's implementation.

## 1.0.4876 - 2020-07-08
### Fixed
- Resolved issue where games were crashing on launch in Windows 7 after enabling PPTC.

## 1.0.4864 - 2020-07-06
### Added
- Added resolution scaling with GUI-configurable ratio.

## 1.0.4847 - 2020-07-04
### Changed
- Added support for command 10104 & 10105 and updated naming of the old variants to match Switchbrew.
  - Fixes crash in Animal Crossing: New Horizons 1.3.0

## 1.0.4829 - 2020-07-03
### Changed
- Reintroduced SoundIO as a fallback backend of OpenAL if OpenAL is not found.

## 1.0.4827 - 2020-07-03
### Changed
- Fixed compilation warnings.
- Utilize new LibHac APIs for executable loading.

## 1.0.4826 - 2020-07-03
### Added
- Partially implemented LEA shader instruction.
- Extended bindless texture elimination optimization.

## 1.0.4825 - 2020-07-03
### Fixed
- Fixed copy from a buffer to a 3D texture when used for linear to block linear conversion.
  - Improves rendering in Persona 5 Scramble and similar games.

## 1.0.4824 - 2020-07-03
### Changed
- Game list reloads now only occur if a configuration change to game directories has been made.

## 1.0.4823 - 2020-07-03
### Added
- GUI update: it is now possible to choose the audio backend. 
  - The audio backend is set to OpenAL by default.

## 1.0.4822 - 2020-07-03
### Added
- Implemented new GUI options for managing PPTC cache files on a per-game basis.

## 1.0.4821 - 2020-07-03
### Added
- GUI update: it is now possible to add multiple game directories at once.

## 1.0.4820 - 2020-07-03
### Added
- Stubbed nifm IRequest GetAppletInfo to be consistent with current GetResult implementation.
  - Fixes crash associated with unimplemented nifm IRequest on at least 31 games.

## 1.0.4819 - 2020-07-03
### Added
- Inline index buffer data is now supported.
  - Fixes black screen issues on NinNin Days and other OpenGL games.

## 1.0.4818 - 2020-07-03
### Fixed
- Fixed compute restore of previous shader state.
  - Improves lighting issues on a specific subset of games including Zelda: Link's Awakening.

## 1.0.4817 - 2020-07-03
### Fixed
- Fixed an issue with syncpoint implementation that could cause a deadlock in a specific scenario.

## 1.0.4816 - 2020-07-03
### Fixed
- Fixed an issue where bsd:u read was not writing in the IPC output buffer.

## 1.0.4796 - 2020-07-01
### Changed
- Removed dummy LLE project from Github

## 1.0.4767 - 2020-06-26
### Changed
- Games list GUI changes:
  - Sort-by method is now persistent across application restarts.
  - Removed unused SaveDataPath to speed up game list loading.
  - Vertical scrollbar position now resets to the top when titles finish loading.

## 1.0.4761 - 2020-06-23
### Added
- Added VPMIN, VPMAX, VMVN (register).
### Fixed
- VMVN (immediate) has been renamed from VMVN_I to VMVN_II to make way for the integer variant; it has also been fixed to use BitwiseNot rather than xor the input with itself.



## 1.0.4759 - 2020-06-23
### Changed
- Import DLC title key from ticket when loading into content manager.
  - Fixes crash due to DLC failing to decrypt.
- Removed profiled build task from Appveyor.
  

## 1.0.4753 - 2020-06-22
### Added
- Implemented DLC management window.
  - DLC is now fully supported and able to be managed through the GUI.

## 1.0.4752 - 2020-06-22
### Fixed
- Copy the value of InputConfig to a new array before iterating. 
  - Fixes a rare exception crash. 

## 1.0.4751 - 2020-06-22
### Fixed
- Fixed regression caused by wrong SB descriptor offset.
  - Fixes crashes introduced in PR 924 on Tokyo Mirage Sessions.

## 1.0.4750 - 2020-06-22
### Changed
- Update NRR related structures to match latest public research.

## 1.0.4740 - 2020-06-20
### Added
- Implemented aoc:u
  - Supports loading AddOnContent - GUI to be implemented separately.

## 1.0.4739 - 2020-06-20
### Changed
- Updated README.md file on Github.
  - No Ryujinx code changes.

## 1.0.4728 - 2020-06-18
### Fixed
- Incremented PTC version
  - Hotfix for previous build: fixed PTC cache not being rebuilt (this is required, as part of the JIT was changed).

## 1.0.4725 - 2020-06-17
### Changed
- Branch cleanup: added exit blocks to reduce redundant tail continues; 
  - May slightly improve performance for some games.
  
## 1.0.4709 - 2020-06-16
### Added
- New Feature Addition: Profiled Persistent Translation Cache 
  - Reduces game load times by up to 70% after cache has been generated: two consecutive launches to title screen or beyond, then improvements are realized permanently on third launch and any future launches.
  - This option must be enabled in Options > Settings > System > Enable Profiled Persistent Translation Cache.

## 1.0.4697 - 2020-06-14
### Fixed
- Fixed an issue where part of the VABS instruction would be parsed as an input register. 
  - Resolved a particular DEADLY PREMONITION Origins missing opcode error; the instruction was not missing but was instead parsed incorrectly. 

## 1.0.4696 - 2020-06-14
### Changed
- LayoutConverter has separate optimizations for LinearStrided and BlockLinear. MethodCopyBuffer now determines the range that will be affected, and uses a faster per pixel copy and offset calculation. 
  - This should increase performance on Nintendo Switch Online: NES and Super NES games, as well as mitigate dropped frames during large black screen (nvdec) videos.

## 1.0.4687 - 2020-06-09
### Changed
- Interacting with the console window no longer affects the emulation.
  - This can reduce cases where the game deadlocks or crashes because the console is in Select mode or is manually scrolled.

## 1.0.4683 - 2020-06-06
### Changed
- Stubbed ssl ISslContext: 4 (ImportServerPki) service.
  - Fixed missing service crashes on Minecraft Dungeons and Rocket League.

## 1.0.4682 - 2020-06-05
### Added
- Added Pclmulqdq intrinsic
  - Implemented crc32 in terms of pclmulqdq, which improves performance in some games when performing data integrity verification.

</details>