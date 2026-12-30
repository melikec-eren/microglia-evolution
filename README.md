# Microglia across species

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25788946.svg)](https://doi.org/10.5281/zenodo.25788946)

Is the way microglia spend their mitochondrial budget conserved across evolution?

**Status:** first pass complete. The allocation profile is broadly conserved across nine
species; a phylogenetic signal is present among mammals; an apparent respiratory chain
gradient across species turned out to be an artefact of gene symbol matching.

## Data 

Microglia were profiled across nine species spanning more than 450 million years of
evolution by Geirsdottir et al. (Cell, 2019), with a separate count table per species
(GEO GSE134706): zebrafish, chicken, sheep, mouse, rat, hamster, marmoset, macaque and
human. Mitochondrial pathways come from MitoCarta 3.0 (mouse).

## The measure

Within each species, each pathway is scored as the mean expression of its genes minus the
mean of all other measured MitoCarta genes. This asks how a species allocates its
mitochondrial budget, and needs no comparison population in each species, which is just as
well because none is available.

## Orthologues, and a trap

Matching genes by upper-casing symbols looked adequate and was not. With symbol matching,
respiratory chain subunits appeared to fall along a clean evolutionary gradient: OXPHOS
subunits scored +3.38 in zebrafish, +2.62 in chicken, around +1.6 to +2.2 in rodents and
sheep, and +1.10 to +1.68 in primates. The reading would have been that microglia spend
relatively less on respiration as one moves toward primates.

The gradient is an artefact. Respiratory chain subunits are among the most conserved genes
in the genome, so in distant species they survive symbol matching while less conserved
genes do not; the baseline of "other MitoCarta genes" shrinks and fills with them, and
their relative weight inflates. Restricting to the 313 genes matched in all nine species
removes the ordering entirely: hamster then scores highest, above zebrafish, and sheep
falls below the primates.

Orthologues were therefore taken from Ensembl BioMart, mapping mouse genes to each species
directly. Coverage is limited by the orthologue tables rather than by evolutionary distance:
1004 MitoCarta genes are measured in mouse, 962 in human, 923 in rat, 821 in zebrafish,
774 in hamster and 636 in chicken.

## What is conserved

Across the nine species, pairwise Spearman correlation between pathway profiles runs from
0.56 to 0.84. Nothing falls below 0.56. The structure partly follows phylogeny: mouse and
rat correlate at 0.84, mouse and hamster at 0.81, human and macaque at 0.80.

Carbohydrate metabolism, lipid metabolism, the SLC25A carriers and general mitochondrial
metabolism vary least between species.

## A phylogenetic signal among mammals

![All 35 three-against-four splits of the seven mammals](primate_grouping_test.png)

Restricting to the seven mammals, where orthology is most reliable, gives 405 MitoCarta
genes measured in all of them and 51 pathways to score.

With three primates against four other mammals, no single pathway can reach significance:
the smallest two-sided p this test can return is 0.057. The question was therefore asked
of the whole profile rather than of single pathways. Of the 35 ways to split seven species
into a group of three and a group of four, the primate split separates the most pathways
completely, 8 of 51, which gives an exact p of 0.029. The second best split, with 7, is the
rodent clade. Random splits reach 4 or 5.

Where the primates differ, they score lower on mitochondrial proteases, the TCA cycle,
protein homeostasis, protein import, autophagy and apoptosis, and higher on mitochondrial
ribosome assembly, complex I and OXPHOS assembly factors, folate and one-carbon metabolism
and amino acid metabolism. The mitochondrial ribosome itself is lower in primates while its
assembly machinery is higher, a dissociation a simple global artefact would not produce.

## Limitations

The margin is modest: 8 separations against 5 for the best random split, on an expectation
of about 3. More importantly, "primate" is not only a clade here. The human samples come
from surgically resected brain tissue and the others from healthy animals, so sample
provenance is confounded with phylogeny and cannot be separated in this dataset. It is tested directly in the follow-up analyses below. Scores are
relative within MitoCarta and say nothing about mitochondrial mass. Most species contribute
three samples, so within-species variance is barely estimated.

## Code

The scoring, the nulls and the power calculations come from [mitoscore](https://github.com/melikec-eren/mitoscore), a small tested package pulled out of this work.

## Public data

- Microglia across nine species: GEO GSE134706
- Orthologues: Ensembl BioMart
- MitoCarta 3.0, Broad Institute

## Related

The pathway scoring approach and the mitochondrial allocation signature tested here were
developed in [microglia-mitochondria](https://github.com/melikec-eren/microglia-mitochondria).

## Follow-up analyses

Three questions left open by the main analysis, each tested against the data.

### Does the primate difference come from how the tissue was obtained?

The human microglia in this dataset come from surgical resections, while the
animals were perfused normally. If surgical stress drove the result, human
should behave as an outlier and the signal should disappear without it.

With human removed, macaque and marmoset separate 9 of 51 pathways, ranking
third of the 15 possible two-species groupings (exact p = 0.200). This is not
significant, and with only two species the smallest attainable p is 0.067, so
the test is underpowered rather than negative. The direction is preserved:
proteases, the TCA cycle, protein homeostasis and protein import are lower in
the two non-human primates, and folate and one-carbon metabolism and amino
acid metabolism are higher, as in the full analysis.

Four further checks argue against the confound. Dropping human changes the
pathway effect vector least of the three primates (r = 0.895, against 0.835
for macaque and 0.863 for marmoset), so human is the primate that carries the
least of the signal. Human is the most extreme species on only 4 of 51
pathways, behind sheep (11), hamster (10) and rat (10), and its mean absolute
z score sits mid-table. On stress and damage pathways human is consistently
low rather than high: reactive oxygen species and glutathione metabolism
-1.44, heme synthesis -1.32, detoxification -1.02, autophagy -0.90, apoptosis
-0.69, which is the opposite of what surgical injury would produce, and
macaque follows the same direction. Finally, removing each species' global
offset leaves the exact test unchanged.

Tissue provenance does not explain the result. The honest limit is that
without human the test cannot reach significance, so the finding is not shown
to be independent of the human samples, only not driven by them.

### Is the difference spread across each pathway or carried by a few genes?

It is carried by a few genes. In the two largest separating pathways, gene
level concordance is at background: 53.9 per cent of 102 genes in
mitochondrial central dogma and 57.1 per cent of 63 genes in translation go in
the pathway's direction, against a 46.7 per cent background. The small
pathways that are individually significant overlap heavily, sharing 12 to 18
genes between proteases, protein homeostasis and protein import, so they are
not independent findings.

No single gene is responsible. Removing Htra2 leaves 6 of 51 pathways
separated, removing Mrpl54 leaves 7, removing both leaves 6, and the primate
grouping stays top in each case. Removing the ten genes with the largest
primate effect collapses the result to 3 of 51 (rank 13 of 35, p = 0.371), but
that selection is circular, since those genes define the contrast.

Two controls show the collapse is not a general fragility. Across 200 random
removals of ten genes the primate grouping stays top in 94 per cent of draws
and never falls to rank 13 or worse. Removing the ten most variable genes
across species, or the ten genes carrying the rodent contrast, leaves 7 of 51
separated with the primate grouping still top; only one gene is shared between
the rodent list and the primate list.

The signature therefore rests on roughly ten orthologues: Abat, Sfxn5, Plscr3,
Aass, Acsm5, Mthfd1l, Myo19, Mrpl54, Htra2 and Agmat. It should be described
as a narrow signature, not as a coordinated pathway-wide shift.

### Is the signature specific to microglia?

It is not. The primate contrast was compared with an independent human versus
mouse contrast in macrophages outside the brain, using uninfected control
samples only: human alveolar and monocyte-derived macrophages (GSE236156),
mouse alveolar macrophages (GSE212203) and mouse bone marrow-derived
macrophages (GSE162620).

Over 360 orthologues the two contrasts correlate at r = 0.283 (Spearman
0.266). Six of the ten signature genes are measured in all three macrophage
tables, and all six run in the same direction as in microglia (binomial
p = 0.031).

The correlation is specific to the primate and rodent axis. A sheep contrast
gives r = -0.038 and a hamster contrast r = -0.069, both inside a shuffled
gene null of plus or minus 0.11, while human versus mouse gives +0.342 and
human versus all rodents +0.273. The marmoset versus mouse contrast gives
+0.246 while sharing no samples with the macrophage data, so the shared signal
cannot be an artefact confined to the human samples.

The mitochondrial difference is therefore better described as a property of
primate macrophages than of primate microglia.

### Is it specific to myeloid cells?

It is not. Adult heart, kidney and liver from human, rhesus macaque, mouse and
rat, profiled in a single study with one pipeline (Cardoso-Moreira et al.,
Nature 2019; ArrayExpress E-MTAB-6814, E-MTAB-6813, E-MTAB-6798 and
E-MTAB-6811), give a primate versus rodent contrast that correlates with the
microglial contrast at r = 0.266 across 403 orthologues (p = 6e-08). The
macaque versus mouse comparison reaches r = 0.326. Sheep and hamster contrasts
give r = 0.008 and r = 0.015, inside a shuffled gene null of plus or minus
0.09.

The two datasets share no samples and come from different laboratories, so the
agreement is not a technical signature of one study. The mitochondrial
difference between primates and rodents is therefore general: it is present in
non-immune tissue at a magnitude comparable to microglia and to peripheral
macrophages. What the main analysis detected in microglia is a reflection of
that general difference rather than a property of microglia.

### Limitations of the follow-up analyses

The exact grouping test is sensitive to how orthologues are matched. Matching
on gene symbols gives 405 genes across 51 pathways, with 8 pathways separated,
the primate grouping ranked first and no tie, so p = 0.029. Adding Ensembl
orthologue identifiers gives 512 genes across 58 pathways, with 10 pathways
separated, but a rodent and sheep grouping separates 10 as well, so the
tie-inclusive p is 0.057. The result should be read as suggestive rather than
established.

Replicates were collapsed to one profile per species before scoring, so no
per-gene uncertainty is available.

The macrophage comparison draws its two species from separate submissions, so
a technical difference between them could resemble a species difference. The
marmoset control above limits but does not remove this concern.

The tissue comparison uses one replicate set per organ at adult stages only,
and the developmental series was not otherwise used. Whether the general
primate and rodent difference reflects biology, annotation quality or genome
assembly differences is not resolved here.

## Author

Melike Cansel Eren, ORCID [0000-0001-8629-6145](https://orcid.org/0000-0001-8629-6145)
