# CSIT505 Final Project Overview
## Documentation
* [Datasets](https://github.com/rdepascale/CSIT505/wiki/Datasets)
  * The scripts in *.txt format of the original Star Wars trilogy comprise the primary dataset, they can be looked at as any of the individual movies from the original trilogy or as all three films as a whole.
* [Project Goal](https://github.com/rdepascale/CSIT505/wiki/Project-Goal)
  * Whether looking at an individual film or the trilogy as a whole we should be able to see the characters through the data.  The use of WordClouds visually tie the text to our inner perception of the character where as the bar graphs and pie charts give a numeric, and perhaps surprising, view of the characters.  For example, while running tests on the Episode V dataset it had Han Solo as the most _positive_ character in the film.  The Empire Strikes Back is regarded as the "downer" film for not having the celebratory ending characterized by the first and third films.  So, is Han the most positive in the film?  Is it because this film is the "downer" of the batch and the characters more regarded as upbeat are downtrodden?  Is it that the positivity of Han Solo is actually sarcasm?  I cannot say for sure which is the case so much as it provides an interesting area of future research in attempting to detect sarcasm and meaning around the other words.  The tone/intent of words has been a major issue in online forums for a long time with various proposals for marking sarcasm (I recall several forums I frequented suggesting pink or red text to delineate sarcasm) and various professional functions I have served in having email protocols requiring an in-person/verbal/video chat if a reply chain had gone past _X_ length to verify a misunderstanding had not gone on.  For the purpose of this project delving into such a task is a bit beyond the scope but worth nothing for where we can possibly go next.
* [Main Functions](https://github.com/rdepascale/CSIT505/wiki/Main-Functions)
  * The bulk of the Python 3 file is conducting utilizing functions to read and process the scripts.  Attempts were made to minimize the amount of code needed in the main body so that the program can be as portable/reusable as possible.
* [Instructions](https://github.com/rdepascale/CSIT505/wiki/Instructions)
  * Running the program should be rather straight-forward in that as long as one is utilizing one of the four (Episode IV, Episode V, Episode VI, or the Trilogy) dataset text files the correct line needs to be uncommented at the start of the main body and the rest is self-contained.  Instructions for generating different types of bar graphs, pie charts, or WordClouds are included to allow the user to generate objects with more or less information than the default settings if desired. 
* [Results](https://github.com/rdepascale/CSIT505/wiki/Results)
  * In the conclusion the selected dataset was for the entire original trilogy to answer the following questions/topics:
    * [Who is the most talkative?](https://github.com/rdepascale/CSIT505/wiki/Results#who-is-the-most-talkative)
    * [Who is the most active?](https://github.com/rdepascale/CSIT505/wiki/Results#who-is-the-most-active)
    * [What are the most frequent words each character uses?](https://github.com/rdepascale/CSIT505/wiki/Results#what-are-the-most-frequent-words-each-character-uses)
    * [How often do positive and negative words occur?](https://github.com/rdepascale/CSIT505/wiki/Results#investigate-how-often-positive-and-negative-words-occurred-in-each-episode)
    * [Which characters were the most positive or negative overall?](https://github.com/rdepascale/CSIT505/wiki/Results#which-characters-were-the-most-positive-or-negative-overall)
    * [Using Trigrams for context.](https://github.com/rdepascale/CSIT505/wiki/Results#use-ngrams-to-provide-context-for-sentiment-analysis)
***

# From Canvas
## Text Analytics
Download the StarWars scripts (character dialogues): [https://www.kaggle.com/xvivancos/](https://www.kaggle.com/xvivancos/) [star-wars-movie-scripts](https://www.kaggle.com/xvivancos/star-wars-movie-scripts)

Preprocess, tokenize, etc. and then run character analysis. Who is the most talkative? Who is the most active? What are the most frequent words each character uses? Create a sentiment analysis. Investigate how often positive and negative words occurred in each episode. Try different sentiment lexicons. Which characters were the most positive or negative overall? Use ngrams to provide context for sentiment analysis. Create interesting and meaningful visualizations. ~~You can also try topic modeling or build a classifier that predicts the character based on the input dialogue turn.~~