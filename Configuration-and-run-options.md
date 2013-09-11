cmonkey-python retrieves its configuration parameters through 2 mechanisms:

  1. configuration files
  2. command line options

When the application is started, it will load its default configuration file `default.ini`. It is recommended to leave the settings in this file unmodified.

The user can specify her own settings by providing a custom configuration file and providing the `--config <config file>` option. Only the settings that should be changed need to be provided.

Some parameters can also be provided on the command line. In general, the settings in the user provided configuration file override the default parameters and command line parameters override configuration file parameters.

