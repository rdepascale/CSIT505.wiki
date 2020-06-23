At the conclusion of running this program the user should be able to gain insight into the individual movie (or trilogy) for what is going on with the characters.  By this the user will be able to have visual data indicating the Distinction between the _Top 7_ and _Top 8_ characters in the given film (or Trilogy).  As a viewer of the films or researcher with the data it is clear there are a lot of ancillary characters or "creatures" that have screen time misrepresented by the data.

Looking at the data from a _Top X_ point of view from [SW_EpisodeV.txt](https://github.com/rdepascale/CSIT505/blob/master/datasets/SW_EpisodeV.txt) the author noted the _Top 7_ characters represented those a casual fan would attribute as a main character, the _Top 8_ set the Eighth "character" as a combination of _all_ the other characters represented in the script.  This allows us to see the _Top 7_ characters dominating the screen in both word and line count.  This trend continued with the other films so it was kept as the default metric.

***

[Visual data](https://github.com/rdepascale/CSIT505/tree/master/images) available to the user from this program include:
* Charts
  * Doublebar Graph of Line & Word Counts per Character (_Top 7_ and _Top 8_)
  * Bar Graph of Word Count per Character (_Top 7_ and _Top 8_)
  * Pie Chart of Percentage of Line Count Share (_Top 7_ and _Top 8_)
  * Pie Chart of Percentage of Word Count Share (_Top 7_ and _Top 8_)
  * Doublebar Graph of Positive & Negative Word Counts per Character (_Top 7_ & _Top 8_)
  * Bar Graph of Negative Word Count per Character (_Top 7_ and _Top 8_)
  * Pie Chart of Percentage of Negative Word Count Share (_Top 7_)
  * Bar Graph of Positive Word Count per Character (_Top 7_ and _Top 8_)
  * Pie Chart of Percentage of Positive Word Count Share (_Top 7_)
* WordClouds
  * All Characters Negative Words
  * All Characters Positive Words
  * _Top 7 Characters_
    * Frequent Words
    * Negative Words
    * Positive Words
    * Trigrams

This data is oriented per film or the entire trilogy depending on which dataset is imported.

***
[TF-IDF data](https://github.com/rdepascale/CSIT505/tree/master/csv) available to the user from this program in CSV format for import into the Spreadsheet software of choice to the user or inspection within the IDE and later use in said external software.
* CSV TF-IDF data can be created for a specific _Top 7_ character against the whole script limited to the top X words specified by the user.
  * Saved as [file_title]_[character_name]_tfidf.csv (_ex/ SW_EpisodeV_LANDO_tfidf.csv_)
* CSV TF-IDF data can be created for ALL the _Top 7_ characters against the whole script limited to the top X words specified by the user.
  * Saved as [file_title]_hero_tfidf.csv (_ex/ SW_EpisodeV_hero_tfidf.csv_)