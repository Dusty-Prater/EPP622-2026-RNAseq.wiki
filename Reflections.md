> 1. Within your list of top DEGs, what is the log 2 fold expression between normal and cold stress for COR and CBF? (See figure 9 in the paper) Are the COR and CBF up or down regulated in the cold stressed samples?



> 2. Walk through your mapping qc and featureCounts output. What fraction of reads mapped uniquely? Is anything in those numbers a red flag, and how would you know? What percent of reads are unmapped, multimapping and no feature? What do each of these categories mean? Is anything in those numbers a red flag, and how would you know?

> 3. Look at your PCA or sample-distance plot. Do the samples group by treatment? If a replicate misbehaves in an RNASeq analysis, what would you do about it in a real project and what are the consequences of dropping it?

Looking at our PCA, we see a strong separation of the two treatments into two groups which align with our time treatment, with a shocking 96% variance explained by PC1. PC2 is less impressive with 3% variation explained, but it is trying to tease apart the samples from the initial time treatment. 

It looks like we have tighter grouping of samples in our 3 hr treatment than 0 hr treatment, with one particular 3 hr treatment far away from the other two. When I run into a replicate that bucks the trend, I first look to see if there is anything that could have caused it to be different (e.g. was it grown closer to a light source, did they all come from the same supplier, did the janitor scare you while you were taking the measurement, etc.). If there is a likely cause, then I would be more inclined to get rid of it (we risk our statistical power, but we might get a cleaner trend). If I can't find a reason for why it is that way, then I would be more inclined to keep it. We might be getting a weaker trend, but it could be good to preserve it incase there is some underlying variation in our samples (e.g. polyploidy, cryptic population structure, a plastic response that is unique to individuals, etc.). I personally lean towards keeping things that look weird in the final analysis; unless I am absolutely sure that there was some error I made that gave the weird result, I keep the weird stuff and caveat my findings. 


> 4. Counting reads per gene requires an annotation. Name one specific way your annotation choice (its completeness, how it handles isoforms, how reads on feature boundaries are assigned) could change which genes come out significant.
