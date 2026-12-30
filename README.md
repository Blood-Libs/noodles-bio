# `noodles_bio`

Pure Blood `v0.0.26` bioinformatics core standard format parsers, writers, indexers, and sequence utilities inspired by [`zaeleus/noodles`](https://github.com/zaeleus/noodles) — covering **FASTA + `.fai`**, **FASTQ + Phred33/64**, **VCF 4.3**, **GFF3**, **BED (BED3/4/6/12)**, and **SAM 1.6 + CIGAR**.

- **Zero capabilities (`caps: []`)**, **0 `unsafe`**, **0 `extern service`**, **0 OS/disk I/O** (100% over `[u8]` / `str` in memory), **0 external dependencies** (Blood `std` only).
- **Portable across targets:** runs identically on native LLVM, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Zero-allocation hot-path validators:** 256-byte O(1) lookup tables and **`@budget(max_heap_allocs: 0)`** verified proofs on `is_valid_dna_iupac`, `is_valid_rna_iupac`, `is_valid_phred`, and `is_valid_cigar`.
- **Property-tested & fuzzed:** `std.Tape` tests verify `revcomp(revcomp(s)) == s`, lossless `write -> parse` roundtrips across all 6 formats, exact `is_valid_cigar` / `parse_cigar_bytes` parity, and trap-free execution on arbitrary raw bytes.

## Installation

```sh
blood pkg add github:Blood-Libs/noodles-bio@v0.1.0
```

## Quick Examples

### FASTA, `.fai` Index & Sequence Primitives

```blood
let fasta_src: str = ">chr1 Homo sapiens\nACGTACGT\nTGCA\n"
let recs: Vec<noodles_bio.FastaRecord> = noodles_bio.parse_fasta(fasta_src)?
let fai: Vec<noodles_bio.FaiRecord> = noodles_bio.index_fasta(fasta_src)?

// 1-based inclusive slicing directly via FAI index
let sub: Vec<u8> = noodles_bio.slice_fasta_with_fai(fasta_src, fai[0u64], 3u64, 10u64)?
assert sub == recs[0u64].slice(3u64, 10u64)?

// Zero-alloc IUPAC validation, case-preserving reverse complement, GC content & NCBI Table 1 translation
assert noodles_bio.is_valid_dna_iupac("AcGtRySwKmBdHvN")
let rc: Vec<u8> = noodles_bio.revcomp("AcGtRySwKmBdHvN")?
assert noodles_bio.revcomp(rc.view_of())? == [65u8, 99u8, 71u8, 116u8, 82u8, 121u8, 83u8, 119u8, 75u8, 109u8, 66u8, 100u8, 72u8, 118u8, 78u8]
assert noodles_bio.gc_content("ACGT") == 0.5
assert noodles_bio.translate_dna_to_stop("ATGGCCATTGTAATGGGCCGCTGA") == "MAIVMGR"
```

### FASTQ & Phred Quality Scores

```blood
let fq_src: str = "@read1 lane=1\nGGACGTACTTTT\n+\n!!IIIIII!!!!\n"
let reads: Vec<noodles_bio.FastqRecord> = noodles_bio.parse_fastq(fq_src)?
let trimmed: noodles_bio.FastqRecord = noodles_bio.trim_low_quality(reads[0u64], .Phred33, 4u64, 20u8)?
assert noodles_bio.q30_ratio(trimmed.quality.view_of(), .Phred33)? == 1.0

// Phred64 -> Phred33 conversion & error probability
let q33: Vec<u8> = noodles_bio.phred64_to_phred33("@JTh~")?
let err_q30: f64 = noodles_bio.phred_error_probability(30u8) // 0.001
```

### VCF 4.3, Genotypes & Variant Classification

```blood
let doc: noodles_bio.VcfDocument = noodles_bio.parse_vcf(vcf_text)?
let rec: view noodles_bio.VcfRecord = doc.records.get_view(0u64) ?? fail noodles_bio.BioError.Empty
assert rec.is_pass()
assert rec.primary_variant_kind() == .Snv
assert rec.get_info("DP") == .Some(.Int(14i64))

let gt: noodles_bio.VcfGenotype = noodles_bio.parse_vcf_genotype("1|0")?
assert gt.ploidy() == 2u64 && gt.is_phased() && gt.zygosity() == .Het
```

### GFF3, BED12 & SAM 1.6 / CIGAR

```blood
// GFF3 with multi-value attributes and embedded ##FASTA
let gff: noodles_bio.GffDocument = noodles_bio.parse_gff(gff_text)?
let parents: Vec<str> = gff.records[1u64].parents()

// BED3/4/6/12 with strict exon block validation
let bed: Vec<noodles_bio.BedRecord> = noodles_bio.parse_bed(bed_text)?
assert bed[0u64].len() == 100u64

// SAM 1.6 + CIGAR (zero-alloc validator + reference/query lengths + typed optional tags)
assert noodles_bio.is_valid_cigar("8M2I4M1D3M")
let cigar: noodles_bio.Cigar = noodles_bio.parse_cigar("8M2I4M1D3M")?
assert cigar.alignment_reference_len() == 16u64
assert cigar.alignment_query_len() == 17u64
let sam: noodles_bio.SamDocument = noodles_bio.parse_sam(sam_text)?
assert sam.records[0u64].is_paired() && sam.records[0u64].is_mapped()
```

## Module Overview

| File | Scope |
|---|---|
| `error.blood` | Unified `BioError` (`@derive(Copy, Eq, Show)`) with line/offset diagnostics and `.format()` |
| `util.blood` | 256-byte O(1) IUPAC/hex LUTs, strict numeric parsers, line/column byte scanners |
| `fasta.blood` | FASTA parser/writer, `.fai` indexer/parser/writer/slicer, IUPAC validation, revcomp, GC, NCBI Table 1 translation |
| `fastq.blood` | FASTQ 4-line parser/writer, Phred33/Phred64 validation & conversion, mean Q/Q20/Q30/error prob, sliding-window trimmer |
| `vcf.blood` | VCF 4.3 header & record parser/writer, typed `INFO`, `FORMAT`/`SAMPLES`, `GT` genotype analyzer, `VariantKind` classifier |
| `gff.blood` | GFF3 directive/record parser/writer, `##FASTA` capture, RFC 3986 percent-encoding/decoding, multi-value attributes |
| `bed.blood` | BED3/4/6/12 parser/writer, `track`/`browser`/`#` header skipping, RGB & strict BED12 block geometry checks |
| `sam.blood` | SAM 1.6 header & record parser/writer, `SamFlags`, full CIGAR codec (`is_valid_cigar` 0-alloc), optional tags `A/i/f/Z/H/B` |

## Upstream Parity Matrix vs `zaeleus/noodles`

Studied upstream commit: `51605079686be873bf85b9285220eb08398d1b70`.

| Format / Crate | Implemented in `noodles_bio` (`v0.1.0`) | Not Included in `v0.1.0` (Phase 2 / Out of Pure-Text Scope) |
|---|---|---|
| **`noodles-fasta`** | Multi-line FASTA parse/write (CRLF/LF, configurable wrap), `.fai` indexer/parser/writer, 1-based inclusive slicing, case-preserving IUPAC complement/revcomp, zero-alloc `is_valid_dna_iupac`, GC content, NCBI Table 1 translation | Disk `IndexedReader`/`Repository`, BGZF/GZI `.gzi` random access, async I/O |
| **`noodles-fastq`** | 4-line FASTQ parse/write (CRLF/LF), Phred33 & Phred64 validation/conversion, error probability, mean Q, Q20/Q30, sliding-window `trim_low_quality` | FASTQ `.fai` indexing, async I/O |
| **`noodles-vcf`** | VCF 4.3 headers (`##fileformat`, `##INFO`, `##FORMAT`, `##FILTER`, `##contig`, `##ALT`, quoted escapes, `#CHROM`), typed `INFO`, `FORMAT`/`SAMPLES`, `GT` parser (ploidy, phasing, zygosity), `VariantKind` classification | Binary BCF (`noodles-bcf`), Tabix/CSI indexing, VCF 4.4/4.5 draft extensions, BGZF streaming |
| **`noodles-gff`** | GFF3 directives (`##gff-version`, `##sequence-region`, `###`, `##FASTA` with embedded FASTA capture), 9-column records, strand/phase, multi-value attributes, RFC 3986 percent-encoding/decoding | Tabix/CSI indexed queries, async I/O |
| **`noodles-bed`** | BED3/4/6/12 (and BED5/9) parse/write, `track`/`browser`/`#` header skipping, `score` (`0..=1000`), `itemRgb`, strict BED12 exon block validation, `len`/`overlaps` | BED3+N arbitrary custom extra fields beyond col 12, Tabix indexing |
| **`noodles-sam`** | SAM 1.6 headers (`@HD`, `@SQ`, `@RG`, `@PG`, `@CO`), 11 mandatory alignment fields, 16-bit `SamFlags`, full CIGAR codec (`M/I/D/N/S/H/P/=/X` + zero-alloc `is_valid_cigar`), optional tags `A/i/f/Z/H/B` (`c/C/s/S/i/I/f`) | Binary BAM (`noodles-bam`), CRAM (`noodles-cram`), BAI/CSI indexes, MD/NM recalculation against reference |

## Known Limitations

- **Text Formats in Memory Only:** By design (`caps: []`), all parsers operate on `[u8]` / `str` slices in memory. Callers decompressing `.gz`/`.bgz` files can combine Blood `std.compress` with `noodles_bio`.
- **Binary HTS Formats (BAM / CRAM / BCF / Tabix / CSI):** Planned for a future phase or companion package; `noodles_bio` `v0.1.0` focuses on the 6 canonical text bioinformatics standards.

## Credits & License

- Licensed under the **MIT License** — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
- Inspired by [`zaeleus/noodles`](https://github.com/zaeleus/noodles) (MIT License, Copyright (c) 2018 Michael Macias).
