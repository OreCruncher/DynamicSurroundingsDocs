Installation
============

Dynamic Surroundings can be downloaded from two different locations:

* `Dynamic Surroundings on CurseForge <https://www.curseforge.com/minecraft/mc-mods/dynamic-surroundings/files>`_
* `Dynamic Surroundings on Modrinth <https://modrinth.com/mod/dynamicsurroundingsfabric/versions>`_

Dynamic Surroundings is 100% client side. It only needs to be installed on the client, and it works when connected to a Vanilla server.

Required Dependencies
---------------------

Both Fabric and NeoForge versions have a dependency on the Architectury mod. That mod can be found:

* `Architectury on CurseForge <https://www.curseforge.com/minecraft/mc-mods/architectury-api>`_
* `Architectury on Modrinth <https://modrinth.com/mod/architectury-api>`_

.. list-table::
    :widths: auto
    :align: center
    :header-rows: 1

    *   -
        - Minecraft 26.3
        - Minecraft 1.21.11
        - Minecraft 1.21.1
    *   - Java
        - 25+
        - 21+
        - 21+
    *   - Architectury
        - 22.0.5+
        - 19.0.1+
        - 13.0.8+
    *   - Fabric Loader
        - 0.20.1+
        - 0.19.3+
        - 0.16.9+
    *   - Fabric API
        - 0.165.2+26.3+
        - 0.141.6+1.21.11+
        - 0.110.0+1.21.1+
    *   - NeoForge
        - 26.3.0.101+
        - 21.11.13+
        - 21.1.84+

Differences on Minecraft 26.3
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Dynamic Surroundings 5.1.0 for Minecraft 26.3 has every feature of 5.0.0 for Minecraft 1.21.11, and the differences below from 1.21.1 apply to it too. These are only on
26.3, as 1.21.11 takes fixes, not features: the realistic aurora, tracked footprints, rings and wakes on the water, beach waves, and the target portrait (see :doc:`features`).

* Vulkan: every effect draws on Minecraft's Vulkan option, as on OpenGL. Frame rates are a little lower than on OpenGL, mostly from the game's own drawing. On NeoForge, the
  loading screen doesn't work with Vulkan: set ``earlyWindowControl = false`` in ``config/fml.toml``.
* With Minecraft's *Improved Transparency* option on, clouds, rain, and ground fog behind glass or water are drawn over it, without the tint of stained glass, and the
  light from flames and fireflies falls on what is behind it.

Differences on Minecraft 1.21.11
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Dynamic Surroundings 5.0.0 for Minecraft 1.21.11 has every feature of 0.4.9 for Minecraft 1.21.1, with these differences:

* Dynamic clouds reach as far as Minecraft's *Cloud Distance* option, in place of :confval:`weatherOptions.cloudDistance`.
* When Minecraft's *Music Toast* option shows toasts, its toast is used for music credits in place of the mod's.
* Key bindings are listed under their own *Dynamic Surroundings* category.
* The particle repair guard (:confval:`diagnostics.guards.repairParticleBatches`) isn't needed and isn't included.
* Window frost grows on all glass, including stained and tinted glass, not only clear glass.
* With a shader pack in use, the branching lightning is drawn, with the shader pack's look (see `Shader Packs`_).

Optional Dependencies
---------------------

None of these mods are required. Dynamic Surroundings detects them when the game starts.

Recommended
~~~~~~~~~~~

.. list-table::
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Mod
        - What it adds
    *   - `Cloth Config <https://modrinth.com/mod/cloth-config>`_ (26.3.159+ on 26.3, 21.11.153+ on 1.21.11, 15.0.140+ on 1.21.1)
        - The in-game configuration menu. Without it, settings can only be changed by editing ``dsurround.json``. See :doc:`config/modconfiguration`.
    *   - `Mod Menu <https://modrinth.com/mod/modmenu>`_ (Fabric only)
        - Fabric has no mod list of its own. Mod Menu adds one, from which the Dynamic Surroundings configuration menu can be opened. When Mod Menu is installed, the
          Dynamic Surroundings key for opening its configuration menu is left unbound by default.

