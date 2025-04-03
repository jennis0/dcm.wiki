Once you've selected your content, it's just a couple of extra clicks to create a new Player's Handbook for your players. 

To create a new set of handbook journals, go to the Compendium Sidebar and click the 'Create Player Option Journals' icon (the stary book) next to the 'Configure Player Content' button. 

<img src="https://github.com/user-attachments/assets/505c2c44-cc09-4874-8d19-fc4ab7de1bba" width=300 />

This will let you choose exactly what content you want and will be generated in the folder specified. Note that there's nothing special baout these journals, so they can be freely modified after creation.

<img src="https://github.com/user-attachments/assets/63273595-00e5-4d92-a0a6-61b6c2ac65ca" width=300/>

## Content
There are currently 5 types of journals available:

### Class Journal
The Class Journal contains pages for all classes and subclasses you have selected in your world. It also includes all class spell lists alongisde their class. By default, these will include the description of each class/subclass, and the system generated feature list containing class features.

#### Custom Class/Subclass Pages
For those who own premium content such as the 2024 Players Handbook in Foundry, you'll know that the creators often put substantial work into creating attrative and legible pages for their classes and subclasses, that go beyond what is found in their description. Because 5e provides special 'Class' and 'Subclass' pages for Journals, we can be a little clever and use these instead of generating new ones. By default, DCM will search your Journals for pages with a matching item UUID and will use these pages instead. To disable this functionality, unselect the 'Existing Pages' option. 

#### Making Your Own Custom Class Pages
This system isn't just for premium content creators. If you want a class to get a custom page, then make a class page reference the same class item (it must be the exact same item, not just the same class name) and put it in a Compendium, it will then be picked up the next time you re-run the Player Handbook generation.

> *Duplicate Class Pages*
>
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

## Adding More Custom Pages

By default, the pages of you player handbooks will be generated from the descriptions of each item in Foundry. However, if you want to go the extra mile, or want to take advantage of the more attratctive layouts that often come with more premium content then DCM lets you do that to. In addition to the Class and Subclass custom pages refernced above, you can add manually curated pages using the set of 'override' journals:
- Class
- Subclass
- Background
- Species

If you put a page in the corresponding journal with a matching name or ID or UUID to an item then this page will be used instead of the description - but only if an item is selected as available. This means you can create a full set of custom items in your compendiums, then generate a high quality handbook with only the ones you want available.

Note that these are resolved in order of specificity - first on matching UUID, then matching ID, then matching name.

> *Name Matching Process*
>
> Matching is case insensitive and when using an item ID rather than UUID you should only include the final part (e.g. for the SRD acolyte the correct ID to use would be "IgJkSnLiLJOWH7eK", not "Item.IgJkSnLiLJOWH7eK". In general it's easier to use names, only use IDs if you not to explcitly deconflict between identically named items

## Updating Your Handbook
If you want to update your handbooks, simply rerun the dialog and leave the folder title the same.

> [!Warning]
> Overwriting Changes If you have modified your journals, make sure you either generate updates in a new folder, or move your modified journals into a noew > folder before regenerating, otherwise your changes will be lost. If you do want to include modifications it's generally a good idea to put this in your 
> override journals!
