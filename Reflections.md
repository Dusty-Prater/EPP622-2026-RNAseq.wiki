> 1. Within your list of top DEGs, what is the log 2 fold expression between normal and cold stress for COR and CBF? (See figure 9 in the paper) Are the COR and CBF up or down regulated in the cold stressed samples?

I took the `star_featurecounts_results_annotated.csv` and filtered it in R to only show me rows with "COR" or "CBF" in their Gene Names, which gave me 28 hits and 15 were the actual hits. It looks like almost all of the genes were upregulated in the 3 hr group relative to the 0 hr group. It looks like the genes that were upregulated anywhere from 0.4 to 9.6 on the log fold change scale. This makes sense as these were genes associated with cold stress response. 

| Name | Gene Name | Log2FoldChange | padj |
|---|:---:|---|---|
| AT3G57150 | AtCBF5; AtNAP57; CBF5; NAP57; TRUB1 | -0.52044660 | 3.831936e-12 |
| AT2G42450 | COR15A; LEA24 | 0.26821021 | 1.403357e-01 |
| AT3G50830 | ATCOR413-PM2; COR413-PM2 | 0.43496338 | 1.386313e-10 |
| AT2G15970 | ATCOR413-PM1; ATCYP19; COR413-PM1; FL3-5A3; WCOR413; WCOR413-LIKE | 0.56792514 | 2.503481e-19 |
| AT1G29395 | COR413-TM1; COR413IM1; COR414-TM1; DEG25 | 0.91178086 | 1.389840e-10 |
| AT5G15970 | AtCor6.6; COR6.6; KIN2 | 1.04382542 | 2.545831e-45 |
| AT2G42540 | AtCOR15A; COR15; COR15A | 1.54776203 | 2.033079e-11 |
| AT5G52310 | COR78; LTI140; LTI78; RD29A | 1.85502382 | 1.389520e-112 |
| AT1G20440 | AtCOR47; COR47; RD17 | 2.21552692 | 0.000000e+00 |
| AT2G42530 | COR15B | 3.94329746 | 4.527091e-43 |
| AT5G42900 | COR27 | 5.14709367 | 3.027492e-14 |
| AT4G33980 | COR28; HUP41 | 6.96986865 | 1.635852e-12 |
| AT5G51990 | CBF4; DREB1D | 8.76071572 | 2.265255e-58 |
| AT4G25490 | ATCBF1; CBF1; DREB1B | 9.37111293 | 2.902119e-87 |
| AT4G25470 | ATCBF2; CBF2; DREB1C; FTQ4 | 9.48700269 | 0.000000e+00 |
| AT4G25480 | ATCBF3; CBF3; DREB1A | 9.62767279 | 1.573077e-109 |



> 2. Walk through your mapping qc and featureCounts output. What fraction of reads mapped uniquely? Is anything in those numbers a red flag, and how would you know? What percent of reads are unmapped, multimapping and no feature? What do each of these categories mean? Is anything in those numbers a red flag, and how would you know?

When looking at our MultiQC file from Star, it looks like we had pretty conssitent read mapping across samples (~97% give or take). Similalrly we had around 1% of reads be unmapped because they were too short. I do see some vairablity in total read count, but it seems like that wasn't too concerning. I might be concerned if I had one sample that generated a lot more or a lot less reads, as we are mapping data from the same species to the same reference genome. 
<img width="913" height="320" alt="image" src="https://github.com/user-attachments/assets/9e00833e-3e58-4eef-a20c-3a79783de2ac" />


When I look at the MultiQC file for Feature Counts, we have good assignment overall (around 96% across samples). We do have around 3% total for unassigned reads. The different categories are explaining the different reasons why some reads didn't get assigned to a specific gene. For **multimapping**, the software is saying a given read maps to two or more different locations in the genome, so it can't confidently say which gene it came from. For **no features**, this means that our read doesn't map to a known gene region, so it could be some kind of RNA contamination or from a undiscovered gene. 

<img width="697" height="247" alt="image" src="https://github.com/user-attachments/assets/f646ec3f-87e1-4529-b8f2-b53fd4a6b56c" />


When I look at our CSV file, I see pretty consistent things, except for some *NA*s scattered about. I am not sure if it is a software quirk or something biological. Like the first gene I pulled was `gene-AT1G01046` that had NA's for microRNA of unknown function. Given that, I am thinking that this gene was very lowly expressed to the point where it wasn't registering on our log scale.  


> 3. Look at your PCA or sample-distance plot. Do the samples group by treatment? If a replicate misbehaves in an RNASeq analysis, what would you do about it in a real project and what are the consequences of dropping it?

Looking at our PCA, we see a strong separation of the two treatments into two groups which align with our time treatment, with a shocking 96% variance explained by PC1. PC2 is less impressive with 3% variation explained, but it is trying to tease apart the samples from the initial time treatment. 

It looks like we have tighter grouping of samples in our 3 hr treatment than 0 hr treatment, with one particular 3 hr treatment far away from the other two. When I run into a replicate that bucks the trend, I first look to see if there is anything that could have caused it to be different (e.g. was it grown closer to a light source, did they all come from the same supplier, did the janitor scare you while you were taking the measurement, etc.). If there is a likely cause, then I would be more inclined to get rid of it (we risk our statistical power, but we might get a cleaner trend). If I can't find a reason for why it is that way, then I would be more inclined to keep it. We might be getting a weaker trend, but it could be good to preserve it incase there is some underlying variation in our samples (e.g. polyploidy, cryptic population structure, a plastic response that is unique to individuals, etc.). I personally lean towards keeping things that look weird in the final analysis; unless I am absolutely sure that there was some error I made that gave the weird result, I keep the weird stuff and caveat my findings. 


> 4. Counting reads per gene requires an annotation. Name one specific way your annotation choice (its completeness, how it handles isoforms, how reads on feature boundaries are assigned) could change which genes come out significant.
