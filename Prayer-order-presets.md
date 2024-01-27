# Custom prayer order presets

1. Enable prayer plugin and create some custom prayer order. **Custom prayer order is required from the start!**
2. Logout and **close the client** to update your profiles properties file.
- This updates RuneLite configuration to include the required prayer reordering settings key for use with Plugin Presets.
- Needs to be done only the first time of creating a custom order **for each spellbook**.
3. Create a new preset to store your current custom prayer order and add custom setting `prayer.prayer_order_book_0` to the prayer plugin configurations.
- Edit preset and search for prayer.
- Right click and add required custom setting
4. Duplicate made preset, make some changes to your prayer order and after changes update the prayer configuration on the preset.
- Repeat this step to make additional presets.
5. Switch between the presets!

![RuneLite_YhZE0ouytV](https://github.com/antero111/plugin-presets/assets/60603897/068fc3fa-721f-4ab5-a18a-0166d1bc983d)


**Note that `prayer.prayer_order_book_0` key is for the regular spellbook only.** You have to repeat steps 1 and 2 for different spellbooks if you wan't to include those to presets. You need to fetch the different prayer order setting keys from your `settings.properties`.