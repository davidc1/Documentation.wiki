Server: neutrino.physics.ucsb.edu

To setup ROOT [v6.12/06]:

`source /homes/dcaratelli/ROOT/root/bin/thisroot.sh`

To setup python tools:

`conda activate analysis`

This allows you to use `numpy`, `pandas`, `matplotlib`, `uproot`, `scipy`, `xgboost`. See details [here](https://github.com/davidc1/Documentation/wiki/CONDA). 

To use a Jupyter nobteook interactively you need to SSH in a special way. See below:

```
ssh -L 8000:localhost:8000 dcaratelli@neutrino.physics.ucsb.edu
conda activate analysis
```

Then navigate to where your Jupyter notebook lives on the server, start jupyter with `jupyter notebook --no-browser --port=8000 --ip=0.0.0.0` and on your web browser load the webpage that you see on the screen in the terminal. e.g. `http://neutrino.physics.ucsb.edu:8000/?token=.....`

Data should be stored at `/net/cms24/cms24r0/neutrino/` under your respective area.