Serene Seasons
==============

`Serene Seasons <https://modrinth.com/mod/serene-seasons>`_ brings seasons to the Overworld: each changes the temperature, and with it whether it rains or
snows. With it installed, Dynamic Surroundings follows the season.

What Follows the Season
-----------------------

* **Temperature**: everything that depends on how cold it is uses the season's temperature, not the biome's own. That takes in frost breath, for players and
  animals; frost on windows; whether particle weather falls as rain, snow, or sleet; and frogs, which stop croaking when it is cold enough for water
  to freeze.
* **Rain or snow**: rain and snow fall where Serene Seasons says they do. In a tropical biome it never rains in the middle of the dry season, and always can
  in the middle of the wet season, whatever the biome says.
* **The clock**: the text clock shows the season and the tropical season, and the pocket watch's lower window shows the season, early, middle, or late,
  in place of the moon's phase. Holding Serene Seasons' calendar shows the clock, as holding a clock does.
* **Scripts**: the functions in the ``season`` namespace answer with Serene Seasons' season and its early, middle, and late parts (see
  :ref:`namespace-season`), so biome sounds and music in a resource pack can follow the season.
* **Diagnostics**: the diagnostic overlay shows the season.

Notes
-----

* *Since 26.3-5.3.0*, Dynamic Surroundings asks Serene Seasons through its API and Minecraft's own methods whether rain or snow falls. Only the season's
  temperature still goes through Serene Seasons' own code. If a Serene Seasons version no longer has it, the game carries on: temperatures stop following
  the season, and the log says so once.
* With :doc:`eclipticseasons` installed as well, Serene Seasons is used.
* Serene Seasons' season is set with its ``/season set`` command (``/season set mid_winter``, for example).
