# Using `rachis` source 📖

This repository contains the source for *Using `rachis`*.
If you want to read *Using `rachis`*, you can find it at https://use.rachis.org.

## Development instructions

The following sub-sections illustrate how to develop this documentation.

### Create the development environment

To build this documentation locally for development purposes, first create your development environment.

```
cd using-qiime2
__Q2DEV_ENV_NAME=uq2-$(date "+%Y-%m-%d")
conda env create -n $__Q2DEV_ENV_NAME --file environment-files/readthedocs.yml
conda activate $__Q2DEV_ENV_NAME
```

### Build the book

Next, build the book:

```
make html
```

`make html` ends by running `add_plausible.py` on the build output: it adds the snippet for the Plausible site `use.qiime2.org` at https://stats.rachis.org to every page, because the book theme's `analytics_plausible` option can't add the inline `plausible.init()` call that the tracker needs.
The tracker ignores visits from `localhost`, so local builds record nothing; remove the script and its line in the `Makefile` once the theme can add the snippet itself.

### Serve the book locally

Finally, run the following to serve the built documentation locally:

```
make serve
```

Have fun!
