Reading the Fed: FOMC Minutes as Data
Objective

I turned 26 years of Federal Reserve meeting minutes into numbers to see what text methods can and cannot tell us about how the Fed talks.

Methodology
Loaded the minutes of 243 FOMC meetings, from 2000-02-02 to 2026-07-29 (a copy saved on 4 October 2026).
Cleaned the text with NLTK: lowercase, letters only, tokenized, stop words and one- or two-letter words removed, and each word reduced to its dictionary form (lemmatized).
Built a TF-IDF matrix with scikit-learn: 243 documents by 5,000 terms (single words and word pairs used in at least 5 meetings and at most 85% of them).
Computed one TF-IDF score by hand with the textbook formula, and then wrote my own function, tfidf_score(), that computes it for any word in any document.
Scored each meeting's net sentiment, (positive − negative) / total words, and uncertainty, uncertainty words / total words, with short word lists in the style of Loughran-McDonald.
Plotted both scores over time with a 12-month rolling average, against four events: Lehman (2008), the taper tantrum (2013), COVID (2020) and the 2022 tightening.
Extension: compressed the TF-IDF matrix to 50 components with truncated SVD and clustered the minutes with K-Means (K=3).
Challenge: compared the meetings before and after March 2020 with histograms, box plots and a Welch t-test.
Key Findings
The top terms by average TF-IDF were messrs, july, loan and january. They are mostly month names and attendance lists, so part of the strongest signal in the matrix is when a meeting happened, not what was said.
Mean net sentiment was 0.007020. The most negative meeting was 2008-12-16 (−0.0192), the meeting that cut rates to near zero. Net sentiment was negative on average in 2008 and 2009.
The word lists missed events I expected them to catch. There was no uncertainty spike in 2013 or 2020, and sentiment stayed positive in 2022 (0.0059) while the Fed raised rates quickly. A word count measures words, not policy.
My tfidf_score() function passed the check and gave 0.01852 for "coronavirus" in the 15 March 2020 minutes and 0.01205 for "tariff" in the 7 May 2025 minutes. Neither word is on the sentiment lists. TF-IDF picks out what makes a meeting different, while "inflation" scores 0 because every set of minutes uses it.
Clustering (silhouette 0.166) mostly split the minutes into before and after about 2009. A third cluster of 27 documents turned out to be the year's first meeting, the organizational meeting with its rules and authorizations, rather than an economic period.
After March 2020, mean net sentiment fell from 0.008107 to 0.003127, and the share of meetings below zero went from 14.2% to 30.2%, driven by more negative words. Uncertainty did not rise (0.021894 before, 0.021087 after).
