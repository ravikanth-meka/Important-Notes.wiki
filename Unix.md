### To get rid of ^M characters in shell scripts, and properties files. 

Run the following commands in linux <br>

To verify ^M characters in linux script. <br>
cat –vte \<filename\> <br>
cat –vte prod.crmr_environment.env <br>

If ^M characters exist, run sed command as below. <br>
sed -i 's/\r$//' prod.crmr_environment.env <br>



### To sftp the file to different box
Make sure public keys are installed in destination server  <br>
Following command to be executed.<br>
scp -rC {sourceDirectory}/{File to be transferred} {Destination Fid user Name}@{Destination server}:{Destination directory "/ at the end"}


### To expose filesystem from unix server 
Have python installed in server. Run following command <br>
python -m SimpleHTTPServer 8089 &

### Split files to multiple files
split -l \<no: of lines\> \<input file name\>


********************************************************************* <br>
### day to day use<br>
***********************************************************************<br>

find -name "*gtk*"

find -mindepth 3 -name "*gtk*"<br>
/opt/rcast_vcs_prod/rcast/prd4/icg-runmanager/vcs/request

//To get 100 lines after the search String.<br>
grep -A100 'GSST Cycle for FORECAST_PERIOD' icg.log

### search zip files for string.<br>
zgrep -il S2HKFXCNH8 *181009*.txt.gz


### get the string and 60 lines after the string occurance, from a zip file.<br>
zgrep -A 60 S2HKFXCNH8 RCAST_VCS_REQUEST_20181004_1810091453254644.txt.gz > /tmp/S2HKFXCNH8.txt

zgrep -A 60 S2H01TDI01 RCAST_VCS_REQUEST_20181004_1902271020212563.txt > /tmp/S2H01TDI01.txt

zless RCAST_VCS_REQUEST_20181004_1810091453254642.txt.gz

find . -name "*.cs" | xargs grep "GetTypes" -bn --color=auto

find . -name "*20181004*" | xargs grep "S2H01TDI01"

find . -name "*181009*" | xargs grep "S2H01ALM02"


bash-4.1$ zgrep -A 60 S2H01TDI01 RCAST_VCS_REQUEST_20181004_1810091453254642.txt.gz > /tmp/S2H01TDI01.txt <br>
bash-4.1$ vi /tmp/S2H01TDI01.txt


cut -f3 -d"|" S2H01TDI01.txt | sort -u <br>
156969HK7110730297<br>
156969HK7112170003<br>
156969HK7113640022<br>
156969HK7120110030<br>

scp -r tm54208@<source server>:/opt/rcast_vcs_prod3/icg/BACKUP/CRMR_FEEDS/MFVC_20180731.tar.bz2 /tmp/crmr_feeds_20181004/

### Mounting Directories<br>
To check which directories mounted<br>
df -k    <br>

### To mount existing setup<br>
mount -aft<br>

### To verify what is setup <br>
ls -lrt /etc/fstab<br>
cat /etc/fstab<br>

### To mount specific directory<br>
mount -t nfs njpublnx4.nam.nsroot.net:/xenv /xenv<br>

/opt/rcast_vcs_prod/rcast/VCS/pv_feeds/20190307 <br>
find . -name "*"| xargs grep  "S2SCOILCL"

/opt/rcast_vcs_prod/rcast/VCS/pv_feeds/20190228/ <br>
find . -name "*"| xargs grep  "S2SCOILCL"

grep S2SCOILCL ./* |cut -d"|" -f4 |sort -u <br>

grep S2EIMAUTO1 included_positions_20190307.log | cut -d"|" -f3  <br>

### find file from zip file without extracting.  <br>
tar -tjf 20181011.tar.bz2 |grep S2AUSBD1 <br>
20181011/B7F2/vcs.B7F2_S2AUSBD1_20181011.fs.0 

### extract file from zip file without extracting complete file. <br>
tar -xjf 20181011.tar.bz2 20181011/B7F2/vcs.B7F2_S2AUSBD1_20181011.fs.0  /tmp/tm54208/


### Fetch specific column in psv from each row <br>
awk -F"|" '{print $76}' test.psv | awk 'NF > 0' >> test_column.csv

