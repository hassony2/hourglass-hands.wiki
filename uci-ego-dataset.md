For code clarity in src/util/uciego.lua I moved all the files in the same folder : data/uciego/Seqs

I did from `data/uciego`

```shell
mkdir Seqs
cd Seqs
cp ../Seq1/* . 
for f in fr* ; do mv "$f" "seq1_$f" ; done
cp ../Seq2/* . 
for f in fr* ; do mv "$f" "seq2_$f" ; done
cp ../Seq3/* . 
for f in fr* ; do mv "$f" "seq3_$f" ; done
cp ../Seq4/* . 
for f in fr* ; do mv "$f" "seq4_$f" ; done
```
