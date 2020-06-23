**Main Program**
* Line 367 will dictate the course of the work depending on what the user specifies for `film`:
  * `"SW_EpisodeIV"` will analyze the script for Episode IV
  * `"SW_EpisodeV"` will analyze the script for Episode V
  * `"SW_EpisodeVI"` will analyze the script for Episode VI
  * `"SW_Original_Trilogy"` will analyze the script for the entire Original Trilogy
* Lines 369 & 370 have the `pos_word_str` and `neg_word_str` are the single word type datasets we obtained through the sources mentioned in [Datasets](https://github.com/rdepascale/CSIT505/wiki/Datasets) although they could be replaced and processed with any similarly CSV prepared file.
* Line 372 calls the `prepare_script` function by sending in the `film` string and storing the results into `list_lines` which will serve as our master source of information about the specified `film`.
* Line 373 calls the `tally_lines` function by sending in the previously created `list_lines` list to begin basic calculations.

**Positive & Negative Words**
* Line 377 begins where the two string values are sent to the `read_words` function to create lists storing the words.
* Line 380 uses the `word_count` function with the two created lists to find the occurrence of each word and append the speaker of said word to the sublist.
* Line 384 then takes the resultant lists and sends them to the function `trim_list` to remove all entries with a count of zero (_ex not all positive or negative words are used in the script so we do **not** need a needlessly large dataset in this list_).
* Line 388 has lists `pos_word_tally` and `neg_word_tally` created by using the `word_tally` function to create lists with sublists [ [word, count], [char1, count], [char2, count], etc.]
* Line 392 calls the `tally_amend` function with `list_tally` and `pos_words, 3` then `neg_wrods, 4` to amend `list_tally` to be formatted with sublist elements [name, #lines, #words, #pos words, #neg words].

**Graph Section**
* Line 400 has `graph_colors` defined as a string list of eight colors sourced from [Matplotlib](https://matplotlib.org/3.1.0/gallery/color/named_colors.html) to handle the 7 to 8 identities that may be graphed.
* Line 402 defines `line_values` as a sorted version of `list_tally` by index 1 in the sublist in descending order (largest to smallest line value)
* Line 403 defines `word_values` as a sorted version of `list_tally` by index 2 in the sublist in descending order (largest to smallest word value)
* Line 406 creates the blank lists to send data to for our graphs and Line 414 populates the lists by appending through the first 7 entries (the Top 7).
* Line 421 creates the last `"OTHERS"` entry into the lists above which is the combination of everyone _NOT_ in the Top 7.
* At this point a call to `create_graphs()` will generate pie charts, bar graphs, & double bar graphs for all values associated with line, word, positive word, and negative word counts calculated to date as indicated in [Project Goal](https://github.com/rdepascale/CSIT505/wiki/Project-Goal)