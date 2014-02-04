## MEME Suite notes

Tested version include 4.3.0, 4.8.1 and 4.9.0 and cmonkey-python can automatically detect the installed version, provided it is in the executable search path. It is recommended to apply all available MEME patches to ensure maximum stability. Please see the installation instructions for MEME for further details.

### MEME 4.3.0

To install this MEME version, the following procedure was used:

<pre>
  wget http://ebi.edu.au/ftp/software/MEME/4.3.0/meme_4.3.0.tar.gz
  tar -xvzf meme_4.3.0.tar.gz; cd meme_4.3.0
  ./configure --prefix=&lt;your prefix&gt; --enable-dependency-tracking --enable-opt --disable-shared --disable-fast-install --enable-serial --enable-build-libxml2 --enable-build-libxslt --enable-static --with-gnu-ld
  make
  make test
  sudo make install
</pre>
Place `<your prefix>/bin` in your search path so cmonkey-python can find the MEME tools. You can of course, set the prefix to be anywhere else, as long as you make sure that the MEME tools can be found in the search path later.