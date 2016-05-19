- if we have one big file(ex, size 1G), but number of mapper is smaller than expected. 
- then, split input file upto the expected number and upload those files to hdfs.
```
split_num=20
split -l$((`wc -l < item.txt`/20)) item.txt
```
- and set pig script
```
set pig.splitCombination false
```