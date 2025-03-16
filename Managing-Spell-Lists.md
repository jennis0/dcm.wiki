The core D&D5e module doesn't make it easy to manage spells assigned to classes. To add a spell to a class you generally need to create a new module and load the spell list within the module config, and as of v4.3.6 there is no way to remove spells from a class spell list, outside of removing that spell altogther.

DCM does it's best to mitigate this, allowing you to easily add new spell lists and partially handle removing unwanted spells by removing those spells entirely (Obviously this is more useful when you want to, e.g., replace a spell across all classes with a newer or homebrewed version, and less helpful if you just want to remove a spell from one list, but leave it available on others).

## How to Add A Spell List
To create and register a new spell list:
1. Add a Spell List journal page to a journal in one of your compendiums (or create a new one from scratch)
2. Ensure this compendium is configured as a spell list source in the DCM Source Configuration menu
3. Select the spell list in the Content Configuration menu
4. Reload foundry
Congratulations! All spells on this spell list will now be correctly reflected in the core Compendium Browser and any future functionality built on top of this in core D&D5e