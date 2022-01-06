# Getting started

## Prerequsites

* Python 3
* numpy 
* scipy 
* pandas 
* xlrd (for reading Excel format)
* tqdm 

## Installation

Instructions below are for UNIX-like system. A note on Windows usage is at the
end.

* Clone this repo:
```bash
git clone https://github.com/JBHilton/hh-npi-modelling
cd hh-npi-modelling
```
* Install requirements e.g. with `pip`:
```bash
pip install -r requirements.txt
```
* Run analysis in examples
```bash
export PYTHONPATH=$(pwd):$PYTHONPATH
python examples/uk/run.py
```

On Windows, the easiest way is to install Anaconda with a graphic installer
from [here](https://www.anaconda.com/products/individual).
```
cd <directory with the code>
set PYTHONPATH=%CD%
python examples/uk/run.py
```
