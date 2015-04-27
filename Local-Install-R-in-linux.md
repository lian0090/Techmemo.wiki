# Local Install R 
http://stackoverflow.com/questions/13146852/r-2-15-install-in-redhat

* create a directory in which you want to install R, e.g. /mnt/research/quantgen/RLib. 
* Download R source code from CRAN: R-3.2.0.tar.gz

        tar -zxvf R-3.2.0.tar.gz
        cd R-3.2.0
        ./configure --prefix=/mnt/research/quantgen/RLib/ --enable-R-shlib
        make
        make install

* Add /mnt/research/quantgen/RLib/ to your PATH environment variable. 

        vi .bash_profile 
        export PATH=/mnt/research/quantgen/RLib/bin/:$PATH.
#Local Install R Packages

* from command line

 R CMD INSTALL -l dirName pkgName
* from R

 .libPaths() will show the default installation directory
  The package will be installed to the RLib you set up in .Renviron file. 

       vi ~/.Renviron
       R_LIBS=~/Rlibs


  