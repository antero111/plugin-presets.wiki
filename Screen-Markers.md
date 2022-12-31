## Adding screen markers to presets

Screen markers are not added to presets automatically since you can't edit markers from the configurations tab.

To add markers to your presets, add custom setting `screenmarkers.markers` to your screen markers configurations and then "Markers" setting should be added to the preset.

You need to have **at least one screen marker** before adding the custom setting because if you don't have any markers saved on your config, the plugin does not find any marker data in the `screenmarkers.markers` config key.

To create multiple marker presets, create preset and store your markers to it by adding the custom setting. Modify your screen marker configurations and **copy and import** the first preset and then update screen marker configuration on that preset. Now the first preset contains your previous marker configurations and the new copied and updated preset contains your newly modified configurations. You can now switch between the presets to load different screen marker configurations easily.

If you modify your marker configurations after creating a preset to store them, remember to update it before switching to another screen marker preset to avoid losing your current unsaved markers!

![markers_demo](https://user-images.githubusercontent.com/60603897/207581859-b30618bc-e3c2-49f2-80a0-ad2c2cf205ce.gif)
