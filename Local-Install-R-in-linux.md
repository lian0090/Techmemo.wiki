# Local Install R 
http://stackoverflow.com/questions/13146852/r-2-15-install-in-redhat
* Install GFortran
  *  download gcc-5.1.0.tar.gz 
     
          tar -xvzf gcc-5.1.0.tar.gz
          mkdir gcc-build
          mkdir gcc-trunk
          cd gcc-build

 * download MPC, MPFR, GMP, move them into the GCC source code

          tar -xf ../mpfr-3.1.2.tar.xz
          mv -v mpfr-3.1.2 mpfr
          tar -xf ../gmp-6.0.0a.tar.xz
          mv -v gmp-6.0.0 gmp
          tar -xf ../mpc-1.0.3.tar.gz
          mv -v mpc-1.0.3 mpc
          ../gcc-5.1.0/configure  --prefix=$HOME/gcc-trunk --enable-languages=c,fortran 
          make
          make install
  * References
    * Install GCC
    https://gcc.gnu.org/install/configure.html
    * GFortran page
    https://gcc.gnu.org/wiki/GFortranSource
    * Install GCC when need MPC, MPFR, GMP
    http://www.linuxfromscratch.org/lfs/view/development/chapter05/gcc-pass1.html
    
* Use specific version of GCC

Make uses some standard variables in order to determine which tools to use. the C-compiler variable is called "CC". You can set the CC variable, either directly in your Makefile
       ` CC=/opt/gcc-4.0.1/bin/gcc`
Or you can pass it on the command line like so:
`make CC=/opt/gcc-4.0.1/bin/gcc`
the third option is set /opt/gcc-4.0.1/bin into your search path.
`export PATH=/opt/gcc-4.0.1/bin:$PATH`
    
* create a directory in which you want to install R, e.g. /mnt/research/quantgen/RLib. 
* Download R source code from CRAN: R-3.2.0.tar.gz

        tar -zxvf R-3.2.0.tar.gz
        cd R-3.2.0
        ./configure --prefix=/mnt/research/quantgen/RLib/ --enable-R-shlib \
        CC="gcc " \
        CXX="g++ " \
        OBJC="gcc " \
        F77="gfortran " \
        FC="gfortran " 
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


  