# Plugin Presets general features

Plugin presets adds the ability to create presets from your RuneLite plugin configurations. You can use this plugin to create presets e.g. for specific bossing scenarios, simple [plugin toggles](https://github.com/antero111/plugin-presets/wiki/Plugin-toggler-presets) e.g. for toggling player indicators for wilderness, setting specific audio volume, turning off some settings when the client is not focused to lower performance or make use of custom settings to have multiple [screen marker setups](https://github.com/antero111/plugin-presets/wiki/Screen-Markers).

![plugin_presets_demo](https://user-images.githubusercontent.com/60603897/210091319-d6ca80cf-a2bc-4cad-9f06-a941f7d6dd62.gif)

Plugin Presets can handle RuneLite configurations in mass and you can add custom settings that are not in the plugin for full custom control. Full usage requires [some knowledge](https://github.com/antero111/plugin-presets/wiki/RuneLite-configuration-introduction) of the way how RuneLite handles its plugin configurations. There is no predefined way of using Plugin Presets, its more about what you might need and the plugin tries to give you means to implement it on your own.

> Please note that Plugin Presets might not be the best mean to handle per account RuneLite configurations e.g. for having different loot trackers or ge history on each account. Prefer to use RuneLites built-in profiles. See [the difference](https://github.com/antero111/plugin-presets/wiki/FAQ#isnt-this-the-same-as-the-core-clients-profiles).

Below are some of the core features described in detail.

## Using Plugin Presets

Download the Plugin Presets plugin from the RuneLite Plugin Hub and enable it.

Click the green + sign to create a new empty _plugin preset_. Plugin Presets are text files that are stored in your presets folder at `~/.runelite/presets/` or alternatively in your RuneLite configurations in `~/.runelite/settings.properties` file and they store any configurations that you can edit from the RuneLite configuration sidepanel.

The orange switch indicates whether the preset's saved configurations **match** your current configurations. Loading a preset will copy all of those settings in the preset file to your current RuneLite configurations as if you manually changed all of your plugin configurations to match the preset. If the switch is off, it means that some of your configurations don't match the presets configurations.

The cog icon in the preset panel opens the preset editor. In the editor view you can view, add, update and remove plugin configurations from your plugin presets. The checkboxes visualize whether or not the preset has stored any configurations to a certain plugin. If the checkbox is checked, that preset has stored some configurations and loading it will enable those configurations for you.

![create_preset_demo](https://user-images.githubusercontent.com/60603897/210084118-2812acea-dd9b-48aa-a595-bcab59e15ff1.gif)

When the presets and your configurations differ, the edit panel will display a **modified** icon next to the checkbox. This means that the preset has stored different configuration to the plugin that you currently have enabled. One case would be that the preset has stored a nice yellow sunset color for the Skybox plugin, but after creating that preset, you have changed your skybox color to a blue daylight. In that case, left of the checkbox, a modified icon would be visible. Clicking the modified icon will **Update the presets configuration with your current configuration**, which means that after clicking it, the preset would now store your blue daylight color instead of the yellow sunset.

![update_preset_demo](https://user-images.githubusercontent.com/60603897/210084254-04807244-1b20-4c0c-a60e-f333c1cf8180.gif)

The modification icon does not mean that you need to always update that configuration since the reason to use this plugin is to have the ability to change between different configurations easily. For example, you could have 2 presets that store different color configurations to the skybox plugin and when enabling one of the presets, naturally the other preset will display a modified icon since, from the other preset's perspective, the configurations have changed since creation.  

Your plugin presets can become fairly messy after a while or cause problems if changing a lot of configurations between preset creations. To avoid confusion and problems, name your presets well and keep your presets up to date. Prefer to have presets **only contain the configurations you wish to change**, this also increases performance and reduces the strain to keep your presets up to date. You might want to consider only toggling complex plugins on and off in your preset rather than have it modify all the plugin's settings.

## Keybinds

Presets can be bound to custom keybinds by clicking the _Not set_ text. After clicking, type a key combination and it should be show on the panel. Once you are happy with the keybind, click save or press enter. Now the preset gets loaded after you press the keybind in game. Note that other plugins also have keybinds and those may or may not override your preset keybind, so prefer not to use duplicate keybindings.

> A single keybind only enables one preset, so if you want to enable multiple presets with one keybind, consider creating a single preset containing the configurations from the presets you wish to enable.

Remove a keybind by editing a keybind and clear it with backspace and then save or hit enter.

![keybind_demo](https://user-images.githubusercontent.com/60603897/210084333-3e714bfe-3951-4d9c-9348-36e7a9354eef.gif)

## Preset auto updating

Presets can be marked to be automatically updated after your current plugin configurations change. Auto updating can be useful for keeping some base preset automatically up to date or automatically handling account spesific presets.

![kuva](https://user-images.githubusercontent.com/60603897/213887934-1c77611b-9d8d-45aa-9a00-7600369ff0be.png)

To enable preset auto updater, right click the preset toggle switch and choose "Toggle auto update" or click the auto update button on the preset edit panel. Only one preset can be auto updated at time, this is to avoid presets collapsing and modifying each others configurations. Multiple presets can be bound to be auto updated but only the currently active [auto updated] preset will be auto updated.

> Preset auto updating works as if you clicked the "Update all" button every time you change some RuneLite plugin setting

## Focus activation

Presets can be loaded based on RuneLite client focus or unfocus. You can set the desired focus activation by right-clicking the load preset icon. Client unfocus can happen when alt tabbing to another window, opening some other RuneLite sidebar panel, opening some context menu or popup. You can temporarily pause the focus activation by clicking the play/pause button in the top right corner. One should **pause the focus activation** if making changes to preset configurations (editing configurations, keybinds or renaming presets) or editing other RuneLite plugin configurations.

Focus activation can be e.g. used to turn some plugins off to lower RuneLites computing power, limit draw distance or maybe make the client smaller when not using it. It's recommended to use focus activation with care since loading big presets will cause lag from loading many configurations and mostly cause more problems than help.

![focus_demo](https://user-images.githubusercontent.com/60603897/210091107-80d1676c-6110-4343-bc8f-888a826180bd.gif)

## Custom settings

Some plugins have settings that are not configurable from the configurations tab, such as screen markers, object indicators, or ground markers. You can add those settings that are not included in presets by right-clicking the config name and choosing _Add custom setting_.

Custom settings require the config's _configName_ and the custom settings _settingKey_. You can find those from your `settings.properties` file in `~/.runelite/` folder. **There is no guarantee that custom settings will work correctly, since most of these settings are not meant to be changed on the fly. Use this feature at your own risk.**

Custom settings in your configs are marked with a (C).

See wiki for custom setting usage help.

## Sharing plugin presets

Your presets are stored in the `~/.runelite/presets/` folder or alternatively in the `settings.properties` configuration file. In the preset editor view you can toggle where the plugin is stored by clicking the file/cloud icon.

You can share these _.json_ files with others, they don't contain information about your account, Discord or Twitch. Alternatively you can click the copy icon in the preset panel to copy the preset's data to your clipboard for easier sharing e.g. through Discord, Pastebin etc...

To "install" new presets, paste the .json file to the preset folder and then right click the green + and select "refresh presets". Alternatively you can right-click the green + sign to import presets from clipboard. You can easily access your preset folder by right-clicking the Plugin Preset icon in the RuneLite sidebar.

Note that external presets might contain configurations different to yours or some configurations to Plugin Hub plugins you haven't installed, so when enabling presets from others, they might have changed e.g. keybinds that you might have set up differently! In the edit panel, you can view the plugins that the preset has some configurations. Alternatively you can view the raw [json](https://en.wikipedia.org/wiki/JSON) by copying it and pasting it to a [json viewer](http://jsonviewer.stack.hu/). **When sending presets to others, make sure to always double-check for sensitive information!**
