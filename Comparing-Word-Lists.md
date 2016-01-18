Cog compares varieties in a pairwise fashion. This means that every variety will be compared with every other variety. During comparison, the following tasks are automatically performed for each variety pair:

1. Align and compute a phonetic similarity for each word pair
2. Identify regular sound correspondences
3. Identify likely cognates

Determining a cognate is normally dependent on first determining the regular sound correspondences for a language variety. Determining regular sound correspondences are dependent on first determining the cognates. As you can see, we have a chicken-and-egg problem. Most linguists and surveyors tackle this problem by starting with some linguistic intuition and prior knowledge of languages in the region and making educated guesses. They slowly refine their decisions as they gain a better understanding of the data. Cog works in a similar way. It actually repeats these three tasks over and over in a feedback loop until the results converge.

Cog aligns word pairs by computing a phonetic distance for each segment pair. As mentioned earlier, Cog has a built-in knowledge of IPA. What this means is that Cog knows the phonetic properties of each of the sounds that can be defined using IPA. This information is used to determine how similar two segments sound and compute a numerical value that represents that similarity. Initially, Cog does not know what word pairs are cognates, so it makes educated guesses based on the phonetic similarity calculated during alignment. These guesses are used to come up with the initial list of regular sound correspondences. Cog can then use these correspondences to identify likely cognates. A couple of different methods are provided for identifying likely cognates. By default, Cog uses the Blair method. Once sound correspondences have been identified, Cog will use these correspondences to adjust the alignment and phonetic similarity. If a correspondence is very regular, the phonetic distance is reduced between the corresponding segments.

Cog has reasonable default settings, so you can compare your word lists right away once your data is ready. To perform a comparison on all variety pairs, navigate to the **Similarity Matrix** view in the **Compare** area and click on **Compare all variety pairs** in the tasks sidebar. The comparison process might take some time depending on the number of varieties and meanings. When you comparison has completed, Cog generates a similarity matrix in this view, which provides a good overview of the results.

## Reviewing the comparison results
You can review all of the decisions that Cog made during comparison by navigating to the **Variety Pairs** view. This view provides details on the comparison results for a particular variety pair. All words and segments displayed in this view are color-coded according to their corresponding variety. The overall lexical similarity and average phonetic similarity is displayed in the **Similarity** section.

The likely cognates and non-cognates are listed along with each word pair's alignment and phonetic similarity. You might also notice notes under each aligned segment pair on what decisions Cog made during the cognate identification process. If you are using the Blair method, Cog will list the Blair category here.

Cog will also list the sound correspondences in the **Sound changes** section. Each group in this table represents the list of possible sound correspondences for a segment in one of the varieties. Cog uses a statistical method when identifying sound correspondences, which calculates the probability of a particular segment in one variety changing into another segment in the other variety. If you select a particular correspondence, all occurrences of that correspondence will be highlighted in the **Likely cognates** and **Likely non-cognates** sections.

The **Multiple Word Alignment** view allows you to quickly compare all words for a particular meaning. This view aligns the segments of all words with the same meaning. It also groups the words into cognate sets based on word pairs that were identified as cognates.

## Refining the comparison settings
Once you have reviewed the comparison results and determined any incorrect decisions, you can adjust the settings to improve the comparison. To view and modify the comparison settings, navigate to the **Settings** view in the **Compare** area. The settings are divided into three sections: **Alignment**, **Sound correspondence induction**, and **Likely cognate identification**. Only a basic overview of the available settings will be provided in this tutorial.

### Alignment
As you would expect, the **Alignment** section contains all of the settings for the alignment and phonetic similarity method.

* **Alignment mode**: used to determine what part of the word pair Cog will align. By default, this is set to **Full**, which means that the entire word pair will be aligned. You might want to change this setting if you have not identified the stem/root of your words yet.
* **Enable expansion/compression**: if this option is enabled, Cog will attempt to align two successive segments with a single segment. This is normally not useful because the syllabification process will already have grouped successive segments into complex segments.
* **Features**: This table list the weights that Cog uses to calculate the phonetic similarity between two segments.
* **Contextual sound classes**: If you wish you can specify sound classes that Cog will look for in the environment of sound correspondences. If contextual sound classes are specified, the **Sound changes** section in the **Variety pairs** view will indicate the environment in which the correspondence occurred.

### Likely cognate identification
This section contains all of the settings for identifying cognates. The **Initial cognate threshold** setting is the phonetic similarity threshold that Cog uses to determine the initial set of likely cognate guesses. Cog refines this initial set of guesses by utilizing one of three possible methods: **Blair**, **Phonetic**, and **Dolgopolsky**.

In the **Blair** method, each segment pair in a word pair is assigned to category. These categories are based on if the segment pair is a regular correspondence and if they are considered "similar". Cog provides you with settings to either manually list the segments which are considered "similar", or specify a phonetic threshold. You can also specify which correspondences to ignore. The Blair method is often used for language survey as it is a good middle ground between the full Comparative method and simple inspection. You can find out more about how the Blair method works [here](http://surveywiki.info/index.php/Blair_Method).

The **Phonetic** method is very simple. It determines cognates solely based on the phonetic similarity. If a word pair has a phonetic similarity that is meets the specified threshold, then the word pair is considered cognate.

The **Dolgopolsky** method determines cognates based on the number of segment pairs in a word pair that are in the same sound class. The default sound classes are the ones that the linguist Aharon Dolgopolsky identified as classes of sounds that tend to change into each other over time. Dolgopolsky posited that if each of the first two segment pairs (this is configurable in Cog) are in the same class, then the words are likely cognates.

## Manually specify a word pair as cognate or non-cognate
Although Cog seeks to be very flexible so that it can be configured to recognize cognates as accurately as possible, there are always exceptional cases that Cog might not be able to handle properly. As a last resort, Cog provides a means for manually specifying a word pair as cognate or non-cognate. In order to manually specify a word pair as cognate or non-cognate, navigate to the **Variety Pairs** view. In the **Likely cognates** or **Likely non-cognates** sections, right-click on a word pair and click on the **Pin to cognates/non-cognates**. All pinned word pairs are marked with a pin icon. Word pairs will not be available unless the comparison process has been run.