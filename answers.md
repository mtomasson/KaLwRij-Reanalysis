# Independent review | 20 December 2026

**Decision for Seshat.** Use the package for historical evidence and hypothesis generation. Raw-read validation and direct B6 comparison remain open. This is an independent computational cross-check within Astra, without external peer review.

## What changes scientifically?

S6 rows 1362–1363 list two nearby Tnfrsf22 exon 1 deletions as frameshifts. We verified both deleted strings in mm10, used the reverse strand, and modeled c.84_88del and c.90del together on NM_023680.5. The 10-leucine run at residues 21–30 becomes eight leucines. With only these two edits, the predicted protein goes from 180 to 178 residues and the remaining sequence is unchanged. No premature stop appears. This conditional result says nothing about preserved function. S5 lists ten more missense calls here, including Q79P. Neither phase nor correct placement in this repetitive region follows from the pooled “hom” labels.

**Decisive test.** Compare sequences spanning unique flanks around the entire repeat with reference, both single-edit and joint models. Review ambiguous mappings and other local substitutions or insertions. Count distinct templates by strand and assay. The current gap-pattern file is a screen only. Different alignments can encode the same haplotype. If unique flanks are absent, report unresolved. Individual-level fixation cannot be inferred from pooled reads.

Samsn1 remains the clearest published structural anchor (S4 row 797, Fig 2 and S2 Fig). Distinguish germline susceptibility from transplant biology. A later 5TGM1 study found primary growth and metastatic behavior differed in their response to re-expression. Host immune recognition is a potential confounder. This does not resolve spontaneous BIP causality. See https://pmc.ncbi.nlm.nih.gov/articles/PMC7475304/ .

## What reproduces?

S5 has 19,042 alleles at 19,041 positions. The two chr9:3002194 alternates are C and T. The 1,128 nonsynonymous labels exclude four stop gains and one stop loss. All 29 Table 1 entries match S5 by gene, position and a complete coding/protein annotation after stop spelling normalization. Prediction accuracy was not tested. S6 has 3,401 alleles at 3,400 starts. S4 has 1,060 rows and 1,057 distinct nine-column records, including 905 DEL rows. Even distinct records can describe one event, as with Rfpl3s rows 480 and 481. See review_20261220/tests.log.

Six male littermates contributed pooled WGS DNA per Methods. SRR1963589 and SRR1963600 together represent WGS and WXS under SAMN03465563. They cannot establish independent biological replication. Recover original exome sample assignments before claiming the four-way intersection. The archive manifest provides no direct B6 comparator. The array, human GWAS and expression experiments have separate denominators and were outside this recount.

## Technical review and restart

Original ZIP SHA256 40efee19f22943161cf6e0a958bc6ddcf1119bae2bd6f29d930045831590bd57. All 11 original inputs verified. Original smoke tests reproduced the archived audit files byte for byte. In this revision audit.py preserves multiple alleles per position and rejects ambiguous Table 1 matches. check.py excludes supplementary alignments from pileups and ignores skipped-region alignments in the gap screen. test.py now challenges the supplementary flag. independent.py reads original worksheets separately and translates both coding models. Run bash smoke.sh from the root. See review_20261220/tests.log. Original workbooks remain unmodified.

The host had 18 GB free. No FASTQs were downloaded. No S5 or Table 1 read support, depth, concordance, junction, B6 genotype or discovery result exists yet. Use README.md on a larger compute host, starting with the WXS pilot then WGS. The full pipeline remains untested. Use a separate B6 germline sample with known substrain and matching reference before interpreting direct contrasts. For the optional comparison, require both sample and reference provenance independently of file names.

Reference snapshots used by independent.py are in review_20261220. The UCSC interval is zero-based half-open and S6 uses one-based coordinates.

- https://api.genome.ucsc.edu/getData/sequence?genome=mm10;chrom=chr7;start=143649518;end=143649570
- https://www.ncbi.nlm.nih.gov/nuccore/NM_023680.5 (CDS, NP_076169.2)
- https://doi.org/10.1371/journal.pone.0127828