Works With
~~~~~~~~~~

.. list-table::
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Mod
        - What changes
    *   - `Serene Seasons <https://modrinth.com/mod/serene-seasons>`_
        - Seasons change the temperature, and so effects that depend on it, such as frost breath and whether it rains or snows, and scripts can ask the season.
          See :doc:`mods/sereneseasons`.
    *   - `Ecliptic Seasons <https://modrinth.com/mod/ecliptic-seasons>`_ (`Fabric <https://modrinth.com/mod/ecliptic-seasons-fabricated>`_)
        - Its solar terms set the season, rain or snow, and the temperature; its lighter rain and snow fall lighter here too, and effects that follow the day
          follow its longer and shorter days. It plays seasonal sounds and particles of its own alongside Dynamic Surroundings'. When Serene Seasons is installed
          as well, Serene Seasons is used. See :doc:`mods/eclipticseasons`. (*Added 26.3-5.3.0*)
    *   - `Presence Footsteps <https://modrinth.com/mod/presence-footsteps>`_
        - Presence Footsteps provides detailed footstep sounds of its own, so Dynamic Surroundings' footstep accents and rustling when walking through plants are turned
          off to avoid playing twice.
    *   - `Simple Voice Chat <https://modrinth.com/plugin/simple-voice-chat>`_ (2.6.27+ on 26.3, 2.6.24+ otherwise)
        - The voices of nearby players get the same reverb, occlusion, and air absorption as other sounds. See :confval:`enhancedSounds.enableVoiceChatProcessing`.
          (*Added 1.21.1-0.4.7, experimental*)
    *   - `Plasmo Voice <https://modrinth.com/plugin/plasmo-voice>`_ (2.2.0-beta.4+ on 26.3)
        - The voices of nearby players get the same reverb, occlusion, and air absorption as other sounds, and its own occlusion is held off while they do.
          See :doc:`mods/plasmovoice`. (*Added 26.3-5.3.0*)

.. note::

    Other mods that add biome or seasonal ambience play their sounds alongside Dynamic Surroundings' own. That usually works well, but with several such mods the
    soundscape can get busy. Any sound can be turned down or blocked in Dynamic Surroundings' sound settings, by its name.

.. _mods-that-replace-a-feature:

Mods That Replace a Feature
~~~~~~~~~~~~~~~~~~~~~~~~~~~

These mods provide their own version of something Dynamic Surroundings does. When one is installed, Dynamic Surroundings turns its own version off, whatever its settings.
The ``/dsconflicts`` command lists what is turned off in the current session.

.. list-table::
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Mod
        - What Dynamic Surroundings turns off
    *   - `Particle Rain <https://modrinth.com/mod/particle-rain>`_
        - Particle rain and snow, dust storms, and the ripples of rain on water. On 26.3 ground fog too, as Particle Rain has fog of its own in wet biomes. Rings and
          wakes on the water are kept. (*Ground fog added 26.3-5.1.0*)
    *   - `Simple Weather (NeoForge) <https://www.curseforge.com/minecraft/mc-mods/simple-weather>`_
        - Particle rain and snow, and dust storms. Water ripples are kept.
    *   - `Async Particles <https://github.com/Harveykang/AsyncParticles>`_
        - The soft edges of mist, steam, breath and flames, as its GPU drawing can't use them. The particles themselves stay. (*Added 26.3-5.1.0*)
    *   - `Sound Physics Remastered <https://modrinth.com/mod/sound-physics-remastered>`_ or `Sound Physics Perfected <https://modrinth.com/mod/sound-physics-perfected>`_
        - Enhanced sound processing (reverb and occlusion), including for Simple Voice Chat voices. (*Sound Physics Perfected added 26.3-5.1.0*)
    *   - `Raise Sound Limit Simplified <https://www.curseforge.com/minecraft/mc-mods/rsls>`_
        - Discarding sounds played off the client thread (:confval:`soundOptions.discardNonClientSoundPlays`).
    *   - `Presence Footsteps <https://modrinth.com/mod/presence-footsteps>`_
        - Wet surface accents (:confval:`footstepAccents.enableWetSurfaceAccents`) and the brush step effect
          (:confval:`entityEffects.enableBrushStepEffect`), as its own footstep sounds take their place.
    *   - `LambDynamicLights <https://modrinth.com/mod/lambdynamiclights>`_ or RyoamicLights
        - The light from burning mobs' flames, as it already lights burning mobs. The flames themselves stay. (*Added 1.21.1-0.4.8*)
    *   - `Distant Horizons <https://modrinth.com/mod/distanthorizons>`_
        - The dynamic clouds (:confval:`weatherOptions.sky.enableDynamicClouds`), as it turns Minecraft's clouds off and draws clouds of its own. (*Added 1.21.1-0.4.9*)

