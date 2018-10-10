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
