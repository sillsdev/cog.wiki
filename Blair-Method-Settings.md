The **Blair** method was introduced as a middle ground between the Comparative method and simple inspection for use in language survey.<sup><a href="#ref1">[1]</a></sup> This method groups segment pairs into three categories of similarity based on correspondence frequencies and phonetic distance. Cog implements the Blair method as originally outlined along with a number of extensions.

## Ignore regular insertions/deletions
If this setting is checked, then insertions or deletions that occur regularly (3 or more times) will not be categorized and therefore ignored.

## Regular consonants are category 1
If this setting is checked, then consonants that correspond regularly (3 or more times) will be considered category 1, even if the correspondence is not marked as "phonetically similar".

## Ignored correspondences
Any correspondences included in this table will not be categorized and therefore ignored. A segment can be marked as word-initial or word-final by including the hash character (#) before or after the segment. A dash (-) can be used to indicate an insertion/deletion of a segment.

## Similar segments
Cog provides two methods for indicating "phonetically similar" segments: **Threshold** and **List**.

### Threshold
This method provides a way to indicate which segments are phonetically similar without explicitly specifying all correspondences. A phonetic distance is calculated using the formula presented [here](Comparison-Settings#Features). If the distance is less than or equal to the specified threshold, then the segments are considered "phonetically similar".

#### Vowel threshold
This setting is the threshold for vowel correspondences. The default value roughly includes all vowels which differ by only one phonological feature.

#### Consonant threshold
This setting is the threshold for consonant correspondences. The default value roughly includes all consonants which differ by only one phonological feature.

### List
This method allows one to explicitly list all correspondences which are considered "phonetically similar".

#### Vowel correspondences
This table includes all vowel correspondences which are considered "phonetically similar". A segment can be marked as word-initial or word-final by including the hash character (#) before or after the segment. A dash (-) can be used to indicate an insertion/deletion of a segment.

#### Consonant correspondences
This table includes all consonant correspondences which are considered "phonetically similar". A segment can be marked as word-initial or word-final by including the hash character (#) before or after the segment. A dash (-) can be used to indicate an insertion/deletion of a segment.

#### Generate diphthongs
Listing all vowel-to-diphthong correspondences can be tedious, because of the many possible diphthongs that could exist. If this setting is checked, then a vowel will be considered "phonetically similar" to a diphthong if the diphthong contains a vowel that it is explicitly marked as being "phonetically similar" to. For example, [a] would be considered "phonetically similar" to [oe] if there is a correspondence between [a] and [o] or [e] in the **Vowel correspondences** table.

## References
<ol>
<li id="ref1">Blair, F. (1990). <i>Survey on a Shoestring</i>. Dallas: SIL.</li>
</ol>