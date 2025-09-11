# Balogun
next-generation sequencing
1  pwd
    2  ls
    3  echo 'Balogun'
    4  mkdir Balogun
    5  mkdir biocomputing && cd biocomputing
    6  wget https://raw.githubusercontent.com/josoga2/dataset-repos/main/wildtype.fna
    7  wget https://raw.githubusercontent.com/josoga2/dataset-repos/main/wildtype.gbk
    8  wget https://raw.githubusercontent.com/josoga2/dataset-repos/main/wildtype.gbk 
    9  mv wildtype.fna ../Balogun/
   10  rm wildtype.gbk.1
   11  cd ../Balogun
   12  grep -i 'tatatata' wildtype.fna
   13  grep -i 'tatatata' wildtype.fna > mutant_sequences.txt
   14  cd ../biocomputing
   15  grep -v "^LOCUS" wildtype.gbk | wc -l
   16  grep "LOCUS" wildtype.gbk | awk '{print $3}'
   17  grep "SOURCE" wildtype.gbk | head -1
   18  grep "/gene=" wildtype.gbk
   19  clear && history
/content/biocomputing# cd ..
ls Balogun
ls biocomputing
mutant_sequences.txt  wildtype.fna
wildtype.gbk
