Individual Sound Configuration
==============================

The **Individual Sound Configuration** screen allows the player to customize special handling of a sound when it is played. This screen is accessible in game via keybind (if setup), or
by clicking on the *Configure Sounds* button in the bottom left corner of the *Music & Sounds* options dialog:

.. image:: images/configure_sounds.png
    :align: center

|

The **Individual Sound Configuration** screen will list *all* sounds that have been detected in the ``sounds.json`` file for all loaded mods and resource packs, regardless if they have been registered with Minecraft.

.. image:: images/individual_sound_config.png
    :align: center

|

Each row lists a sound's :term:`resource location <Resource Location>` ID followed by its controls. Hovering over a row displays a tooltip with information about the sound, such as the mod or resource pack that
provides it, its sound category, its subtitle, and any credits. Hovering over one of the row's controls adds help text for that control to the tooltip.

Words typed into the search box find the sounds whose ID, mod name, or subtitle has all of them (ex, ``owl``, ``creaking``, ``zombie step``). Searches ignore
case. The search text can also be a regular expression matched against the ID (ex, ``^minecraft:entity\.(cow|sheep)``); if it is not a valid regular expression,
it is matched as words.

*Since 26.3-5.3.0*, buttons above the list narrow it further:

* **Mod**: only one mod's sounds, picked from a list of every mod with sounds, which has a search of its own.
* **State**: only sounds that are changed, blocked, culled, or not at 100% volume.
* **Category**: only the sounds on one of Minecraft's volume sliders, or in one of Dynamic Surroundings' category volumes.

A count shows how many sounds are listed, and **Clear** shows them all again.

.. list-table:: Row Controls
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Control
        - Description
    *   - **Default** / **Cull** / **Block**
        - Selects how the sound is handled when it is played. Clicking the button cycles through the three states. Default is **Default**. See below for details on each state.
    *   - **Play** / **Stop**
        - Plays the sound to help with identification, with its volume scaled by the volume slider. Moving the slider while the sound is playing changes its volume. Click **Stop** to end the sound early;
          the button switches back to **Play** when the sound finishes on its own. Sound category volume settings are not applied.
    *   - Volume slider
        - Scaling factor to apply to the volume when playing the sound. Value can be between 0% and 400%, with 100% being normal volume. At 0% the slider reads **OFF**, which effectively blocks the sound,
          and 400% will scale the volume 4 times.
    *   - Reset (counterclockwise arrow)
        - Puts the sound's handling and volume back to what they were when the screen was opened. Hold **Ctrl** while clicking to put them back to the mod's defaults
          instead; the arrow shows a bar under it while **Ctrl** is held. See *Resetting a Sound* below. (*Added 26.3-5.2.0*)

The **Play** buttons are only shown when the game can be paused, such as in single player or from the main menu. While the screen is open with **Play** buttons shown, music is paused and other
sounds are stopped; music resumes when the screen is closed.

Click **Done** to save the changes, or **Cancel** (or press Escape) to discard them. The data for the sound configuration will be stored in the ``soundconfig.json`` file in Dynamic Surrounding's config folder.
Only sounds with settings that differ from **Default** at 100% are saved. See :doc:`modconfiguration` for more information.

Resetting a Sound
-----------------

The reset button at the end of each row undoes changes to that sound, one row at a time. It is grayed out while there is nothing to put back.

* **Click**: the sound's handling and volume go back to what they were when the screen was opened, before any changes made since.
* **Ctrl+Click**: the sound goes back to the mod's default for it. While **Ctrl** is held, every row's button shows the arrow with a bar under it, and only the rows that
  differ from their default can be clicked, so holding **Ctrl** also shows at a glance which sounds have been changed from the defaults.

For most sounds the default is **Default** at 100%. Dynamic Surroundings ships its own settings for a few:

.. list-table:: Default Sound Settings
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Sound
        - Default
    *   - ``minecraft:entity.sheep.ambient``, ``minecraft:entity.chicken.ambient``, ``minecraft:entity.cow.ambient``, ``minecraft:entity.pig.ambient``, ``minecraft:entity.llama.ambient``
        - **Cull** at 100%
    *   - ``minecraft:entity.wither.spawn``, ``minecraft:entity.wither.death``, ``minecraft:entity.ender_dragon.death``
        - **Cull** at 10%
    *   - ``minecraft:block.water.ambient``
        - **Block** at 100%, as Dynamic Surroundings plays its own waterfall sounds

These are the settings written to ``soundconfig.json`` the first time the game runs with Dynamic Surroundings. Setting one of these sounds back to **Default** at 100% (with the
handling button and slider, or a plain reset) is remembered: the file keeps no entry for it, and the mod doesn't put its default back. Ctrl+Click is the way back to it from
within the game.

.. note::

    A modpack that ships its own ``soundconfig.json`` changes what the player starts with, but not what Ctrl+Click goes back to, which is always the mod's own defaults above.

Sound Handling States
---------------------

A sound can be culled or blocked, but not both. The state button shows which handling applies:

.. list-table::
    :widths: auto
    :align: center
    :header-rows: 1

    *   - State
        - Description
    *   - **Default**
        - The sound plays normally without being culled or blocked.
    *   - **Cull**
        - Plays of the sound are culled. See *Sound Culling* below. Stored in ``soundconfig.json`` as ``"action": "cull"``.
    *   - **Block**
        - The sound is blocked from playing. See *Sound Blocking* below. Stored in ``soundconfig.json`` as ``"action": "block"``.

.. note::

    Prior to 1.21.1-0.4.7 cull and block were separate toggles, and until 1.21.1-0.4.8 ``soundconfig.json`` kept them as separate ``cull`` and ``block`` flags. An older file
    is still read; a sound with both set to ``true`` is culled, as the screen showed it. The file is written with ``action`` the next time it is saved.

Sound Culling
-------------

Sound culling can be a bit challenging to wrap your mind around. Best way to understand is with an illustration. Let's say you have an animal farm, with a pen holding 50 cows. Normally, each cow could have
an ambient sound effect generated. This creates a noisy environment, and increases the load on the sound engine. To reduce the noise, the ambient sound that a cow makes can be marked for culling.

What Dynamic Surroundings will do is keep track of the when the cow ambient sound is played. If another play of that sound occurs within 1 second (the default interval), it will block those plays. Result is that
only a single cow ambient sound will be played per second. So in our example of 50 cows, instead of getting upwards of 50 sounds played, only a single instance will be permitted.

Sound Blocking
--------------

Blocking a sound will instruct Dynamic Surroundings to prevent any sound effect using that sound. This is useful for blocking sounds that are disliked, or for some reason a mod continually generates overloading
the sound engine. Only sounds that are played through the Minecraft sound engine can be blocked.

.. note::

    Dynamic Surroundings sounds can be blocked as well, so if you don't like a sound in the mod, block it.

Volume Scaling
--------------

This setting will allow the volume of a sound to be increased (value greater than 100), or decreased (value less than 100). Keep in mind this is *scaling*, it's not the actual volume at which the sound is played.

Not all sounds can be affected by volume scaling. For example, Minecraft thunder plays at a very high volume (12,000 IIRC), and applying a 1% scaling will reduce it down to 120. A sound normally plays in the volume
range of 0.0 - 1.0.
