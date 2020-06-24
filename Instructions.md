**Main Program**
* Below Line 388 the course of the work is dictated depending on what the user specifies for `film` by using one of the below values:
  * `film = "SW_EpisodeIV"` will analyze the script for Episode IV
  * `film = "SW_EpisodeV"` will analyze the script for Episode V
  * `film = "SW_EpisodeVI"` will analyze the script for Episode VI
  * `film = "SW_Original_Trilogy"` will analyze the script for the entire Original Trilogy
* Lines 394 & 395 have the `pos_word_str` and `neg_word_str` are the single word type datasets we obtained through the sources mentioned in [Datasets](https://github.com/rdepascale/CSIT505/wiki/Datasets) although they could be replaced and processed with any similarly CSV prepared file.
* Line 397 calls the `prepare_script` function by sending in the `film` string and storing the results into `list_lines` which will serve as our master source of information about the specified `film`.
* Line 398 calls the `tally_lines` function by sending in the previously created `list_lines` list to begin basic calculations.

**Positive & Negative Words**
* Line 402 begins where the two string values are sent to the `read_words` function to create lists storing the words.
* Line 405 uses the `word_count` function with the two created lists to find the occurrence of each word and append the speaker of said word to the sublist.
* Line 409 then takes the resultant lists and sends them to the function `trim_list` to remove all entries with a count of zero (_ex not all positive or negative words are used in the script so we do **not** need a needlessly large dataset in this list_).
* Line 413 has lists `pos_word_tally` and `neg_word_tally` created by using the `word_tally` function to create lists with sublists [ [word, count], [char1, count], [char2, count], etc.]
* Line 417 begins calls to the `tally_amend` function with `list_tally` and `pos_words, 3` then `neg_words, 4` to amend `list_tally` to be formatted with sublist elements [name, #lines, #words, #pos words, #neg words].

**Graph Section**
* Line 425 has `graph_colors` defined as a string list of eight colors sourced from [Matplotlib](https://matplotlib.org/3.1.0/gallery/color/named_colors.html) to handle the 7 to 8 identities that may be graphed.
* Line 427 defines `line_values` as a sorted version of `list_tally` by index 1 in the sublist in descending order (largest to smallest line value)
* Line 429 defines `word_values` as a sorted version of `list_tally` by index 2 in the sublist in descending order (largest to smallest word value)
* Line 431 creates the blank lists to send data to for our graphs and Line 437 populates the lists by calling `graph_values(graph_name_values, graph_line_values, graph_word_values, graph_pos_values, graph_neg_values)`.
* At this point a call to `create_graphs()` will generate pie charts, bar graphs, & double bar graphs for all values associated with line, word, positive word, and negative word counts calculated to date as indicated in [Project Goal](https://github.com/rdepascale/CSIT505/wiki/Project-Goal)

**nGrams Section**
* Line 441 begins by creating empty lists `list_grams` and `sub_grams` that are fed to the function `name_grams` to populate `list_grams` with [name1, all dialog, name2, all dialog, etc.] and `sub_grams` with sublists [[name1, all dialog], [name1, all dialog], etc.].
* Line 446 takes the above created lists and turns them into tri-grams by creating the empty lists `list_dict_grams` and `list_dict_grams_sorted` then passing them to the `dict_grams` function to create `list_dict_grams` as a list with sublists [character name, dictionary {key [trigram]: value[count]} and `list_dict_grams_sorted` as a list with sublists [character name, dictionary {key [trigram]: value[count]} where only keys with values greater than 1 are in the dictionary.
* Line 451 begins creating `freq_list` which creates a list with sublist [[NAME1, [word1, count], [word2, count], etc.], [NAME2, ...], ...] for creating a wordcloud of the words that appear most frequently in the generated tri-grams by passing `sub_grams` to the function `frequency`.

**WordCloud Section**
* Lines 461 through 515 generate the four WordCloud types for the _Top 7_ Characters in the given `film` dataset.  The lines from 467 to 514 are commented out because we do NOT need to generate all these word clouds every time and the hardcode is in there to verify things are working correctly.  As indicated in [Main Functions](https://github.com/rdepascale/CSIT505/wiki/Main-Functions) the ability make a WordCloud is defined as such:
  * `make_wordcloud( words, name, title, color = None )`
    * Here we can see the `words` being sent in are (where `n` stands for the index value of the character in question):
      * `list_dict_grams_sorted[n][1]` is the trigrams dataset, `freq_list[n][1]` is the frequent words dataset, `hero_pos_words[n][1:]` is the positive word count dataset, and `hero_neg_words[n][1:]` is the negative word cound dataset to pull from for the wordcloud generation.
      * `graph_name_values[0]` is the list to pull from for the character name
      * `"Trigrams"`, `"Frequent Words"`, `"Positive Words"`, `"Negative Words"` are the titles of the various wordcloud files.
      * `graph_colors[n]` is the graph color defined in the **Graphing Section** on Line 425 to specify a background color.
    * Within the function the WordClouds are created as large size and DPI so that when there is a "cluster" of data the text is still legible.

**TF-IDF Section**
* Lines 519 through 523 indicate commented out sample code to generate a TF-IDF table for one character as indicated in [Main Functions](https://github.com/rdepascale/CSIT505/wiki/Main-Functions) is defined as such:
  * `two_tfidf( gram, lines, n, m, csv)`
    * `gram` is being sent `sub_grams` since that contains all of the dialog for the _Top 7_ characters.
    * `lines` is being sent `list_lines` since that contains all of the dialog for entire movie.
    * `n` is being sent `4` since we want to look at the data for the character in index 4 in `sub_grams`.
    * `m` is being sent `10` since we want to look at the top 10 words.
    * `csv` is being sent `True` since we want to generate a CSV file to be able to look at later in a spreadsheet program (Excel, Numbers, Google, etc.)
      * The file will be saved in the current working directory as `film+"_"+str(gram[n][0])+"_tfidf.csv"` or with the given arguments above (and `film` arbitrarily as `SW_EpisodeV`) `SW_EpisodeV_LANDO_tfidf.csv`.
  * `hero_tfidf( gram, lines, m, csv)`
    * `gram` is being sent `sub_grams` since that contains all of the dialog for the _Top 7_ characters.
    * `lines` is being sent `list_lines` since that contains all of the dialog for entire movie.
    * `m` is being sent `10` since we want to look at the top 10 words.
    * `csv` is being sent `True` since we want to generate a CSV file to be able to look at later in a spreadsheet program (Excel, Numbers, Google, etc.)
      * The file will be saved in the current working directory as `film+"_hero_tfidf.csv"` or with the given arguments above (and `film` arbitrarily as `SW_EpisodeV`) `SW_EpisodeV_hero_tfidf.csv`.