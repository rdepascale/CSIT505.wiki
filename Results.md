## Setup

To start _*Line 392*_ `film = "SW_Original_Trilogy"` was selected for the discourse to follow as it encompasses the entire series of data as well as demonstrates the ability of the program to handle a lengthy dataset.  The a call of `len(list_lines)` in this dataset produces `2523` which means we have 2523 distinct lines of dialog to parse.

## Who is the most talkative?
Using talkative to represent the total number of words spoken we can use (`sorted(line_values, key = operator.itemgetter(2), reverse = True)` to produce list of all characters in the script sorted by words spoken.  `line_values` is a `list` with sublists in the format `[name, line count, word count, positive word count, negative word count]` where `name` is a `string` and `line count`, `word count`, `positive word count`, and `negative word count` are `integer`.

This shows us that the most talkative character in the Original Trilogy is Luke Skywalker with 3199 words spoken.  Closely following is Han Solo with 3078 words spoken and beyond this the quantity for word count begins to fall off significantly.  Pictured below is a bar graph of the Top 7 Character word count.

<img src="https://github.com/rdepascale/CSIT505/blob/master/images/Original%20Trilogy/SW_Original_Trilogy_Original_Trilogy%20Word%20Count%20per%20Character%20Top%207.png" width="600">

## Who is the most active?
Using active to represent the total number of lines spoken we can use (`sorted(line_values, key = operator.itemgetter(1), reverse = True)`) to produce a list of all characters in the script sorted by lines spoken.
Our result still ends up with Luke as number 1 (494), Han as number 2 (460), and the continued drop off as with word count past this point.  Pictured below is a double bar graph of the line and word count indicating the common ranking among the _Top 7_ characters.

<img src="https://github.com/rdepascale/CSIT505/blob/master/images/Original%20Trilogy/SW_Original_Trilogy_Original_Trilogy%20Line%20%26%20Word%20Counts%20per%20Character%20Top%207.png" width="600">

Utilizing either method the top 7 characters are the same and in the same order with the drop off from 7 to 8 being nearly half of the word/line count.  This began the focus on the _Top 7_ roles for analysis.

## What are the most frequent words each character uses?
The most frequent words for each character was fed into a WordCloud to generate the following graphical representations.  Stop words were not utilized so as to enable the full depth of the character to come through and lead to future areas of investigation (ex/ if a character uses a lot of first person terms could we create some way to analyze/quantify "selfishness" in a character?)

Luke | Han
------------ | -------------
<img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_WordCloud_LUKE_Frequent%20Words.png" width="600"> | <img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_WordCloud_HAN_Frequent%20Words.png" width="600">

Threepio | Leia
------------ | -------------
<img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_WordCloud_THREEPIO_Frequent%20Words.png" width="600"> | <img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_WordCloud_LEIA_Frequent%20Words.png" width="600">

Vader | Ben
------------ | -------------
<img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_WordCloud_VADER_Frequent%20Words.png" width="600"> | <img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_WordCloud_BEN_Frequent%20Words.png" width="600">

Lando |
------------ | 
<img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_WordCloud_LANDO_Frequent%20Words.png" width="600"> |

## Create a sentiment analysis
### Investigate how often positive and negative words occurred in each episode.
A graph of the Positive & Negative Word Counts for the Top 7 Characters in the Original Trilogy is shown below.

<img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_Original_Trilogy%20Positive%20%26%20Negative%20Word%20Counts%20per%20Character%20Top%207.png" width="600">

This was created with the `list_lines` dataset sorted for the number of words in descending order (as indicated above).

### Which characters were the most positive or negative overall?
Based on the `list_lines` dataset above the quantities for each characters is as follows:
* Luke
  * Positive: `line_values_[0][3]` = 373
  * Negative: `line_values_[0][4]` = 117
* Han
  * Positive: `line_values_[1][3]` = 375
  * Negative: `line_values_[1][4]` = 122
* Threepio
  * Positive: `line_values_[2][3]` = 247
  * Negative: `line_values_[2][4]` = 148
* Leia
  * Positive: `line_values_[3][3]` = 131
  * Negative: `line_values_[3][4]` = 58
* Vader
  * Positive: `line_values_[4][3]` = 106
  * Negative: `line_values_[4][4]` = 57
* Ben
  * Positive: `line_values_[5][3]` = 137
  * Negative: `line_values_[6][4]` = 53
* Lando
  * Positive: `line_values_[6][3]` = 96
  * Negative: `line_values_[6][4]` = 37

For positive words (`sorted(line_values, key = operator.itemgetter(3), reverse = True)[:7]`) Han just barely edges out Luke (off by 2: 375 to 373) then we have a sharp drop to third with Threepio (247), Ben & Leia are very close (off by 6: 137 & 131) respectively then Vader & Lando are also fairly close (off by 10: 106 & 96).
For negative words (`sorted(line_values, key = operator.itemgetter(4), reverse = True)[:7]`) Threepio is first by 26 words (148), Han & Luke are close (off by 5: 122 & 117), then Leia/Vader/Ben are clustered together (off by 1 and off by 4: 58, 57, 53), finally Lando is last (37).

### Use nGrams to provide context for sentiment analysis.
Word level trigrams were utilized to analyze all of the spoken text by a particular character.  These results were then put into `list_dict_grams` which is a `list` with sublists `[name, {trigram : frequency}]` this was then culled to create `list_dict_grams_sorted` which follows the same sublist pattern except all trigrams with frequency of 1 were culled from the list.  Through this pattern the data was able to be "smoothed" out to create far less cluttered WordClouds.  For example `len(list_dict_grams[0][1])` tells us that Luke has 4221 unique dictionary keys or trigrams but `len(list_dict_grams_sorted[0][1])` drops this to a more manageable 185.  The general structure of the `make_wordcloud` function uses the size of the incoming list to set the maximum values for the WordCloud by default so one can see why this would be preferred.  A manual call of `n` number of maximum words can further adjust this issue if one deems the produced Trigram Wordcloud to be to cluttered.

Luke | Han
------------ | -------------
<img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_WordCloud_LUKE_Trigrams.png" width="600"> | <img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_WordCloud_HAN_Trigrams.png" width="600">

Threepio | Leia
------------ | -------------
<img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_WordCloud_THREEPIO_Trigrams.png" width="600"> | <img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_WordCloud_LEIA_Trigrams.png" width="600">

Vader | Ben
------------ | -------------
<img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_WordCloud_VADER_Trigrams.png" width="600"> | <img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_WordCloud_BEN_Trigrams.png" width="600">

Lando |
------------ | 
<img src="https://raw.githubusercontent.com/rdepascale/CSIT505/master/images/Original%20Trilogy/SW_Original_Trilogy_WordCloud_LANDO_Trigrams.png" width="600"> |