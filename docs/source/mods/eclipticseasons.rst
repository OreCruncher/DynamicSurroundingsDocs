Ecliptic Seasons
================

`Ecliptic Seasons <https://modrinth.com/mod/ecliptic-seasons>`_ (`Fabric <https://modrinth.com/mod/ecliptic-seasons-fabricated>`_) divides the year into
24 solar terms, which set the season, the weather, the temperature, and how long the days are. With it installed, Dynamic Surroundings follows them
(*added 26.3-5.3.0*). If Serene Seasons is installed as well, Serene Seasons is used instead (see :doc:`sereneseasons`).

The Season
----------

* **The clock**: the text clock shows the season, its early, middle, or late part, and the solar term. The pocket watch's lower window shows the season in
  place of the moon's phase.
* **Scripts**: the functions in the ``season`` namespace answer with Ecliptic Seasons' season and its parts, each two solar terms (see :ref:`namespace-season`).
* **Diagnostics**: the diagnostic overlay shows the season and the solar term.
* Where Ecliptic Seasons has no seasons (another dimension, or with its seasons turned off), Dynamic Surroundings answers as it does without a seasons mod:
  spring, every part of it.

Rain, Snow, and Cold
--------------------

* **Rain or snow**: Ecliptic Seasons decides snow by the solar term rather than by temperature, so a warm biome can snow in its winter. Particle weather
  falls as rain or snow where it says.
* **Temperature**: temperatures follow the solar term, and are freezing wherever its season brings snow, for frost breath, window frost, and sleet.
* **Lighter storms**: in many solar terms Ecliptic Seasons makes rain and snow light or moderate. Particle weather then falls no heavier than that (a weaker
  storm falls as it is), with calmer rain sounds and less rain fog, easing in as the player crosses into a biome where it applies. The sky, clouds, and wind
  keep the storm's full strength. This follows Ecliptic Seasons' own ``TweakPrecipitationParticleTexture`` setting, in the ``Weather`` section of its client
  config: turned off, the storms fall at full strength, as its own rain does.
* **Snow underfoot**: where Ecliptic Seasons shows snow on grass and leaves, footprints are snow prints, lasting a minute and drawn on top of the snow, and
  feet carry snow onto paths.

Day Length
----------

Ecliptic Seasons makes summer days longer and winter days shorter. Dynamic Surroundings follows the sun rather than the clock for:

* ground fog, which gathers and burns off by the sun;
* fair weather clouds, which build up by the sun, so on a short winter day they are at their height in the afternoon, not near sunset;
* the pocket watch's day disc, which shows the sun and moon where they are in the sky (its hands keep the clock's time);
* night sounds, window frost, and the sky effects (aurora, rainbows, halos).

Its Own Sounds and Particles
----------------------------

Ecliptic Seasons plays seasonal ambient loops of its own outdoors, such as birds in a spring forest or a cold wind while it snows. They play alongside Dynamic
Surroundings' biome sounds. To hear only one set, turn off ``NaturalSound`` in Ecliptic Seasons' client config (it takes effect after rejoining the world), or
block its ``eclipticseasons:ambient`` sounds in Dynamic Surroundings' sound settings (see :doc:`../config/individual_sound_config`).

It also adds seasonal particles: butterflies in spring, fireflies on summer evenings, falling leaves, and wild geese flying south in autumn. Its fireflies
gather around flowers alongside Dynamic Surroundings' own. To keep only one kind, turn off ``Firefly`` in the ``Particle`` section of Ecliptic Seasons' client
config, or :confval:`fireflyOptions.enableFireflies` here. The others have their own switches there (``Butterfly``, ``FallenLeaves``, ``WildGoose``), and
``SeasonalParticles`` turns them all off.

Notes
-----

* Ecliptic Seasons' solar term is set with ``/eclipticseasons solar setTerm <term>`` (``greater_cold`` or ``summer_solstice``, for example).
