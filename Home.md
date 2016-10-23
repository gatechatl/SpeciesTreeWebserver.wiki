# SpeciesTreeWebserver

## Introduction
The species tree reconstruction webserver [1] consists of a series of phylogenetic tools for estimating species trees from phylogenomic data: 1) rooting gene trees with outgroup species, 2) estimating species trees from the rooted gene trees using STAR [2], MP-EST [3], NJst methods [4], 3) bootstrap analyses for the species tree reconstruction methods (STAR, MP-EST, and NJst). 

### Install the following program:
C++

    yum install gcc gcc-c++ autoconf automake

g77 fortran

    yum install gcc-gfortran

readline-devel

    yum install readline-devel

ts-0.7.1.tar.gz

phylip-3.69.tar.gz

DendroPy-3.12.0.tar.gz

For R installation (See http://pj.freefaculty.org/blog/?p=315)

    ./configure --with-readline=no --with-x=no

zlib-1.2.8.tar.gz

    export PATH=$HOME/packages/bin:$PATH

    export LD_LIBRARY_PATH=$HOME/packages/lib:$LD_LIBRARY_PATH 

    export CFLAGS="-I$HOME/packages/include" 

    export LDFLAGS="-L$HOME/packages/lib" 

bzip2-1.0.6.tar.gz

xz-5.2.2.tar.gz

    ./configure --prefix=$HOME/packages

    make -j3

    make install

pcre-8.38.tar.gz

    ./configure --enable-utf8 --prefix=$HOME/packages

curl-7.47.1.tar.gz

    ./configure

    make -j3

Phybase_1.5.tar.gz

    R CMD INSTALL ape_3.0-5.tar.gz

    R CMD INSTALL gee_4.13-18.tar.gz

    R CMD INSTALL Matrix_1.0-9.tar.gz

    R CMD INSTALL nlme_3.1-104.tar.gz