Shader Packs
~~~~~~~~~~~~

With `Iris <https://modrinth.com/mod/iris>`_ (or Oculus on NeoForge), Dynamic Surroundings works as usual until a shader pack is turned on. While a shader pack
is in use, the effects that draw with Dynamic Surroundings' own shaders are not shown, because the shader pack replaces the drawing they rely on: particle rain and
snow, dust storms, ground fog, window frost, auroras, and the light cast by fireflies and flame jets. Burning mobs keep Minecraft's fire, and no footprints are left,
tracked footprints included (*1.21.1-0.4.8*). Minecraft's own clouds are drawn in place of the dynamic clouds; how they look, and whether they show at all, is then
up to the shader pack and its settings. On Minecraft 1.21.1, Minecraft's own lightning bolts are drawn in place of the branching lightning (*1.21.1-0.4.8*); from
1.21.11 the branching lightning is drawn, with the shader pack's look (*1.21.11-5.0.0*). No aurora style is shown, and no apparitions appear
(*26.3-5.2.0*). Rainbows, halos, and sun dogs aren't drawn either (*26.3-5.3.0*).

This is on purpose, and these effects stay off however they are set in the configuration. *Since 26.3-5.2.0*, ``/dsconflicts`` lists the ones switched on in
the configuration while a shader pack is in use; before, it didn't, as a shader pack isn't a mod.

Why shader packs do this: Minecraft draws a frame as a fixed sequence of passes, and these effects hook into that sequence with shaders of their own. A shader pack
doesn't add to the sequence, it replaces it with its own, built around the kinds of things it knows about, such as terrain, entities and particles. Anything drawn
outside those kinds has no place in it, and would come out wrong or not at all, so these effects step aside rather than break the picture. The same goes for any mod
that draws with its own shaders, so it isn't particular to Dynamic Surroundings, and it can't be put right from the configuration.

.. important::

    If a feature is turned on and isn't working, turn the shader pack off first, in Iris's *Shader Packs* screen. If that brings the feature back, it isn't a bug, so
    there is no need to open an issue. See :doc:`troubleshooting/troubleshooting`.

Quilt
~~~~~

Dynamic Surroundings runs on Quilt, but its client side commands are not registered there. See :doc:`commands/commands`.

Built-in Support for Other Mods
-------------------------------

Dynamic Surroundings includes configuration for the following mods, such as biome sounds and block effects for the content they add. It is only loaded when the mod
is installed.

* Biomes O' Plenty
* Incendium (*since 26.3-5.3.0*)
* Nature's Spirit
* Profundis
* Promenade
* Serene Seasons
* Terralith (*since 26.3-5.3.0*)
* Twilight Forest

Other mods can be supported by a resource pack, or by the mod itself; see :doc:`packs/layout`.
