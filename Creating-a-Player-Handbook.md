Once you've selected your content, it's just a couple of extra clicks to create a new Player's Handbook for your players. 

To create a new set of handbook journals, go to the Compendium Sidebar and click the 'Create Player Option Journals' icon (the stary book) next to the 'Configure Player Content' button. 

<img src="https://github.com/user-attachments/assets/505c2c44-cc09-4874-8d19-fc4ab7de1bba" width=300 />

This will let you choose exactly what content you want and will be generated in the folder specified. Note that there's nothing special baout these journals, so they can be freely modified after creation.




<img src="https://github.com/user-attachments/assets/478d2f0b-93c7-43f7-9900-6deb658f1329" width=300/>

## Content
There are currently 5 types of journals available:

### Class Journal
The Class Journal contains pages for all classes and subclasses you have selected in your world. It also includes all class spell lists alongisde their class. By default, these will include the description of each class/subclass, and the system generated feature list containing class features.

#### Custom Class/Subclass Pages
For those who own premium content such as the 2024 Players Handbook in Foundry, you'll know that the creators often put substantial work into creating attrative and legible pages for their classes and subclasses, that go beyond what is found in their description. Because 5e provides special 'Class' and 'Subclass' pages for Journals, we can be a little clever and use these instead of generating new ones. By default, DCM will search your Journals for pages with a matching item UUID and will use these pages instead. To disable this functionality, unselect the 'Existing Pages' option. 

#### Making Your Own Custom Class Pages
This system isn't just for premium content creators. If you want a class to get a custom page, then make a class page reference the same class item (it must be the exact same item, not just the same class name) and put it in a Compendium, it will then be picked up the next time you re-run the Player Handbook generation.

> [!Note] Duplicate Class Pages
> Unfortunately, if there is more than one page registered for a class, you'll get whichever page comes from the last compendium indexed during the process (likely the one most recently created). If there's a strong desire for more configuration than this - file a Feature Request!

### Species/Races
This is a simple alphabetical index of Species/Races (Name will be set correctly based on your legacy/modern rules selection) and a page for each species. 

### Backgrounds
A page per background and when the Modern Rules are used it will create an overview table with each Backgrounds relevant ability scores and Feat.

<img src="https://github.com/user-attachments/assets/65a93e99-576c-49d9-ac5d-be588e843387" height=500 />

### Feats
Index by feat type and a A-Z page of feats for each type

### Spells
This Journal contains a single big spell page with all available spells, this can be sorted alphabetically, by level, or by spell school.

## Updating Your Handbook
If you want to update your handbooks, simply rerun the dialog and leave the folder title the same. 

> [!Warning] Overwriting Changes
> If you have modified your journals, make sure you either generate updates in a new folder, or move your modified journals into a noew folder before regenerating, otherwise your changes will be lost
