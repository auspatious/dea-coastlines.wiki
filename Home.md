Welcome to the dea-coastlines wiki!

Quick links:

* [Environment setup on EASI Asia](easi-environment-setup.md)



Here's notes on how to get set up on EASI Asia for development.

1. Log in to the [EASI Asia Hub](https://hub.asia.easi-eo.solutions/)
2. Open a terminal, and create a SSH Key with `ssh-keygen`. Just press enter to accept the defaults.
3. Get the public key by running `cat ~/.ssh/id_rsa.pub` and copy this (from the `ssh-rsa through to `jupyter-user`)
4. Add this as a [Deploy Key](https://github.com/auspatious/dea-coastlines/settings/keys) (or ask Alex to). Make sure
  it has write permissions.
5. Back on the EASI Hub command line, clone the repo: `git clone git@github.com:auspatious/dea-coastlines.git`
6. Next we need to set up a custom Python environment
  (from [EASI docs](https://docs.csiro.easi-eo.solutions/user-guide/developers/jupyterlab/virtual-environment/)):

You can copy and paste this whole section

```bash
MYENV=coastlines 
python -m venv ~/venvs/$MYENV
realpath /env/lib/python3.10/site-packages > ~/venvs/$MYENV/lib/python3.10/site-packages/base_venv.pth
source ~/venvs/$MYENV/bin/activate
cd dea-coastlines
pip install --upgrade .
python -m ipykernel install --user --name=$MYENV --display-name "$MYENV Environment"
```

Later, if you want to install packages in the CLI, run this `source ~/venvs/coastlines/bin/activate` (there are other activations for other shells like Fish...)

In Jupyter, you need to choose the new kernel you created and all the packages will be present:

![image](https://github.com/auspatious/dea-coastlines/assets/3445853/06e43659-367e-44a2-b10b-1140d4bdf4fa)

## Running a tile in EASI Asia

First, download the tide model subset:

```bash
wget https://s3.ap-southeast-2.amazonaws.com/files.auspatious.com/coastlines/vietnam_tide_models.zip \
              -O /tmp/vietnam_tide_models.zip && \
            unzip /tmp/vietnam_tide_models.zip -d /tmp/tide_models_temp && \
            mv /tmp/tide_models_temp/tide_models_clipped /home/jovyan/tide_models
```

Set a flag so we don't get pygeos warnings `export USE_PYGEOS=0`

And run a tile:

```bash
coastlines-combined \
        --config-path=configs/vietnam_coastlines_config.yaml \
        --study-area="9,19" \
        --tide-data-location="/home/jovyan/tide_models" \
        --output-version="0.0.0" \
        --output-location="data" \
        --start-year="2020" \
        --end-year="2022" \
        --baseline-year="2021" \
        --aws-request-payer \
        --no-aws-unsigned \
        --overwrite \
        --load-early
```

Once it's running, you should be able to see the Dask process at `https://hub.asia.easi-eo.solutions/user/USERNAME/proxy/8787/status` change 
`USERNAME` to your username in the hub URL.




