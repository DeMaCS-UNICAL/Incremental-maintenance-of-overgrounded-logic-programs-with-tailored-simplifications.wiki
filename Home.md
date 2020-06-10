<h1 align="center">Incremental Maintenance of Overgrounded Logic Programs with Tailored Simplifications<h1/><h2 align="center">Giovambattista Ianni, Francesco Pacenza, Jessica Zangari<br/>Department of Mathematics and Computer Science, University of Calabria, Italy<h2/>

**e-mail:** lastname@mat.unical.it - [https://www.mat.unical.it](https://www.mat.unical.it)

**_I<sup>2</sup>DLV_ version:** 
Please, refer to our code page in order to get the encodings and the binary of **_I<sup>2</sup>DLV_** - [code page](https://github.com/DeMaCS-UNICAL/Incremental-maintenance-of-overgrounded-logic-programs-with-tailored-simplifications)

# Table of Contents
1. [Benchmarks](#benchmark)<br/>
 1.1. [Content Caching](#mmedia)<br/>
 1.2. [Pacman-10](#pacman10)<br/>
 1.3. [Pacman-20](#pacman20)<br/>
 1.4. [Pacman-30](#pacman30)
2. [Additional Material](#additionalmaterial)<br/>
 2.1. [Encodings](#encodings)<br/>
 2.2. [CSV](#csv)<br/>

The benchmarks `Pacman-10`, `Pacman-20` and `Pacman-30` differ in the extension of the predicate distance, which is limited to a grid of respectively 10x10, 20x20 and 30x30 tiles. Results of the benchmark `Pacman-30` are those presented in our paper. 

<a name="benchmarks"></a>
# Benchmarks
<a name="mmedia"></a>
## Content Caching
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
## Pacman size 10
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
## Pacman size 20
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
## Pacman size 30
### Time performance
_I<sup>2</sup>DLV_ | _I<sup>2</sup>DLV_+SOLVER
:-------------------------:|:-------------------------:
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman30_ground.png" width="455"/>  |  <img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman30_times.png" width="455"/>

### Input program size
PROGRAM SIZE |
:-------------------------:|
<img src="https://www.mat.unical.it/pacenza/storage/incremental-idlv/images/pacman30_size.png" width="455"/>|

Detailed _pacman30.csv_ file can be downloaded [here](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman30.csv).

<a name="additionalmaterial"></a>

# Additional Material

<a name="encodings"></a>

## Encondings
The encodings used in the plots are available online - [Download encodings](https://www.mat.unical.it/pacenza/storage/incremental-idlv/encodings/encodings.zip)

<a name="csv"></a>

## CSV data
All the data used in the plots can be found at the following links.
* [mmedia.csv](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/mmedia.csv)
* [pacman10.csv](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman10.csv)
* [pacman20.csv](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman20.csv)
* [pacman30.csv](https://www.mat.unical.it/pacenza/storage/incremental-idlv/csv/pacman30.csv)

<a name="team"></a>

# Core Team [<img src="https://link.springer.com/springerlink-static/images/svg/email.svg" alt title="Send e-mail" width="20" height="20" />](mailto:ianni@mat.unical.it,pacenza@mat.unical.it,zangari@mat.unical.it)

* Giovambattista Ianni
* Francesco Pacenza
* Jessica Zangari