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

Raw and self-corrected read length distribution:

```
RAW READS

Statistics for all reads of length 500 bases or more

      5,914,252 reads        out of       9,234,337  ( 64.0%)
 44,563,492,529 base pairs   out of  61,024,546,557  ( 73.0%)

          7,534 average read length
          4,280 standard deviation

  Base composition: 0.320(A) 0.178(C) 0.183(G) 0.319(T)

  Distribution of Read Lengths (Bin size = 1,000)

        Bin:      Count  % Reads  % Bases     Average
     57,000:          1      0.0      0.0       57722
     56,000:          0      0.0      0.0       57722
     55,000:          0      0.0      0.0       57722
     54,000:          0      0.0      0.0       57722
     53,000:          1      0.0      0.0       55776
     52,000:          0      0.0      0.0       55776
     51,000:          0      0.0      0.0       55776
     50,000:          1      0.0      0.0       53871
     49,000:          2      0.0      0.0       51959
     48,000:          2      0.0      0.0       50906
     47,000:          2      0.0      0.0       50212
     46,000:          6      0.0      0.0       48637
     45,000:          9      0.0      0.0       47491
     44,000:          8      0.0      0.0       46698
     43,000:         11      0.0      0.0       45871
     42,000:         18      0.0      0.0       44850
     41,000:         23      0.0      0.0       43923
     40,000:         45      0.0      0.0       42721
     39,000:         66      0.0      0.0       41612
     38,000:         75      0.0      0.0       40743
     37,000:        111      0.0      0.0       39793
     36,000:        169      0.0      0.0       38775
     35,000:        214      0.0      0.1       37850
     34,000:        298      0.0      0.1       36895
     33,000:        451      0.0      0.1       35868
     32,000:        548      0.0      0.2       34967
     31,000:        663      0.0      0.2       34118
     30,000:        917      0.1      0.3       33201
     29,000:      1,176      0.1      0.3       32294
     28,000:      1,462      0.1      0.4       31409
     27,000:      1,958      0.1      0.6       30471
     26,000:      2,467      0.2      0.7       29550
     25,000:      3,179      0.2      0.9       28616
     24,000:      4,208      0.3      1.1       27654
     23,000:      5,369      0.4      1.4       26699
     22,000:      7,064      0.5      1.8       25722
     21,000:      9,487      0.7      2.2       24716
     20,000:     12,724      0.9      2.8       23692
     19,000:     17,416      1.2      3.6       22644
     18,000:     24,991      1.6      4.6       21547
     17,000:     37,010      2.2      6.1       20405
     16,000:     54,916      3.2      8.1       19249
     15,000:     79,591      4.5     10.8       18121
     14,000:    111,430      6.4     14.5       17045
     13,000:    159,150      9.1     19.3       15986
     12,000:    237,564     13.1     25.9       14906
     11,000:    343,807     18.9     34.8       13848
     10,000:    534,799     28.0     47.3       12757
      9,000:    563,071     37.5     59.4       11934
      8,000:    447,637     45.0     67.9       11359
      7,000:    435,318     52.4     75.2       10817
      6,000:    449,314     60.0     81.8       10270
      5,000:    463,410     67.8     87.5        9718
      4,000:    476,047     75.9     92.3        9164
      3,000:    473,889     83.9     96.0        8624
      2,000:    438,565     91.3     98.5        8127
      1,000:    367,706     97.5     99.8        7706
          0:    145,886    100.0    100.0        7534



SELF-CORRECTED READS

Statistics for all reads of length 500 bases or more

      1,512,736 reads        out of       1,512,736  (100.0%)
 12,657,275,403 base pairs   out of  12,657,275,403  (100.0%)

          8,367 average read length
          2,238 standard deviation

  Base composition: 0.319(A) 0.179(C) 0.181(G) 0.321(T)

  Distribution of Read Lengths (Bin size = 1,000)

        Bin:      Count  % Reads  % Bases     Average
     26,000:          1      0.0      0.0       26733
     25,000:          0      0.0      0.0       26733
     24,000:          0      0.0      0.0       26733
     23,000:          0      0.0      0.0       26733
     22,000:          0      0.0      0.0       26733
     21,000:         11      0.0      0.0       21854
     20,000:         31      0.0      0.0       20791
     19,000:         90      0.0      0.0       19896
     18,000:        280      0.0      0.1       18868
     17,000:      1,398      0.1      0.3       17740
     16,000:      3,672      0.4      0.7       16867
     15,000:      7,954      0.9      1.7       16022
     14,000:     14,450      1.8      3.4       15213
     13,000:     23,589      3.4      5.9       14403
     12,000:     41,507      6.1      9.9       13527
     11,000:     74,787     11.1     16.7       12607
     10,000:    150,563     21.0     29.1       11580
      9,000:    244,680     37.2     47.4       10667
      8,000:    246,179     53.5     64.0       10008
      7,000:    247,635     69.9     78.7        9419
      6,000:    240,206     85.7     91.0        8880
      5,000:    161,033     96.4     98.1        8513
      4,000:     47,519     99.5     99.9        8394
      3,000:      2,981     99.7     99.9        8385
      2,000:      1,685     99.8    100.0        8378
      1,000:      1,678     99.9    100.0        8371
          0:        807    100.0    100.0        8367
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