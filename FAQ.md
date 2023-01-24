## Preset not turning on after long time of no use

Sometimes presets may appear to not turn on after extended period of time of no use or after some plugin/client update. This is due to some presets stored configs configName changing and then the plugin fails to compare current configurations to that preset because it can't find the old configName from new updated configs e.g. after client update. To fix this copy and import the failing preset and remove configs from it until the switch turns on and then remove the failing configuration from the original preset.

## Account specific presets

Presets stored on the presets directory are shared across all RuneLite client instances. You can have account specific presets by having multiple settings.properties files and storing your account specific presets to them by clicking the cloud icon. See [playing with multiple accounts](https://github.com/runelite/runelite/wiki/General-Features#playing-with-multiple-accounts) for multiple client settings files.
