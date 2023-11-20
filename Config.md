
# bugfixes

* **fix_display_list_delete**<br>Fixes graphical glitches that happen after recovering from a game crash, caused by world renderer display lists getting deleted but never reallocated. From 1.12. [default: true]
* **fix_double_eat**<br>Fixes an extra food item sometimes getting silently consumed (MC-849) [default: true]
* **fix_entity_tracking**<br>Backports most of https://github.com/MinecraftForge/MinecraftForge/pull/5160, a patch that fixes minecarts duplicating and vanishing. [default: true]
* **fix_forge_chat_link_crash**<br>Fixes crash when certain invalid URLs appear in chat.<br>Compatibility note: Not compatible with `fixUrlDetection` in Hodgepodge 1.6.14 and higher, which does the same (this feature will be disabled). [default: true]
* **fix_heightmap_range**<br>Fixes heightmap calculation not including the top layer of 16x16x16 regions, causing lighting errors (MC-7508)<br>Compatibility note: Not compatible with LUMINA, which ostensibly accomplishes the same thing (this feature will be disabled). [default: true]
* **fix_intel_rendering**<br>Fixes rendering bug that causes the entire screen to get filled with a single color when using Intel drivers. Thanks to PheonixVX and TheMasterCaver for identifying the reason. [default: true]
    * **useAlternateIntelRenderingFix**<br>Fix the rendering issue in an alternate, more intrusive way, which is how the fix was originally prescribed. Try enabling this if the issue still happens. [default: false]
