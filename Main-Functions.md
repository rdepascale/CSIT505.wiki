### `prepare_script( film )`
This function sends the `film` string indicating what dataset to use into the function to begin reading the file and writing it to a list for manipulation that is split at space, the text is lowercase, and punctuation is removed via [`translate()`](https://stackoverflow.com/questions/34293875/how-to-remove-punctuation-marks-from-a-string-in-python-3-x-using-translate).  The first element is not dialog so it is deleted, the first element in each sublist is a number indicating line number in the script so it is deleted leaving the list as speaker name and dialog in each sublist.  The speaker name is capitalized to help differentiate between when someone is speaking (_HAN_) versus someone is referred to (_han_).  The list `lines` is then sorted alphabetically (by speaker) and returned to the main body of the program.

### `tally_lines( lines )`
This function should be sent `list_lines` as `lines` and then begin appending to `tally` the character name and count of words in the line by counting the number of elements that exist after the speaker name in a given list using the `len` command and indexing.  A blank element is inserted between the name and word count in the sublist for purposes of linecount.  A `while` loop us used with `try` `except` handling to `try` to verify through an `if` statement that a name in the list (which is alphabetically sorted) is equal to the _next_ name in the list at which point the line count is incremented, the number of spoken words is summed, and the _next_ entry is deleted.  The `else` statement means the names are not the same so we increment `i` and continue through the list.  Our `except` will occur when `i` is sufficiently large to cause an `IndexError` at which point we will `break` the loop and return `tally` to the main program to set the value for `list_tally`.

### `read_words( word_str )`
This function imports words from a dataset to create a list split at ',' with all text made lowercase. `word_str` should be either `pos_word_str` or `neg_word_str` and the returned value `words` is used to populate the `pos_words` and `neg_words` lists.

### `trim_list( list_name, n )`
This function is used to take a list supplied to it and trim out any elements where a sublist element is zero by returning `list_name` at the end of the function call.

### `word_tally( word_list )`
This function formats the trimmed word list as [ [word, count], [character1, count], [character2, count], etc.] and returns the resultant list as `tally`.

### `word_count( word_list )`
This function is used to create a count of word from `word_list` by iterating through the `list_lines` (every line in the script broken into sublists with elements [NAME, word1, word2, word3, etc.] and returns the resultant list as `word_list`.

### `tally_amend( tally, words, n )`
This function takes a list `tally` (supplied by `list_tally` created above) of [character, line#, word# ], amends it to have count of `word` (supplied by `pos_words` or `neg_words` created above) in substring, `n` is the index in sublist to update count, specified in code.  The function returns `tally` at the end to update `list_tally` sent into it.

### `name_grams( lists, subs )`
This function takes the names of focus characters (through `graph_name_values` of _Top 7_) and creates a `lists` with [name1, all dialog, name2, all dialog, etc.].  This is then made into `subs` where we have a list with sublists [[name1, all dialog], [name1, all dialog], etc.].  The function returns both `lists` and `subs` at the end to update the values of `list_grams` and `sub_grams`.

### `dict_grams( grams, grams_sorted )`
This function takes a blank list as input and populates it with a sublist of ['NAME', {dict of trigrams}] then has a sorted output where dictionaries have keys with values of 1 removed.  The function returns both `grams` and `grams_sorted` at the end to update the values of `list_dict_grams` and `list_dict_grams_sorted`.

### `frequency( words )`
This function creates a list of frequencies for each word a character speaks through sending in `sub_grams` for `words`, transforming to a dictionary to create a key:value histogram then converting back to a list to be retuned through `a` to update `sub_grams`.

### `hero_words( words )`
This function creates a list of frequencies for each character and the positive/negative words to be returned to the user for usage in creating a WordCloud.  `words` should be either `pos_word_tally` or `neg_word_tally`.  The returned `h_words` is what is used to bring the frequencies back to the main program.

### `make_wordcloud( words, name, title, color = None, w = None, h = None, d = None )`
This function is sent a list with word and count that is changed to a dictionary with {key [name] : value [count]} that is turned into a wordcloud.  `len(list)` is used to determine the maximum word size. `color` is default to `None` to handle someone not sending a color defaulting to `white`. `w` is default to `None` to handle someone not sending a width defaulting to `1600`. `h` is default to `None` to handle someone not sending a height defaulting to `800`. `d` is default to `None` to handle someone not sending a DPI defaulting to `200`.
  * `name` is the character/topic being fed in.
  * `title` is the title of the specific WordCloud
  * Arguments for `width`, `height`, and `DPI` only change generation of picture if Line 233 is commented and Lines 235 - 238 are uncommented.
  * The WordCloud is saved in the format `film+"_WordCloud_"+name+"_"+title+".png`
    * _ex: SW_Original_Trilogy_WordCloud_BEN_Frequent Words.png_
  * WordCloud creation was sourced from [Rustyonrampage](https://rustyonrampage.github.io/text-mining/2019/07/21/creating-wordcloud-using-python.html), [DataCamp](https://www.datacamp.com/community/tutorials/wordcloud-python), and [Amueller](https://amueller.github.io/word_cloud/).
  * Dictionary generation was consulted from [Stack Overflow](https://stackoverflow.com/a/51895005)

### `bulk_clouds()`
This is a simple function call to create the four WordClouds (Trigrams, Frequent Words, Positive Words, Negative Words) for each of the Top 7 characters saved as a png file.

### `graph_values( name, line, word, pos, neg )`
This function is sent five empty lists from the main body to be populated with data from the `line_values` and `word_values` produced from the `list_tally` data.  The five inputs are sent back to `graph_name_values`, `graph_line_values`, `graph_word_values`, `graph_pos_values`, and `graph_neg_values` respectively. 

### `double_bar( legend1, data1, legend2, data2, xlabel, ylabel, title, n )`
This function creates a doublebar graph where `legend1` is the title for the information stored in list `data1` and `legend2` is the title stored in list `data2`, the `xlabel`, `ylabel`, and `title` are string values, and `n` is used to specify the _Top 7_ or _Top 8_ set of data for graphing.
  * [Scriptverse](https://scriptverse.academy/tutorials/python-matplotlib-bar-chart.html) and [Matplotlib](https://matplotlib.org/3.1.3/gallery/lines_bars_and_markers/barchart.html#sphx-glr-gallery-lines-bars-and-markers-barchart-py) were consulted for creation of this format.

### `single_bar( data, xlabel, ylabel, title, n )`
This function creates a bar graph for the information stored in list `data`, the `xlabel`, `ylabel`, and `title` are string values, and `n` is used to specify the _Top 7_ or _Top 8_ set of data for graphing.
  * The sources cited for `double_bar` were adapted for creation of this format.

### `pie_chart( data, title, n )`
This function creates a pie chart for the information stored in list `data`, `title` is a string value, and `n` is used to specify the _Top 7_ or _Top 8_ set of data for graphing.
  * [Matplotlib](https://matplotlib.org/3.2.1/gallery/pie_and_polar_charts/pie_demo2.html#sphx-glr-gallery-pie-and-polar-charts-pie-demo2-py) was [consulted](https://matplotlib.org/3.2.1/gallery/subplots_axes_and_figures/subplots_demo.html) for creation of this format.

### `create_graphs()`
This is a simple function call to output all graphs as .png files in the current working directory.  It produces 16 graphs through the following output:
  * `pie_chart` of Percentage of Line/Word Count Share for the Top 7 & 8 (4 graphs)
  * `pie_chart` of Percentage of Positive/Negative Word Count Share for the Top 7 (2 graphs)
  * `double_bar` of Line & Word Values for the Top 7 & 8 (2 graphs)
  * `single_bar` of Character Word Count for the Top 7 & 8 (2 graphs)
  * `single_bar` of Character Positive/Negative Word Count for the Top 7 & 8 (4 graphs)
  * `double_bar` of Positive & Negative Word Counts for the Top 7 & 8 (2 graphs)

### `two_tfidf( gram, lines, n, m, csv)`
This function is used to specify a specific character to compare against the script.  `gram` should be sent `sub_grams` (list with sublist [character name, every, word, they, say, etc.], `lines` should be sent `list_lines` (the entire script converted to list with sublist [name, line of dialog]), `n` is the index of the character in the _Top 7_ from `sub_grams` (_ie: 0 to 6_), `m` is the max number of words returned (this should be an integer but `None` will disable this), `csv` is a Boolean value that will create a csv file in the current working directory if it is sent as `True`.  The value `df` which is the dataframe output to the csv file is returned to the program for use as desired by the user.
  * [Toward Data Science](https://towardsdatascience.com/natural-language-processing-feature-engineering-using-tf-idf-e8b9d00e7e76) was consulted for creation of this format.
* `hero_tfidf( gram, lines, m, csv)`
This function is used to compare ALL _Top 7_ characters to against the script.  `gram` should be sent `sub_grams` (list with sublist [character name, every, word, they, say, etc.], `lines` should be sent `list_lines` (the entire script converted to list with sublist [name, line of dialog]), `n` is the index of the character in the _Top 7_ from `sub_grams` (_ie: 0 to 6_), `m` is the max number of words returned (this should be an integer but `None` will disable this), `csv` is a Boolean value that will create a csv file in the current working directory if it is sent as `True`.  The value `df2` which is the dataframe output to the csv file is returned to the program for use as desired by the user.
  * [Toward Data Science](https://towardsdatascience.com/natural-language-processing-feature-engineering-using-tf-idf-e8b9d00e7e76) was consulted for creation of this format.