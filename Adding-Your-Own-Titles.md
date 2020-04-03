There are two ways you can add your own titles. Depending on how your want them earned, determines the options you have to add them.

# Title Archive
Under the titles config folder is an ``archive_titles.json`` file. Titles specified in this file are available to purchase with archive fragments (which are found as dungeon loot). The file has some titles defined by default, but feel free to remove them and add your own. Changing the json file is the only way to add archive titles at the moment.

# Unlockable Titles
You have two options with the usual way of earning titles. There is now a json file in the Titles config directory that you can change, though unless your modpack needs to I would suggest leaving the default titles there.

Your other option is through the API, which is primarily for mod authors to add their own titles.

Register custom titles by using ``TitlesAPI.registerTitle(titleKey, rarity)``.

Rarity is an enum specified under the TitleInfo class. Your options are COMMON, UNCOMMON, and RARE. The UNIQUE rarity is reserved for myself for contributors. The rarity is optional and if you don't specify one it gets set to COMMON by default. When you register your titles, as a rule of thumb, titles earned through normal advancements should be COMMON, goal advancements: UNCOMMON, and challenge advancements: RARE.

The ``titleKey`` must be in this format: ``modid:keyString``, where ``modid`` is your mod id and ``keyString`` is your custom string that is unique to this title. If it is to be triggered by completing an advancement, it must be the resource location for that advancement. For example: I register a title triggered by the minecraft story root advancement (the very first one you get by making a crafting table), with the key ``minecraft:story/root``. Since Titles automatically handles unlocking titles by advancements, when that advancement is triggered, it uses the advancement's id (which is the resource location) to find the title and add it to the player.

The ``titleKey`` is also modified a bit to make the lang key for translation. "title." is added to the beginning, all whitespace characters are replaced with "_", and non-word characters with ".". This means ``minecraft:story/root`` is converted to ``title.minecraft.story.root``.

EX: ``TitlesAPI.registerTitle("titles:opulent", TitleInfo.TitleRarity.RARE);``

If you are going to be adding titles through another method (such as quest rewards in a questing mod) you still have to register them with the API, but you will have to handle triggering them yourself. To do so, use ``TitlesAPI.addTitleToPlayer(player, titleKey)``