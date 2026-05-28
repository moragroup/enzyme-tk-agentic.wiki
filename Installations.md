All installations for conda or venv can be found either in the source code or in the `conda_env` folder. But I have added here for making life easier too. Tested on linux systems and where possible Colab as well. Please add edits for running in other envs!
## Work with the main installation

```
ChemBERTA
reaction_similarity
substrate_similarity

```
## Note on ESM2 and ESM3: 

They conflict with eachother so choose 1 and stick with it!
If you get this error: "ImportError: cannot import name 'Alphabet' from 'esm' (/mnt/nfs/vol8t/home/amora/.conda/envs/enzymetk/lib/python3.10/site-packages/esm/__init__.py)" basically means you are trying to run esm2 but esm3 is installed. 

You may also want to consider filtering out very long sequences: e.g. 
```
df = df[df[seq_col].str.len() < 2000] 
df = df[df[seq_col].str.len() > 100]  
```
## ESM2

```
pip install fair-esm
```

## ESM3
<img width="1086" height="198" alt="Screenshot 2026-05-06 at 17 32 45" src="https://github.com/user-attachments/assets/4da9e771-2cc6-4402-ad85-eaa3ceeb13db" />

Believe it or not they need different ones...

```
pip install esm
```
You'll also need to make an access token on huggingface: https://huggingface.co/EvolutionaryScale/esm3-sm-open-v1 to be able to access the model because it is not open source (for the one we used). You'll get a prompt like the above.

## Squidly

### Either venv or conda
```
pip install squidly
squidly install # Installs models
```
## Metagenomics pipeline

```
# Metagenomics
conda create -n metagenomics -c conda-forge python=3.10.14 pip -y
conda activate metagenomics
conda install -c conda-forge -c bioconda -c defaults prokka -y
conda install -c conda-forge -c bioconda mmseqs2 -y
git clone https://github.com/rrwick/Porechop.git
# Also install porechop
cd Porechop
make
./porechop-runner.py -h
# Add to path 
echo export PATH=$PATH:$PWD >> ~/.bashrc 
# Move back one before getting sratoolkit
cd ..
# Sratoolkit
wget https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/3.1.1/sratoolkit.3.1.1-ubuntu64.tar.gz
tar -vxzf sratoolkit.3.1.1-ubuntu64.tar.gz
echo export PATH=$PATH:$PWD/bin >> ~/.bashrc 
source ~/.bashrc

```
## Foldseek and mmseqs

### Conda
```
conda install -c conda-forge -c bioconda foldseek -y
conda install -c conda-forge -c bioconda mmseqs2 -y
```

## Diamond BLAST

### Conda
```
conda install -c bioconda -c conda-forge diamond -y
conda update diamond
```
### Direct
## Fasttree

### Direct

```
wget https://morgannprice.github.io/fasttree/FastTree -O FastTree
chmod +x FastTree
echo export PATH=$PATH:$PWD/bin >> ~/.bashrc 
source ~/.bashrc
```

## Custalomega

### Direct installation
```
wget http://www.clustal.org/omega/clustalo-1.2.4-Ubuntu-x86_64 -O clustalo
chmod +x clustalo
echo export PATH=$PATH:$PWD/bin >> ~/.bashrc 
source ~/.bashrc
```
or Conda 
##
```
conda install bioconda::clustalo
```

## unimol

### Venv
```
# Create virtual environment using uv
uv venv unimol --python 3.11

# Activate the virtual environment
source unimol/bin/activate

# Install packages using uv
uv pip install unimol_tools
uv pip install huggingface_hub
```

### Conda
```
conda create -n unimol --channel conda-forge python=3.11 pip -y
conda activate unimol
pip install unimol_tools
pip install huggingface_hub

```

## Boltz2 and Chai use the same docko env
```
conda  create --name docko python=3.10.14 pip -y
conda activate docko
conda install -c conda-forge pdbfixer -y
conda config --env --add channels conda-forge
pip install git+https://github.com/chaidiscovery/chai-lab.git
pip install docko
pip install cuequivariance
pip install cuequivariance-torch
pip install cuequivariance-ops-torch-cu13 # or whichever one you need for your cuda version
pip install --upgrade click
pip install enzymetk
pip install pdbfixer
pip install "click>=8.2.0"
pip install transformers
```