* **fix_small_entity_swim**<br>Fixes bug in entity swimming code resulting in small entities (ones with hitboxes less than 0.8 units tall, such as DMod's foxes) being prone to drowning. [default: true]
* **forge_fix_logger_class_loading_error**<br>Fixes the NoClassDefFoundError that can occur when FML logs an exception originating from a coremod, losing the original exception in the process. This ostensibly happens due to a bug in the version of log4j that 1.7.10 ships with. [default: true]
* **gui_click_sound**<br>Fixes click sounds not playing in guis with scroll bars (e.g. the video settings screen). [default: true]
* **restore_travel_sound**<br>Restore interdimensional travel sound (travel.ogg). Fixes MC-233, fixed in 1.9 [default: true]

# diagnostics

* **detect_data_watcher_id_conflicts**<br>Emit warning when a mod registers a typed DataWatcher object in an already occupied ID slot (vanilla only warns in the typeless registration method). [default: true]
    * **detectDataWatcherIdConflictCulprit**<br>Keep track of all registration stack traces, and print which ones conflict. Off by default because it adds some overhead to DataWatcher object registration. [default: false]
* **enhance_map_storage_errors**<br>Makes MapStorage's errors more informative. [default: true]

# optimizations

* **exclude_library_transformation**<br>Exclude libraries from being transformed. Speeds up startup slightly. This will break any mods that try to transform these libraries, though that's fairly unlikely. [default: true]
    * **excludeLibraryTransformationPackages**<br>Packages that should be added as class transformer exclusions.<br>(This list will be reset every time the config is loaded if the first element is ':resetOnLoad') [default: [:resetOnLoad], [com.google.gson.], [joptsimple.], [io.netty.], [gnu.trove.], [kotlin.]]
* **fast_default_resource_pack**<br>Cache the folders contained in DefaultResourcePacks. Makes the biggest difference in dev environments and on slow file systems (looking at you Windows). [default: true]
* **fast_folder_resource_pack**<br>Cache the file paths contained in folder resource packs. Eliminates the immense slowdown they add to the loading of large modpacks. [default: true]
* **forge_fast_deobfuscation_remapper**<br>Reduces the unnecessary work FMLDeobfuscationRemapper does when we are in a deobfuscated (i.e. development) environment. [default: true]
* **forge_fast_progress_bar**<br>Don't update progress bar on steps. Only active if splash is disabled. [default: true]
* **forge_fast_step_message_strip**<br>Don't strip unusual characters from bar step messages. Only active if splash is disabled. [default: true]
* **forge_fast_wildcard_transformers**<br>Makes Forge's wildcard class transformers (FluidIdTransformer and SideTransformer) more efficient. Might break mods that interact with the transformer list. [default: true]
* **forge_mod_discoverer_skip_known_libraries**<br>Skip over known libraries during Forge mod discovery. From Forge 1.12 (added in 1.9) [default: true]
* **jar_discoverer_cache**<br>Cache jar discoverer results (and fix a memory leak as a nice bonus).<br>Compatibility note: Not compatible with `jarDiscovererMemoryLeakFix` in FoamFix, which is a subset of this fix (we will attempt to disable their feature - if this fails, this feature will be disabled). [default: true]
    * **jarDiscovererCacheMaxAge**<br>Maximum age (in runs) of elements in cache. If an element hasn't been used for more than this many runs, it will be discarded. Set to -1 for no limit. [range: -1 ~ 2147483647, default: 8]
* **mods**<br>
    * **fc_optimize_texture_upload**<br>Removes the call to GL11#getInteger in FastCraft's texture upload handler during texture stitching and uses a cached value instead. Fixes the slowness of texture stitching that happens when OptiFine and FastCraft are both present, and mipmapping is enabled. [default: true]
    * **of_optimize_world_renderer**<br>Replaces the reflection OptiFine uses to access Forge methods in WorldRenderer#updateRenderer with direct calls to those methods. Small speedup during chunk updates. [default: true]
* **optimize_get_pending_block_updates**<br>Optimizes WorldServer#getPendingBlockUpdates. Speeds up chunk unloading.<br>Compatibility note: Not compatible with OptiFine, which does the same thing (this feature will be disabled). [default: true]
* **tcp_no_delay**<br>Sets TCP_NODELAY to true, reducing network latency in multiplayer. Works on server as well as client. From Minecraft 1.12 (added in 1.8.1). [default: true]
* **transformer_cache**<br>Enable class transformer cache. [default: true]
    * **transformerCacheMode**<br>The type of transformer caching to use.<br>* LITE: Cache individual transformations of select transformers. Reduces startup time. Safe.<br>* FULL: Cache the entire transformer chain. Reduces startup time further, but breaks with many mods. [default: LITE]
    * **full**<br>Options for the full caching class transformer. (only appliable if it's enabled)
        * **badClasses**<br>Sometimes caching classes can cause problems. Classes in this list will not be cached.<br> [default: net.eq2online.macros.permissions.MacroModPermissions]
        * **badTransformers**<br>Comma-separated list of transformers for which the view of the transformer chain should be restored.<br><br>The caching class transformer replaces the transformer chain with just itself. This creates conflicts with certain other transformers which also access the transformer chain, which can result in the game crashing.<br>To solve this, our transformer will restore the view of the transformer chain while these transformers are running.<br><br>How to find bad transformers? If you see another transformer's name in your crash log, or see its name in one of the iterator stack traces printed in debug mode, adding it to this list may solve the problem.<br> [default: org.spongepowered.asm.mixin.transformer.Proxy,appeng.transformer.asm.ApiRepairer,com.mumfrey.liteloader.transformers.ClassOverlayTransformer+]
        * **modFilesToIgnore**<br>Comma-separated list of mod files to ignore modifications of when deciding if a cache rebuild should be triggered.<br>If your cache keeps getting rebuilt even though you haven't changed any mods, look for deranged mod files and add them to this list. [default: CMD files.jar]
        * **recentCacheSize**<br>Cached class bytecode is removed from memory after being used, but the most recent N are kept around because the same class is often transformed more than once. This option sets the value of that N.<br>(Set to -1 to keep class bytecode in RAM forever) [range: -1 ~ 2147483647, default: 512]
        * **verbosity**<br>* 0: Only print the essential messages.<br>* 1: Print when the cache gets saved.<br>* 2: Debug mode. Turn this on to log a bunch of stuff that can help find the cause of a crash. [range: 0 ~ 2, default: 1]
    * **lite**<br>Options for the lite caching class transformer. (only appliable if it's enabled)
        * **lateLiteTransformerCache**<br>Initialize later using a safer method. Might improve compatibility at the cost of not caching early transformations. [default: false]
        * **liteTransformerCacheMaxSizeMB**<br>Maximum size (in MB) of cache. If the cache grows larger than this, the least recently used entries will be discarded. Set to -1 for no limit. [range: -1 ~ 2147483647, default: 128]
        * **transformersToCache**<br>Canonical class names of the transformers that should be cached. [default: [cpw.mods.fml.common.asm.transformers.DeobfuscationTransformer], [codechicken.core.asm.MCPDeobfuscationTransformer], [net.minecraftforge.classloading.FluidIdTransformer], [cpw.mods.fml.common.asm.transformers.SideTransformer], [cpw.mods.fml.common.asm.transformers.TerminalTransformer]]
        * **useDiffsInTransformerCache**<br>Only store the difference made by a transformation rather than the entire result.<br>Greatly reduces cache size (by ~40-70%) but makes transformation slightly (~25%) slower in the cached case and ~50-100% slower when the cache is first created.<br>Disable this if you want to maximize speed at the cost of increased disk and memory usage. [default: true]

# tweaks

* **clamp_far_plane_distance**<br>If enabled, the distance of the view fustrum's far plane will be clamped above `minFarPlaneDistance`. Setting it to 180 or higher fixes clipping in OptiFine's custom skybox that happens when using lower render distances. [default: true]
    * **minFarPlaneDistance**<br>See `clampFarPlaneDistance`. [range: 0.0 ~ 3.4028235E38, default: 180.0]
* **crash_handler**<br>Lets you survive crashes without the game exiting, usually.<br>Compatibility note: Not compatible BetterCrashes and CrashGuard, which do the same thing (this feature will be disabled). [default: true]
* **disable_fog**<br>Disables fog. Simple as. [default: false]
* **extend_sprint_time_limit**<br>In vanilla, the player can't sprint for longer than 30 seconds. This tweak increases this limit to be virtually infinite. Fixes MC-4839, fixed in 1.9 [default: true]
* **force_uncap_framerate**<br>EXPERIMENTAL: Uncaps framerate even when framelimiter is enabled. The framerate limit will only be used to decide how much time to spend updating chunks each frame. Vanilla Beta 1.7.3 behavior. It seems to make things worse though, at least with OptiFine. [default: false]
* **light_fix_stare**<br>Causes lighting updates around the block the player is looking at. A workaround for lighting errors that lets you fix them by staring at them. Useful in the Nether. [default: true]
* **main_menu_continue_button**<br>Add a button to the main menu that loads the last played world. (Button ID: -2026964516) [default: false]
* **mods**<br>
    * **of_fix_update_renderers_return_value**<br>Fixes OptiFine's implementation of updateRenderers returning the opposite value of what it should (probably a bug). Only effective when framerate limiter is enabled. Speeds up chunk updates significantly, and increases framerate when there aren't many chunk updates. However, during heavy chunk updating (e.g. when loading a world) it decreases the framerate as a side effect of not being as lazy. [default: false]
    * **of_unlock_custom_sky_min_render_distance**<br>Allows custom sky rendering in OptiFine D6 when using a render distance lower than 8. [default: true]
* **tweak_cloud_height_check**<br>If enabled, the condition used to decide whether to render opaque or transparent clouds will be set based on the value of `cloudHeightCheckMode`.<br>Compatibility note: Not compatible with NotFine, which has a setting to control the same thing (this feature will be disabled). [default: true]
    * **cloudHeightCheckMode**<br>Lets you tweak the condition used to decide whether to render opaque or transparent clouds.<br>* VARIABLE_CORRECTED: Keep vanilla behavior of rendering clouds as opaque when the player is below them and transparent otherwise, but with the turning point corrected to match the cloud height even when the world provider has a different cloud height than 128. Also provides a fix for OptiFine's bug where clouds disappear when the player is between Y=128 and the cloud height level when they are raised.<br>* ALWAYS_TRANSPARENT: Always render clouds as transparent (how it is in b1.7.3 and 1.15+)<br>* ALWAYS_OPAQUE: Always render clouds as opaque [default: VARIABLE_CORRECTED]
* **uncap_create_world_gui_text_field_length**<br>Uncap max length for world name and world seed in the world creation GUI. (By default, it's capped at 32.) [default: false]
