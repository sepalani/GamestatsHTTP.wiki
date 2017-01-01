# Prerequisites

## Game's internal name
In order to find the GamestatsHTTP secret easily, knowing the internal game name is important. You might find in it by searching the game name in [ALTWFC server](https://github.com/sepalani/dwc_network_server_emulator)'s [gslist.cfg](https://github.com/sepalani/dwc_network_server_emulator/blob/master/gslist.cfg) by searching the game name. From left to right, there are the game's public name, the game's internal name, the game's secret (which isn't the GamestatsHTTP secret).

## Pattern matching tool
Then a pattern matching tool supporting regular expressions is needed to find the pattern that corresponds to the secret. I personally use MadEdit for this task.

## Find the right file
Finally, you need to find the file where that secret is stored. Usually it's stored in the main executable file. You can use MadEdit's "Find/Replace in Files" _(Search -> Find/Replace in Files CTRL-Shift-F)_ features to search into all files in the specified directory and its subdirectory to find a file that contains the game's internal name. These files will more likely contain network related stuff. Obviously, if some files are compressed/encrypted they need to be decompressed/decrypted first.


# Extract the game's GamestatsHTTP secret
<TODO>