The **Blair** method was introduced as a middle ground between the Comparative method and simple inspection for use in language survey.<sup><a href="#ref1">[1]</a></sup> This method groups segment pairs into three categories of similarity based on correspondence frequencies and phonetic distance. Cog implements the Blair method as originally outlined along with a number of extensions.

## Automatically determine regular correspondence threshold if possible
The Blair method states that a correspondence is considered regular if it occurs 3 or more times. This threshold is not appropriate for all word lists. The appropriate threshold is dependent on the length of the word list and the frequency of occurrence of segments. If this setting is checked, Cog will attempt to determine the appropriate threshold for a particular segment pair using a statistical method. Cog uses a Monte Carlo significance test to determine the frequency threshold at which a correspondence is not occurring by chance.<sup><a href="#ref2">[2]</a></sup> Cog can only determine the threshold for correspondences where the word list size is less than or equal to 1000 and the frequency for each segment is less than or equal to 30% of the word list size. If these constraints are not met, then the [default regular correspondence threshold](Blair-Method-Settings#default-regular-correspondence-threshold) is used.

## Default regular correspondence threshold
This setting specifies the frequency threshold at which a correspondence is considered regular if the threshold is not determined automatically. The default value is 3, which is what Blair recommends for a word list of 210 words. 

## Ignore regular insertions/deletions
If this setting is checked, then insertions or deletions that occur regularly will not be categorized and therefore ignored.

## Regular consonants are category 1
If this setting is checked, then consonants that correspond regularly will be considered category 1, even if the correspondence is not marked as "phonetically similar".

## Ignored correspondences
Any correspondences included in this table will not be categorized and therefore ignored. The following special characters can be used to constrain the matching of a correspondence:

* **-** or **\_**: indicates an insertion/deletion of a segment.
* **#**: can be placed before or after a segment to mark it as word-initial or word-final.
* **C**: can be placed before or after a segment to indicate a consonant in the segment's environment.
* **V**: can be placed before or after a segment to indicate a vowel in the segment's environment.

## Similar vowels/consonants
Cog provides two ways of indicating "phonetically similar" segments: a phonetic distance threshold and an explicit list. Two segments are considered "phonetically similar" if their phonetic distance meets the specified threshold **OR** if they are specified in the correspondence list. The **Edit Similar Vowels/Consonants Table** link opens a table that provides an easy to view and specify similar segments.

### Correspondences
This table allows one to explicitly list all correspondences which are considered "phonetically similar". See [Ignored correspondences](Blair-Method-Settings#ignored-correspondences) for the list of available special characters.

### Distance threshold
This setting provides a way to indicate which segments are phonetically similar without explicitly specifying all correspondences. A phonetic distance is calculated using the formula presented [here](Comparison-Settings#Features). If the distance is less than or equal to the specified threshold, then the segments are considered "phonetically similar". The default value roughly includes all segments which differ by only one phonological feature. This threshold should be set to 0 if a user wishes to specify all "phonetically similar" segments manually.

### Check components of consonant clusters/polyphthongs for similar segments
Listing all segment-to-cluster or cluster-to-cluster correspondences can be tedious, because of the many possible segment clusters that could exist. If this setting is checked, then a segment will be considered "phonetically similar" to a segment cluster if the cluster contains a segment that it is explicitly marked as being "phonetically similar" to. For example, [a] would be considered "phonetically similar" to [oe] if there is a correspondence between [a] and [o] or [e] in the **Correspondences** table.

## References
<ol>
<li id="ref1" name="ref1">Blair, F. (1990). <i>Survey on a Shoestring</i>. Dallas: SIL.</li>
<li id="ref2" name="ref2">Hope, A. C. A. (1968). A Simplified Monte Carlo Significance Test Procedure. <i>Journal of the Royal Statistical Society, Series B, 30</i>(3), 582-598.</li>
</ol>