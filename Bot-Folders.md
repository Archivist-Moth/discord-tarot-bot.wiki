For reference when editing files, here is the storage structure of the bot.

# /carddecks/
This is where all card deck files are stored. Each one is a JSON file containing a list of cards and a list of card definitions. 

# /cmds/
This is where commands useable in Discord are stored. Any commands here need to be added to the list of options in index.js as simply putting a file here does not make it recognized by the bot as a command.

# /config/
This folder stores the configuration files for the bot, where the command prefix is stored, as well as the default deck for doing tarot readings. Other variables for the bot might be stored here in the future.

# /functions/
This folder contains the very important index.js file, which reads incoming chat messages for commands and runs them. It also contains all components of the card reading process required to get the exact response the command user is looking for.

# /img/
This folder contains deck-specific image folders for the decks that have card artwork. All deck artwork folders need a JSON file to act as an index for the image urls. While the raw image files are stored in these folders, they are loaded via the GitHub urls for each image to save time loading each image. The /img/ folder also contains a default image for if one is not otherwise available.

# /spreads/
This folder contains the spreads data for all card readings. These are in their own folder for future proofing of the bot.