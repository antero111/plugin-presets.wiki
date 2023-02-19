Most of the time presets are just simple plugin on/off toggles. To make plugin togglers, you need to create 2 presets for the plugins enabled and disabled states. The first preset stores the information about the plugin being enabled and the other stores the information about it beind disabled. 

### Example of creating a Skybox plugin toggle:

1. Create a new preset called Skybox by clicking the green + icon. This preset will store the plugins **enabled** state.

![kuva](https://user-images.githubusercontent.com/60603897/219942048-8345f8fd-68c3-45cc-aeb4-5544757c231e.png)

2. Enable the Skybox plugin from the RuneLite settings tab and then add its state to the Skybox preset by opening the edit panel and selecting the Skybox checkbox. The Skybox preset now stores the Skybox plugins state.

![kuva](https://user-images.githubusercontent.com/60603897/219942249-f7b231bc-0031-4c10-8665-6e8374a36f89.png)

3. Duplicate the made Skybox preset by clicking the copy icon and then import from clipboard.

![kuva](https://user-images.githubusercontent.com/60603897/219942319-80a68ac7-acd9-487d-85ac-8ebb26862d66.png)

![kuva](https://user-images.githubusercontent.com/60603897/219942330-1f4dcea9-e45b-49ca-a8d6-918e8a001569.png)

4. Rename the copied preset as "No skybox", disable the Skybox plugin from the RuneLite settings, edit the "No skybox plugin" and click then "Update all" button. The preset now stores the Skybox plugins disabled state.

![kuva](https://user-images.githubusercontent.com/60603897/219942478-c9d17af7-d8db-4f69-b42d-76dfd4eaa283.png)

You can now switch between the presets by clicking the switch icon to easily toggle your Skybox plugin.

***

This example work for all other plugins and in a similiar manner, you can add other toggles to same the presets by just including their disabled/enabled state by selecting the checkbox in the edit panel.

Toggles also work for the plugin settings so you can make presets to just change the inner plugin settings e.g. Skybox color, not just the enabled/disabled state. 

![RuneLite_Iq5jGSFb1C](https://user-images.githubusercontent.com/60603897/219942781-676978b9-f2a0-4e29-b01f-8244da3e6ee6.gif)
