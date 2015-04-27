http://stackoverflow.com/questions/13146852/r-2-15-install-in-redhat

create a directory in which you want to install R, e.g. /mnt/research/quantgen/RLib. 
Download R source code from CRAN: R-3.2.0.tar.gz
tar -zxvf R-3.2.0.tar.gz
cd R-3.2.0
./configure --prefix=/mnt/research/quantgen/RLib/ --enable-R-shlib
make
make install
Add /mnt/research/quantgen/RLib/ to your PATH environment variable. 
vi .bash_profile 
export PATH=/mnt/research/quantgen/RLib/bin/:$PATH.
If all the steps above worked correctly, you have R installed, and you can start it from your terminal.