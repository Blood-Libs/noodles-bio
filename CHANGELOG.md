# Changelog

All notable changes to `noodles_bio` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **FASTA, `.fai` Index & Sequence Utilities (`fasta.blood`):**
  - Multi-line FASTA parser (`parse_fasta`, `parse_fasta_bytes`) supporting CRLF/LF, `>name [description]` headers, and blank-line skipping; configurable line-wrapping writer (`write_fasta`, `write_fasta_record`, `format_fasta`).
  - Samtools-compatible `.fai` indexer (`index_fasta`, `index_fasta_bytes`), parser/writer (`parse_fai`, `write_fai`), `FaiRecord.byte_offset_1based`, and 1-based inclusive slicing (`FastaRecord.slice`, `slice_fasta_with_fai`).
  - Fast `[u8]` sequence primitives: zero-allocation `is_valid_dna_iupac` (`@budget(max_heap_allocs: 0)` proven) & `is_valid_rna_iupac`, case-preserving IUPAC `complement_base`/`complement`/`reverse_complement`/`revcomp`, `gc_content`, and full 64-codon NCBI Table 1 DNA/RNA translation (`translate_codon`, `translate_dna`, `translate_dna_to_stop`).
- **FASTQ & Phred Quality (`fastq.blood`):**
  - Strict 4-line FASTQ parser/writer (`parse_fastq`, `parse_fastq_bytes`, `parse_fastq_with_encoding`, `write_fastq`, `write_fastq_record`) validating `seq.len() == qual.len()` and ASCII Phred+33 (`33..=126`) or Phred+64 (`64..=126`).
  - Phred quality toolkit: zero-allocation `is_valid_phred`, `phred_score`, `phred_char`, `phred64_to_phred33`, `phred33_to_phred64`, `phred_error_probability`, `mean_quality`, `mean_error_probability`, `q20_ratio`, `q30_ratio`, `fraction_at_least_q`, and sliding-window `trim_low_quality`.
- **VCF 4.3 (`vcf.blood`):**
  - Complete VCF 4.3 header parser/writer (`##fileformat`, `##INFO`, `##FORMAT`, `##FILTER`, `##contig`, `##ALT`, quoted string escaping `\"`/`\\`, generic `##key=value`, and `#CHROM` column header).
  - Typed `VcfRecord` parser/writer with header-guided `VcfInfoValue` decoding (`Flag`, `Int`/`Ints`, `Float`/`Floats`, `Char`/`Chars`, `Str`/`Strs`), `FORMAT`/`VcfSample` accessors, `GT` genotype parser (`parse_vcf_genotype`, `ploidy`, `is_phased`, `is_missing`, `zygosity` `HomRef`/`Het`/`HomAlt`/`Missing`, `format`), and `VariantKind` classification (`Snv`, `Mnv`, `Insertion`, `Deletion`, `Indel`, `Symbolic`, `Ref`).
- **GFF3 (`gff.blood`):**
  - GFF3 parser/writer supporting `##gff-version`, `##sequence-region`, `###`, `#` comments, `##FASTA` cutoff with optional embedded FASTA capture (`parse_gff`, `parse_gff_bytes_with_options`), 9-column validation (`strand`, `phase`, `score`), multi-value attributes (`Parent=a,b`), and RFC 3986 percent-encoding/decoding (`gff_percent_encode`, `gff_percent_decode`).
- **BED (`bed.blood`):**
  - BED3, BED4, BED6, and BED12 parser/writer (`parse_bed`, `parse_bed_bytes`, `parse_bed_record`, `write_bed`, `write_bed_record`, `write_bed_record_with_format`) skipping `track`/`browser`/`#` headers, validating `start <= end`, `score` in `0..=1000`, `itemRgb`, and strict BED12 exon block geometry, plus `len()` and `overlaps()`.
- **SAM 1.6 & CIGAR (`sam.blood`):**
  - SAM 1.6 parser/writer for headers (`@HD`, `@SQ`, `@RG`, `@PG`, `@CO`), 11 mandatory alignment columns with SEQ/CIGAR/QUAL consistency checks, 16-bit `SamFlags` bitmask helpers, and typed optional tags (`A`, `i`, `f`, `Z`, `H`, `B` across `c/C/s/S/i/I/f`).
  - Full CIGAR codec (`M/I/D/N/S/H/P/=/X` and `*`) with `alignment_reference_len`, `alignment_query_len`, and zero-allocation `is_valid_cigar` (`@budget(max_heap_allocs: 0)` proven).
- **Verification Suite:** 29 Blood test functions (including `@budget(max_heap_allocs: 0)` proofs, 7 `std.Tape` property roundtrip/involution suites, and trap-free arbitrary raw byte fuzzing across all parsers).
