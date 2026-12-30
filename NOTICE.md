# Third-Party Notices and Specification References

`noodles_bio` (`github:Blood-Libs/noodles-bio`) is an independent, clean-room port written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/disk I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

- **Repository:** <https://github.com/zaeleus/noodles> (`noodles-fasta`, `noodles-fastq`, `noodles-vcf`, `noodles-gff`, `noodles-bed`, `noodles-sam`)
- **Commit SHA Studied:** `51605079686be873bf85b9285220eb08398d1b70`
- **Original Copyright & Author:** Copyright (c) 2018 Michael Macias
- **Original License:** MIT License (reproduced in [LICENSE](LICENSE))
- **Note:** This library is an independent Blood implementation inspired by `noodles`'s data models, validation semantics, and test fixtures; it contains no copied Rust source code and is not affiliated with or endorsed by the `zaeleus/noodles` authors.

## Open Bioinformatics Specifications Implemented

### 1. FASTA, FAI Index, IUPAC Nucleotide Codes & NCBI Genetic Code Table 1
- **References:**
  - samtools `faidx` specification (<https://www.htslib.org/doc/faidx.html>)
  - Nomenclature Committee of the International Union of Biochemistry (NC-IUB) IUPAC nucleotide ambiguity codes
  - NCBI Standard Genetic Code (`transl_table=1`, <https://www.ncbi.nlm.nih.gov/Taxonomy/Utils/wprintgc.cgi>)
- **Scope:** Multi-line CRLF/LF FASTA parser & line-wrapping writer, `.fai` 5-column indexer/parser/writer and direct 1-based inclusive slicing, case-preserving IUPAC complement/reverse complement, GC fraction, DNA/RNA codon translation, and zero-allocation `is_valid_dna_iupac`.

### 2. FASTQ & Phred Quality Scores
- **Reference:** P. J. A. Cock et al., *The Sanger FASTQ file format for sequences with quality scores, and the Solexa/Illumina FASTQ variants*, Nucleic Acids Research 38(6), 2010 (<https://doi.org/10.1093/nar/gkp1137>)
- **Scope:** 4-line FASTQ parsing/writing, Phred+33 (`33..=126`, Q0..Q93) and Phred+64 (`64..=126`, Q0..Q62) validation & conversion, error probability (`10^(-Q/10)`), mean quality, Q20/Q30 ratios, and sliding-window quality trimming.

### 3. VCF 4.3 — The Variant Call Format Specification
- **Reference:** Global Alliance for Genomics and Health (GA4GH) / SAMtools HTS-specs *The Variant Call Format (VCF) Version 4.3 Specification* (<https://samtools.github.io/hts-specs/VCFv4.3.pdf>)
- **Scope:** Meta-information headers (`##fileformat`, `##INFO`, `##FORMAT`, `##FILTER`, `##contig`, `##ALT`, `#CHROM`), quoted string escaping (`\"`, `\\`), header-typed `INFO` values, `FORMAT`/`SAMPLES` parsing, `GT` genotype analysis (ploidy, phasing, zygosity), and `VariantKind` classification.

### 4. GFF3 — Generic Feature Format Version 3
- **Reference:** The Sequence Ontology *Generic Feature Format Version 3 (GFF3)* (<https://github.com/The-Sequence-Ontology/Specifications/blob/master/gff3.md>)
- **Scope:** Directives (`##gff-version`, `##sequence-region`, `###`, `##FASTA` with optional embedded FASTA parsing), 9-column tab-delimited features, strands (`+`/`-`/`.`/`?`), CDS phases (`0`/`1`/`2`/`.`), multi-value attributes (`Parent=a,b`), and RFC 3986 percent-encoding/decoding.

### 5. BED — Browser Extensible Data (BED3, BED4, BED6, BED12)
- **Reference:** UCSC Genome Browser *BED Format Specification* & GA4GH BEDv1 (<https://samtools.github.io/hts-specs/BEDv1.pdf>)
- **Scope:** 0-based half-open `[start, end)` intervals across BED3/BED4/BED6/BED12, `track`/`browser`/`#` header filtering, `score` (`0..=1000`), `itemRgb` (`R,G,B` / `0`), and strict BED12 exon block validation.

### 6. SAM 1.6 & CIGAR — Sequence Alignment/Map Format
- **Reference:** GA4GH / SAMtools HTS-specs *Sequence Alignment/Map Format Specification v1.6* (<https://samtools.github.io/hts-specs/SAMv1.pdf>)
- **Scope:** Header lines (`@HD`, `@SQ`, `@RG`, `@PG`, `@CO`), 11 mandatory alignment fields, 16-bit bitmask `FLAG` helpers, full CIGAR codec (`M/I/D/N/S/H/P/=/X` with reference/query alignment lengths and zero-allocation `is_valid_cigar`), and optional typed data tags (`A`, `i`, `f`, `Z`, `H`, `B` with `c/C/s/S/i/I/f` arrays).
