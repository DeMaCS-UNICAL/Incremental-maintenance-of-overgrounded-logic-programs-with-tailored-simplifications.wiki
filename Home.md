<h1 align="center">Incremental Maintenance of Overgrounded Logic Programs with Tailored Simplifications<h1/><h2 align="center">Giovambattista Ianni, Francesco Pacenza, Jessica Zangari<br/>Department of Mathematics and Computer Science, University of Calabria, Italy<h2/>

**e-mail:** lastname@mat.unical.it - [https://www.mat.unical.it](https://www.mat.unical.it)

# Table of Contents
1. [Benchmarks](#benchmark)<br/>
 1.1. [Content Caching](#mmedia)<br/>
 1.2. [Pacman-10](#pacman10)<br/>
 1.3. [Pacman-20](#pacman20)<br/>
 1.4. [Pacman-30](#pacman30)<br/>
 1.5. [N-queens (choice points)](#nqueens)<br/>
2. [How to run the experiments](#runexperiments)<br/>
 2.1. [Pacman](#pacmantest)<br/>
 2.2. [Mmedia](#mmediatest)<br/>
  2.2.1. [I<sup>2</sup>-DLV execution](#mmediatest_i2dlv)<br/>
  2.2.2. [Ticker execution](#mmediatest_ticker)<br/>
 2.3. [N-queens](#nqueenstest)
3. [Additional Material](#additionalmaterial)<br/>
 3.1. [Encodings](#encodings)<br/>
 3.2. [CSV](#csv)<br/>
4. [Binaries, Github repository and misc](#binaries)<br/>


<a name="benchmarks"></a>
# Benchmarks
<a name="mmedia"></a>
## **Content Caching**
### Time performance
_I<sup>2</sup>DLV_ | _I<sup>2</sup>DLV_+SOLVER
:-------------------------:|:-------------------------:
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/mmedia_ground.png" width="455"/>  |  <img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/mmedia_times.png" width="455"/>

### Input program size
PROGRAM SIZE |
:-------------------------:|
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/mmedia_size.png" width="455"/>|

Detailed _mmedia.csv_ file can be downloaded [here](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/mmedia.csv).

<a name="pacman10"></a>
## **Pacman size 10**
### Time performance
_I<sup>2</sup>DLV_ | _I<sup>2</sup>DLV_+SOLVER
:-------------------------:|:-------------------------:
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman10_ground.png" width="455"/>  |  <img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman10_times.png" width="455"/>

### Input program size
PROGRAM SIZE |
:-------------------------:|
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman10_size.png" width="455"/> |

Detailed _pacman10.csv_ file can be downloaded [here](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman10.csv).

<a name="pacman20"></a>
## **Pacman size 20**
### Time performance
_I<sup>2</sup>DLV_ | _I<sup>2</sup>DLV_+SOLVER
:-------------------------:|:-------------------------:
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman20_ground.png" width="455"/>  |  <img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman20_times.png" width="455"/>

### Input program size
PROGRAM SIZE |
:-------------------------:|
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman20_size.png" width="455"/>|

Detailed _pacman20.csv_ file can be downloaded [here](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman20.csv).

<a name="pacman30"></a>
## **Pacman size 30**
The benchmarks `Pacman-10`, `Pacman-20` and `Pacman-30` differ in the extension of the predicate _distance_, which is limited to a grid of respectively 10x10, 20x20 and 30x30 tiles. Results of the benchmark `Pacman-30` are those presented in our paper. 

### Time performance
_I<sup>2</sup>DLV_ | _I<sup>2</sup>DLV_+SOLVER
:-------------------------:|:-------------------------:
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman30_ground.png" width="455"/>  |  <img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman30_times.png" width="455"/>

### Input program size
PROGRAM SIZE |
:-------------------------:|
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman30_size.png" width="455"/>|

Detailed _pacman30.csv_ file can be downloaded [here](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman30.csv).

<a name="nqueens"></a>

## **N-queens choice points**
_I<sup>2</sup>DLV+SOLVER WITH SIMPLIFICATIONS_ | _I<sup>2</sup>DLV+SOLVER WITHOUT SIMPLIFICATIONS_
:-------------------------:|:-------------------------:
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/nqueens_choicePoints_isd.png" width="455"/>  |  <img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/nqueens_choicePoints_no_isd.png" width="455"/>


<a name="additionalmaterial"></a>


<a name="runexperiments"></a>

# HOW TO RUN THE EXPERIMENTS
First of all you need to unzip the `idlv_incremental.zip` archive available in our [code page](https://github.com/DeMaCS-UNICAL/Incremental-maintenance-of-overgrounded-logic-programs-with-tailored-simplifications) and, then, you have to move in the ICLP2020 benchmarks folder. This package is comprehensive of binaries, program encodings, inputs and any other related files.

Run the shell command
  * `cd ./idlv-incremental/ICLP2020_benchmarks`

You can run all the tests using the I<sup>2</sup>-DLV version with or without the simplification/desimplification steps. If you want to test the performance of the system **with** the simplification/desimplification steps, you need to pass as argument of the executable the option `--isd` followed by the option `--istats=1` to get also some statistics overview.
  * `../idlv-incremental/i2dlv --isd --istats=1 < file.xml`

If you want to test the basic version of I<sup>2</sup>-DLV (**without** the simplification/desimplification steps), just run the same command as before without the `--isd` option
  * `../idlv-incremental/i2dlv --istats=1 < file.xml`

Where `file.xml` is the template command stub file to be specified in order to run the test at hand. 
Our reference operating system was Ubuntu 18.04.3 Server LTS 64bit.  
 
<a name="pacmantest"></a>

## **PACMAN BENCHMARK**
The Pacman benchmark can be run with different visibility horizons for the Pacman character. You can change the visibility horizon simply running the script `updatePacmanHorizon.sh`. The horizon can be specified through an ARGV parameter that can be 10, 20 or 30 depending from the value you want to set. The visibility horizon influences the number of cells in the game grid that can be seen by the Pacman.
  * `./updatePacmanHorizon.sh [VALUE]` 

The Pacman benchmark can be run by passing to I<sup>2</sup>-DLV the input file `pacman.xml`. The system will produce in output a series of ground programs stored in the folder `pacman/pacman_ground`. Each ground program corresponds to a reasoning shot repeated over the knowledge base with a new set of input facts.
  * `../idlv-incremental/i2dlv --isd --istats=1 < pacman.xml`

To disable the desimplification/simplification strategy presented in the ICLP 2020 submission, one can just omit the `--isd` switch:
  * `../idlv-incremental/i2dlv --istats=1 < pacman.xml`

Each of the produced ground programs can be solved using one of the solvers provided in this suite (`dlv2` or `clingo5.4`).
  * `../solver/dlv2 --mode=wasp < pacman/pacman_ground/shot.X`

or

  * `../solver/clingo5.4 --mode=clasp pacman/pacman_ground/shot.X`

<a name="mmediatest"></a>

## **MMEDIA BENCHMARK**
The Content Caching benchmark (`mmedia`) has been run using both _`I`<sup>`2`</sup>`-DLV`_`+external_solver` and `Ticker`.

<a name="mmediatest_i2dlv"></a>

### **_I<sup>2</sup>-DLV_+external_solver execution**
Mmedia benchmark can be run by passing to I<sup>2</sup>-DLV the input file `mmedia.xml`. The system will produce in output a series of ground programs stored in the folder `mmedia/mmedia_ground`. Each ground program correspond to a next shot repeted over the knowledge base with a new set of input fact.
  * `../idlv-incremental/i2dlv --isd --istats=1 < mmedia.xml`

To disable the desimplification/simplification strategy presented in the ICLP 2020 submission, one can just omit the `--isd` switch:
  * `../idlv-incremental/i2dlv --istats=1 < pacman.xml`

Each produced ground program can be solved using one of the solver provided in this suite (`dlv2` or `clingo5.4`).
  * `../solver/dlv2 --mode=wasp < mmedia/mmedia_ground/shot.X`

or

  * `../solver/clingo5.4 --mode=clasp mmedia/mmedia_ground/shot.X`


<a name="mmediatest_ticker"></a>

### **Ticker execution**
The Content Caching benchmark can be run using the `Ticker` system, by invoking the [distributed-sr](http://distributed-stream-reasoner.ainf.at/distributed-system/prototype/download/) engine in a single node configuration. 
A detailed user guide on how to `download, install` and `execute` the distributed-sr and the Ticker systems can be found [here](http://distributed-stream-reasoner.ainf.at/distributed-system/prototype/download/). The system can be run with the same input parameter we used for our experiments using
this [script](https://www.mat.unical.it/pacenza/storage/incremental-idlv/runDstream.sh) which can be run either as:

  * `./runDstream.sh incremental 2> output.txt`

for running the Ticker system, or as

  * `./runDstream.sh clingo 2> output.txt`

for using clingo in non-incremental mode.

<a name="nqueenstest"></a>

## **N-QUEENS BENCHMARK**
The N-Queens benchmark can be reproduced simply running the following commands.
 * `../idlv-incremental/i2dlv --isd --choice-rewriting=0 --istats=1 < nqueens.xml`

To disable the desimplification/simplification strategy presented in the ICLP 2020 submission, one can just omit the `--isd` switch:
  * `../idlv-incremental/i2dlv --choice-rewriting=0 --istats=1 < nqueens.xml`

Then, each produced ground program can be solved using one of the solver provided in this suite (`dlv2` or `clingo5.4`).
  * `../solver/dlv2 --mode=wasp < nqueens/nqueens_ground/shot.X`

or
  * `../solver/clingo5.4 --mode=clasp nqueens/nqueens_ground/shot.X`

# Additional Material

<a name="encodings"></a>

## Encodings
An archive containing program encodings only is available [here](https://www.mat.unical.it/pacenza/storage/incremental-idlv/encodings/encodings.zip)

<a name="csv"></a>

## CSV data
All the data used in the plots can be found at the following links.
* [mmedia.csv](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/mmedia.csv)
* [pacman10.csv](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman10.csv)
* [pacman20.csv](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman20.csv)
* [pacman30.csv](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman30.csv)
* [nqueens_choicePoints.csv](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/nqueens_choicePoints.csv)

## Binaries, github repository and misc

<a name="binaries"></a>
Further encodings, binaries and much else are available from our [code page](https://github.com/DeMaCS-UNICAL/Incremental-maintenance-of-overgrounded-logic-programs-with-tailored-simplifications)

<a name="team"></a>

# Core Team [<img src="https://link.springer.com/springerlink-static/images/svg/email.svg" alt title="Send e-mail" width="20" height="20" />](mailto:ianni@mat.unical.it,pacenza@mat.unical.it,zangari@mat.unical.it)

* Giovambattista Ianni
* Francesco Pacenza
* Jessica Zangari


