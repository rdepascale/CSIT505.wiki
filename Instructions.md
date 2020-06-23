Line 342 begins the `'''Main Program'''` and Line 344 will dictate the course of the work depending on what the user specifies for `film`:
* `"SW_EpisodeIV"` will analyze the script for Episode IV
* `"SW_EpisodeV"` will analyze the script for Episode V
* `"SW_EpisodeVI"` will analyze the script for Episode VI
* `"SW_Original_Trilogy"` will analyze the script for the entire Original Trilogy

The program proceeds on Line 349 call the `prepare_script` function by sending in the `film` string and storing the results into `list_lines` which will serve as our master source of information about the specified `film`.