The **Comparison settings** view contains all of the settings that are used to configure how word lists are compared.

## Alignment

Cog utilizes a dynamic programming algorithm to align word pairs and compute their phonetic similarity. This algorithm works in a similar fashion to the Levenshtein distance algorithm, except instead of computing a simple edit distance, it computes a phonetic distance based on the phonological features of the segments.<sup><a href="#ref1">[1]</a></sup> Each feature is assigned a weight and each feature value is assigned a metric. The difference between the metrics of two feature values indicates their distance. All of these distances are weighted and combined to compute a single phonetic distance between a segment pair. In addition, the algorithm can reduce the phonetic distance of regular sound correspondences and penalize segments that are not in the same syllable position. The alignment algorithm used in Cog is based on Kondrak's ALINE algorithm.<sup><a href="#ref2">[2]</a></sup>

### Alignment mode

The alignment mode setting is used to configure what portions of a word pair, the alignment algorithm will attempt to align. Which mode to use is largely dependent on whether the words that will be compared are stems/roots. There are four modes: full, partial, beginning, and hybrid.

#### Full (global)

This mode aligns all segments in both words. If the words do not contain the same number of segments, then insertions/deletions will be indicated in the resulting alignment. This mode should be used when all words are known to be stems/roots.

#### Partial (local)

This mode only aligns the subsequences of the words that have the best alignment. The segments at the beginning and the end of the words that do not align are treated like affixes and ignored during comparison. This mode should be used when the words are known to contain affixes.

#### Beginning (half-local)

This mode is similar to **Partial** except it only attempts to align the beginning of the words. This mode should be used when the ends of words are known to be unstable or contain suffixes.

#### Hybrid (semi-global)

This mode is a combination of **Full** and **Partial**. The longer word will be partially aligned and the shorter word will be fully aligned. This mode is used when some of the varieties have words that contain affixes and some do not.

### Enable expansion/compression

If this setting is checked, then the alignment algorithm will attempt to align two segments with a single segment instead of indicating an insertion/deletion if the algorithm believes that it will result in a better overall alignment. Typically, this setting is disabled, because the syllabifier combines all segments at the same syllable position into a single complex segment. This allows the alignment algorithm to align complex segments, such as consonant clusters or diphthongs, to align with simple segments.

### Reward segment pairs proportional to their frequency of correspondence

If this setting is checked, then the alignment algorithm will reduce the phonetic distance for a segment pair based on how frequently the segments correspond in a particular variety pair. The more frequently the segments correspond, the greater the phonetic distance is reduced. The alignment algorithm uses the probability of correspondence for a segment pair to determine how much the phonetic distance is reduced. See the section on [likely cognate identification](Comparison-Settings#likely-cognate-identification) below for more information on how the probability is computed.

### Penalize segment pairs in different syllable positions

If this setting is checked, then the alignment algorithm will increase the phonetic distance for a segment pair where each segment is in a different syllable position. This setting will cause the alignment algorithm to favor alignments where the segments are both onsets, codas, or nuclei for a syllable.

### Features

This table contains the weights for features and feature values that are used to compute the phonetic distance between segments. The phonetic distance is computed according to the following formula:

<pre style="background-color:white;">
<!--- Generated using http://latex.codecogs.com/gif.latex?\delta(p,q) = $\displaystyle\sum_{f \in R} \operatorname{diff}(p,q,f) \times \operatorname{weight}(f) -->
<img src="delta-eq.gif" border="0"/>
</pre>

where _p_ and _q_ are the segments to be compared, _R_ is the set of relevant features for the segments, and _diff_ is the difference between the weights of the feature values of the specified feature for the specified segments. If both segments are vowels, then the set of relevant features contains all of the features that have the **Vowel** column checked. If one or both of the segments are consonants, then the set of relevant features contains all of the features that have the **Consonant** column checked.

### Contextual sound classes

This table contains the sound classes that the alignment algorithm will look for within the context of sound correspondences. Each sound correspondence will be associated with an environment based on the specified contextual sound classes. The order of the sound classes is significant, in that it searches the left and right environments for the first sound class that matches. Word boundaries can be included in segment-based classes by using the hash character (#), in order to look for word-initial and word-final sound correspondences.

## Likely cognate identification

This section contains all of the settings for identifying likely cognates. Cog uses an expectation-maximization (EM) algorithm in order to overcome the chicken-and-egg problem that linguists face when trying to identify cognates and sound correspondences from word list data.<sup><a href="#ref3">[3]</a></sup> The EM algorithm uses an iterative approach that consists of two steps, the E-step and the M-step. During the E-step, the algorithm identifies cognates, aligns each word pair, and identifies regular sound correspondences. During the M-step, the algorithm estimates a conditional probability distribution of a segment in one variety corresponding to a segment in the other variety given an environment. The probability distribution is estimated based on the sound correspondence frequencies gathered in the E-step. The probability distribution is smoothed using Witten-Bell Smoothing.<sup><a href="#ref4">[4]</a></sup> The algorithm continues in this fashion until the probability distribution converges. This algorithm was inspired by Melamed's work on machine translation and Kondrak's CORDI system.<sup><a href="#ref5">[5]</a></sup><sup><a href="#ref6">[6]</a></sup> An important thing to note is that this algorithm is inherently asymmetric. The conditional probability distribution assumes a specific directionality for sound correspondences. A drawback of the asymmetric approach used by the algorithm is that different results might be obtained if the directionality is reversed.

### Initial cognate threshold

Initially, the cognate identification algorithm does not know which word pairs are cognates, so it must make an educated guess to begin the process. The algorithm computes the phonetic similarity for all word pairs and assumes that any word pair that has a similarity which is greater than or equal to this threshold is a cognate. A conservative threshold will ensure better results, but might cause the algorithm to take longer to converge.

### Method

Currently, Cog provides three methods for identifying likely cognates.

- [Blair](Blair-Method-Settings)
- [Phonetic](Phonetic-Method-Settings)
- [Dolgopolsky](Dolgopolsky-Method-Settings)

## References

<ol>
<li id="ref1" name="ref1">Levenshtein, V. (1966). Binary Codes Capable of Correcting Deletions, Insertions, and Reversals. <i>Soviet Physics Doklady, 10</i>(8), 707–710.</li>
<li id="ref2" name="ref2">Kondrak, G. (2000). A New Algorithm for the Alignment of Phonetic Sequences. In <i>Proceedings of NAACL 2000</i> (pp. 288-295). Seattle, WA: ACL.</li>
<li id="ref3" name="ref3">Dempster, A. P., Laird, N. M., & Rubin, D. B. (1977). Maximum Likelihood from Incomplete Data via the EM Algorithm. <i>Journal of the Royal Statistical Society, Series B, 39</i>(1), 1-38.</li>
<li id="ref4" name="ref4">Witten, I. H. & Bell, T. C. (1991). The Zero-frequency Problem: Estimating the Probabilities of Novel Events in Adaptive Text Compression. <i>IEEE Transactions on Information Theory, 37</i>, 1085-1094.</li>
<li id="ref5" name="ref5">Melamed, I. (2000). Models of Translational Equivalence among Words. <i>Computational Linguistics, 26</i>(2), 221-249.</li>
<li id="ref6" name="ref6">Kondrak, G. (2002). Determining Recurrent Sound Correspondences by Inducing Translational Models. In <i>Proceedings of COLING 2002</i> (pp. 1-7). Stroudsburg, PA: ACL.</li>
</ol>
