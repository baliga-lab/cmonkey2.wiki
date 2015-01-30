### Installation (git)

Installation via git is the best way to keep your copy of cMonkey<sub>2</sub> up-to-date. However, there are additional dependencies that you will need to install separately. On Ubuntu, these can all be installed using

```
sudo apt-get install python-numpy python-scipy python-rpy2 python-beautifulsoup python-mysqldb python-xmlrunner python-biopython
```

Install git, and download and test the package:
```
sudo apt-get install git
git clone https://github.com/baliga-lab/cmonkey2.git
cd cmonkey2
./run_tests.sh
```

If you will be running the cmonkey viewer/monitor, you will need three extra python packages:

```
sudo apt-get install python-cherrypy3 python-routes python-jinja2
```

### Installation (Debian package)

To simplify system setup for [Debian-based systems](https://www.debian.org/misc/children-distros) (including Ubuntu, Mint, etc.), we have also made cMonkey<sub>2</sub> available as a [Debian package](http://networks.systemsbiology.net/gaggle/cmonkey2_1.0.3-1_all.deb) (last update: 12/12/2014).

You can install this together with all dependencies listed above, using

```
sudo dpkg -i cmonkey2*.deb
```
Depending on your configuration, this might result in dpkg reporting dependency issues. In this case, execute
```
sudo apt-get -f install
```
to instruct your Debian/Ubuntu system to install the required dependencies. Then, to reinstall from nothing, you will have to execute
```
sudo rm /usr/lib/python2.7/dist-packages/cmonkey
sudo dpkg -i cmonkey2*.deb
```
After installation, the command-line script 'cmonkey2' will be available to execute.

### MEME for motif finding

Note that in order to use MEME, you will need to have MEME installed and available in your <code>$PATH</code>. MEME is available [here](http://ebi.edu.au/ftp/software/MEME/index.html). cMonkey<sub>2</sub> is compatible with MEME versions 4.3.0, 4.8.x, 4.9.x and 4.10.x.

The cMonkey<sub>2</sub> distribution contains a MEME installation script which will download, configure, compile, and locally install the relevant MEME suite tools in the current working directory. MEME requires csh. Simply execute

```
sudo apt-get install csh   ## or tcsh
tools/install_meme.sh
```

### Usage

Using the Debian package will make the <code>cmonkey2</code> command available. It is recommended that you create a project directory for your run containing your gene expression file and run it from there. <code>cmonkey2</code> creates a <code>cache</code> and <code>out</code> directory in that directory by default.

```
cmonkey2 --organism <your organism> --ratios <your_ratios.tsv>
```

### Uninstall cmonkey2 from your system. 

```
dpkg -r cmonkey2
```

You can then uninstall all dependencies as needed.
