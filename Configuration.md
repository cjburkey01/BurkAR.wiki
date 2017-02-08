The config file for BurkAR is located in its folder, `/plugins/BurkAR/`.  It is mostly used for changing phrases which are shown to users, but it also has some data values which can be changed.

* `extraDebugInConsole`
  * Whether or not to include some extra console output for lag-debugging purposes.
  * Default: `true`
  * Options: `true`, `false`
* `saveAutomatically`
  * Whether or not to save the times automatically, if `false`, it will only save when the server is closed or reloaded.
  * Default: `true`
  * Options: `true`, `false`
* `autoSaveTimeInSeconds`
  * How often (in seconds) that the server should save the times.  Only applies if `saveAutomatically` is `true`.
  * Default: `300`
  * Options: `1`-`1200`
* `tickTimeUpdate`
  * How often (in ticks [20/s]) that the times of players should be *updated*.  This does *NOT* save them.
  * Default: `5`
  * Options: `1`-`20`

Each config option prefixed with `lang` should be self explanatory.