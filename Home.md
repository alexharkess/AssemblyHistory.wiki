# Dogwood (_Cornus florida_) assembly

Genome size : ~1.5Gb haploid

Repeat content: 

## Falcon assembly 1
```
[General]
# list of files of the initial subread fasta files
input_fofn = input.fofn
input_type = raw
#input_type = preads
# The length cutoff used for seed reads used for initial mapping
length_cutoff = 4000
# The length cutoff used for seed reads usef for pre-assembly
length_cutoff_pr = 4000

# Cluster queue setting
job_type= torque

sge_option_da = -l nodes=1:ppn=4:AMD,walltime=48:00:00,mem=32gb
sge_option_la = -l nodes=1:ppn=6:AMD,walltime=48:00:00,mem=24gb
sge_option_pda = -l nodes=1:ppn=4:AMD,walltime=48:00:00,mem=32gb
sge_option_pla = -l nodes=1:ppn=2:AMD,walltime=48:00:00,mem=10gb
sge_option_fc = -l nodes=1:ppn=24:jlmnode,walltime=48:00:00,mem=64gb
sge_option_cns = -l nodes=1:ppn=8:AMD,walltime=48:00:00,mem=50gb


# concurrency settgin
pa_concurrent_jobs = 48
cns_concurrent_jobs = 48
ovlp_concurrent_jobs = 48

# overlapping options for Daligner
pa_HPCdaligner_option = -v -dal128 -t16 -H15000 -e0.75 -M24 -l4800 -k18 -h480 -w8 -s100
ovlp_HPCdaligner_option = -v -dal128  -M24 -k24 -h1024 -e.96 -l2500 -s100 -H15000

pa_DBsplit_option = -x500 -s50
ovlp_DBsplit_option = -x500 -s50

# error correction consensus optione
falcon_sense_option = --output_multi --min_idt 0.70 --min_cov 3 --local_match_count_threshold 2 --max_n_read 200 --n_core 6

# overlap filtering options
overlap_filtering_setting = --max_diff 100 --max_cov 100 --min_cov 1 --bestn 10 --n_core 24
```

Assembly:

```
Total length of sequence:	811639125 bp
Total number of sequences:	25250
N25 stats:			25% of total sequence length is contained in the 1398 sequences >= 103606 bp
N50 stats:			50% of total sequence length is contained in the 3979 sequences >= 61548 bp
N75 stats:			75% of total sequence length is contained in the 8561 sequences >= 31652 bp
Total GC count:			289444955 bp
GC %:
```