.. role:: underlined

presets.json
============

:asset:`Source reference <dsconfigs/presets.json>`

*Added 1.21.1-0.4.9*

The presets offered as buttons in the configuration menu and by ``/dsconfig preset`` (see :ref:`config-presets`). A modpack can add presets of its own, replace one that
Dynamic Surroundings ships, or hide one, with a ``presets.json`` placed as the other configuration files are (see :doc:`../packs/layout`): in a resource pack or mod
as ``assets/<namespace>/dsconfigs/presets.json``, or on disk as ``config/dsurround/configs/<namespace>/presets.json``.

The file is an array of presets:

.. code-block:: JSON

    [
        {
            "id": "mypack_cozy",
            "name": "Cozy",
            "description": "Snowy nights: frost, ground fog and auroras on, no combat feedback.",
            "group": "features",
            "values": {
                "weatherOptions.enableWindowFrost": true,
                "fogOptions.enableGroundFog": true,
                "auroraOptions.enableAuroras": true,
                "entityEffects.enableDamagePopoffs": false,
                "entityEffects.showCritWords": false
            }
        },
        {
            "id": "rpg",
            "hidden": true
        }
    ]

.. list-table:: Preset Properties
    :widths: auto
    :align: center
    :header-rows: 1

    *   - Property
        - Value Type
        - Comment
    *   - id
        - String
        - The preset's name in ``/dsconfig preset``, of letters, digits, and ``_``. It is a required property. A preset with the id of one already read replaces it, in
          the same place in its row.
    *   - name
        - String
        - What the button says. Default is the translation ``dsurround.config.preset.<id>``, or the id if there is none.
    *   - description
        - String
        - The button's tooltip. Default is the translation ``dsurround.config.preset.<id>.tooltip``, or none.
    *   - group
        - String
        - The row of buttons the preset is in: ``features`` (the default) or ``performance``, or a new name of letters, digits, and ``_`` for a row of its own,
          named by the translation ``dsurround.config.presets.group.<group>`` (its tooltip ``.tooltip``), or by the group's name if there is none.
    *   - hidden
        - Boolean
        - ``true`` removes the preset with this id instead of defining one; nothing else is needed. Default is ``false``.
    *   - values
        - Object
        - The settings the preset sets: each setting's section and name, as in ``dsurround.json`` (``"fogOptions.enableGroundFog"``), with a group inside a
          section named too (``"weatherOptions.sky.enableDynamicClouds"``), and the value to give it.
          Settings not listed are left as they are. Required unless the preset is hidden.

Dynamic Surroundings' own presets are read first, then those of other namespaces, so a modpack's file can replace or hide them; a new preset goes at the end of its row.

When the presets are loaded, a value that names no setting, has the wrong type, is outside the setting's range, needs a restart, or is in the
:confval:`Scary Content <scaryContent.allowScaryContent>` section is left out and a warning is written to the log, naming the namespace, the preset, and the setting; the
rest of the preset is kept. Presets are read again on ``/dsreload`` and when resources are reloaded.

*Since 26.3-5.3.0*, a setting named where it used to be, before it moved (see the moved settings in :doc:`../config/modconfiguration`), is applied in its new
place, as an older ``dsurround.json`` is, so a preset written for an earlier version keeps working. A warning in the log names the new place, to update the
preset with. The settings that moved in 26.3-5.3.0 are still in their old places on Minecraft 1.21.11 and 1.21.1, so a preset for those versions names them
there.
