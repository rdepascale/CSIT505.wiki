Line 327 begins the `'''Main Program'''` and Line 329 will dictate the course of the work depending on what the user specifies for `film`:
* `"SW_EpisodeIV"` will analyze the script for Episode IV
* `"SW_EpisodeV"` will analyze the script for Episode V
* `"SW_EpisodeVI"` will analyze the script for Episode VI
* `"SW_Original_Trilogy"` will analyze the script for the entire Original Trilogy

The program proceeds on Line 334 to read the script into a list, split a space, make the text lowercase, and remove punctuation through use of `translate()` found on [Stack Exchange](https://stackoverflow.com/questions/34293875/how-to-remove-punctuation-marks-from-a-string-in-python-3-x-using-translate).

`list_lines` is now created which will serve as our master source of information about the specified `film` but the data still needs to be prepared by removing the first _line_ of the script file (which is not character, dialog) on Line 344 then all of the line numbers for the script are removed