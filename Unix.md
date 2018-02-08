### To get rid of ^M characters in shell scripts, and properties files. 

Run the following commands in linux

To verify ^M characters in linux script.
cat –vte <filename>
cat –vte prod.crmr_environment.env

If ^M characters exist, run sed command as below.
sed -i 's/\r$//' prod.crmr_environment.env
