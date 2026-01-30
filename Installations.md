All installations for conda or venv can be found either in the source code or in the `conda_env` folder. But I have added here for making life easier too. Tested on linux systems and where possible Colab as well. Please add edits for running in other envs!

## Boltz2 and Chai use the same docko env
```
conda  create --name docko python=3.10.14 -y
conda activate docko
conda install -c conda-forge pdbfixer -y
conda config --env --add channels conda-forge
pip install git+https://github.com/chaidiscovery/chai-lab.git
pip install docko
pip install cuequivariance
pip install cuequivariance-torch
pip install cuequivariance-ops-torch-cu13 # or whichever one you need for your cuda version
```