# microglia-evolution
Conserved and divergent mitochondrial programmes in microglia across species, using public data

# Microglia across species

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
provenance is confounded with phylogeny and cannot be separated in this dataset. Scores are
relative within MitoCarta and say nothing about mitochondrial mass. Most species contribute
three samples, so within-species variance is barely estimated.

## Public data

- Microglia across nine species: GEO
  [GSE134706](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE134706)
- Orthologues: Ensembl BioMart
- MitoCarta 3.0, Broad Institute

## Related

The pathway scoring approach and the mitochondrial allocation signature tested here were
developed in [microglia-mitochondria](https://github.com/melikec-eren/microglia-mitochondria).

## Author

Melike Cansel Eren, ORCID [0000-0001-8629-6145](https://orcid.org/0000-0001-8629-6145)