## RxnFP

### Conda
```
conda create -n rxnfp --channel conda-forge python=3.8 pip -y
conda activate rxnfp
conda install -c rdkit rdkit=2020.03.3 -y
conda install -c tmap tmap -y
pip install rxnfp
pip install numpy==1.23
pip install rdkit
pip install sciutil

```

### Note on "new" servers that cuda versions don't work with python3.8...
For you please use the dist I made in the "dists" folder. Download that then run 

```
conda create -n rxnfp --channel conda-forge python=3.10 pip -y
conda activate rxnfp
conda install -c rdkit rdkit=2020.03.3 -y
conda install -c tmap tmap -y
pip install setuptools==68.2.2 # for installing from git - doesn't install from pip as was never updated
conda install matplotlib freetype -c conda-forge -y # need this for 
pip install software_dists/rxnfp.tar.gz # Make sure you downloaded this from enzymetk
pip install transformers==4.30 
pip install rdkit
pip install sciutil
pip install torch --index-url https://download.pytorch.org/whl/cu130
pip install enzymetk
```

## If you still have problems with rxnfp try this 
```
# 1. Extract the tarball
tar -xzf software_dists/rxnfp-0.1.0.tar.gz
cd rxnfp-0.1.0

# 2. Strip out the pkg_resources and version check from setup.py
python -c "
with open('setup.py', 'r') as f:
    lines = f.readlines()
with open('setup.py', 'w') as f:
    for line in lines:
        if 'pkg_resources' in line or 'parse_version(setuptools' in line:
            continue
        f.write(line)
"

# 3. Unpin the old scipy, scikit-learn, and matplotlib requirements in settings.ini
python -c "
with open('settings.ini', 'r') as f:
    content = f.read()
content = content.replace('scipy==1.4.1', 'scipy')
content = content.replace('scikit-learn==0.23.1', 'scikit-learn')
content = content.replace('matplotlib==3.2.2', 'matplotlib')
with open('settings.ini', 'w') as f:
    f.write(content)
"

# 4. Install the package from the modified folder
pip install .
```
## ProteInfer
This one requires installing the whole folder:

### Conda
```
# Proteinfer
conda create --name proteinfer -c conda-forge python=3.7.12 -y
conda activate proteinfer
pip3 install -r proteinfer_requirements.txt

git clone https://github.com/google-research/proteinfer
cd proteinfer
python3 install_models.py

```

## CARE/CREEP

Again this requires the folder to be installed
### Conda
```
# CARE processing
conda create -n CARE_processing python=3.8 -y
conda activate CARE_processing
conda install -c mamba-forge -c bioconda mmseqs2 -y
conda install -c rdkit rdkit=2020.03.3 -y
pip install -r care_requirements.txt

# CREEP environment
git clone git@github.com:jsunn-y/CARE.git
cd CARE/CREEP
conda create -n CREEP python=3.8
# Doesn't like working with conda init
mamba_BASE=$(conda info --base)
source $mamba_BASE/etc/profile.d/conda.sh
conda activate CREEP
#we recommend installing this way so that torch is compatible with your GPU and your version of CUDA
pip install pandas torch==2.2.0 transformers==4.39.1 sentencepiece
pip install -e .
```

## CLEAN

### Conda
clean_requirements.txt is located in the `enzymetk/conda_envs` folder.
```
# Clean
git clone https://github.com/tttianhao/CLEAN.git
# Also install porechop
conda create -n clean python==3.10.4 -y
# Doesn't like working with conda init
CONDA_BASE=$(conda info --base)
source $CONDA_BASE/etc/profile.d/conda.sh
conda activate clean
pip install -r clean_requirements.txt
# If you have CPU you need to install the following:
# conda install pytorch==1.11.0 cpuonly -c pytorch
conda install pytorch==1.11.0 cudatoolkit=11.3 -c pytorch -y
pip install setuptools
# Finally move into the directory and install the dependencies
cd CLEAN/app/
python build.py install
git clone https://github.com/facebookresearch/esm.git
mkdir data/esm_data

```