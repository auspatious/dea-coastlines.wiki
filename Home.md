Welcome to the dea-coastlines wiki!

Quick links:

* [Environment setup on EASI Asia](easi-environment-setup.md)
* [Running a tile on EASI Asia](easi-execution.md)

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




