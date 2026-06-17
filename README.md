# Hit Finder tuner :notes:

This is a second version set of tools to allow a search for _optimal_[^1] parameters for the hit finder algorithm [`sbncode/HitFinder/GaussHitFinderSBN`](https://github.com/SBNSoftware/sbncode/blob/develop/sbncode/HitFinder/GaussHitFinderSBN_module.cc). 

The inner logic is still the same as the original work done by Michael

## Content of the repository



# Installation and setup

The optimal way of setting up this repository is, after the setup of the icaruscode local content, using a virtual environment (see [⮺ here for more info](https://docs.python.org/3/library/venv.html)).

Once set up the needed packages are installed through the command 

```bash
pip install click pandas scipy tqdm
```

## Setup for local usage

## Setup for running on the grid

The script `Tuner.py` is itself runing most of what is needed to do the grid search. 

```bash
tar -czf tarballs/python.tar.gz .env/
```

```bash
tar -czf TunerInstallBnb.tar.gz icarusalg/  icaruscode/  larpandoracontent/  larreco/ sbnalg/  sbncode/ .mrbversion .upsfiles/ setup pmt_speareas_data.db Responses/ gridSkimFiles.list gridFcl/ hitScorer.C 
```

Once the setup is complete, the _running_ part is documented [later on in this document](#grid-search-on-the-grid)

# Grid search (on the grid)



[^1]: What is optimal, really? 