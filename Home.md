Welcome to the cmonkey-python wiki!

[MEME Setup](MEME)

## MEME Suite notes

cmonkey-python was tested with MEME 4.3.0. To install this MEME version, the following procedure was used:

<pre>
  wget http://meme.nbcr.net/downloads/old_versions/meme_4.3.0.tar.gz
  ./configure --prefix=/opt/local --enable-dependency-tracking --enable-opt --disable-shared --disable-fast-install --enable-serial --enable-build-libxml2 --enable-build-libxslt --enable-static --with-gnu-ld
  make test
  sudo make install
</pre>
Place /opt/local/bin in your search path so cmonkey-python can find the MEME tools. You can of course, set the prefix to be anywhere else, as long as you make sure that the MEME tools can be found in the search path later.

## EC2 Setup (Performed using Ubuntu Oneiric Ocelot)

1. Search AMI from list of Ubuntu AMIs (e.g. oneiric 64 east): http://cloud.ubuntu.com/ami/
2. click on desired AMI ID -> will open in AWS console
3. select your desired instance size and security (e.g. large instance and HTTP/SSH open)
4. Define keypair, launch instance and log in
5. Install the required software

<pre>
  sudo apt-get update
  sudo apt-get install r-base-core
  sudo apt-get install python-scipy
  sudo apt-get install python-rpy2
  sudo apt-get install python-beautifulsoup
  sudo apt-get install python-mysqldb
  sudo apt-get install git
</pre>

Download MEME suite (see notes about MEME), note that MEME requires csh in order to run:

<pre>
  sudo apt-get install csh
</pre>

Get cmonkey-python:

<pre>
  git clone https://github.com/weiju/cmonkey-python.git
  cd cmonkey-python
  ./run_tests.sh
</pre>