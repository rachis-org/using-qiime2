(tutorial-setup)=
# Getting started

The tutorials in *Using `rachis`* provide basic information on how to use [`rachis`](https://rachis.org) ([formerly known as the QIIME 2 Framework](xref:rachis-news-target#q2f-transition)), [rachis-cli](xref:rachis-news-target#term-rachis-cli) (i.e., the official [`rachis`](xref:rachis-news-target#term-rachis) command line [interface](xref:rachis-news-target#term-interface)), and the [Python 3 API](xref:rachis-news-target#term-python-3-api).
The tutorials make use of the *Tiny Distribution*, and the example plugin `q2-dwq2`.
This [deployment](xref:rachis-news-target#term-deployment) allows for in-depth learning of how `rachis` itself works, and the information you learn here will be relevant across all distributions, including [QIIME 2](https://docs.qiime2.org), [MOSHPIT](https://moshpit.qiime2.org), and [stand-alone plugins](xref:rachis-news-target#term-stand-alone-plugin) such as [`genome-sampler`](https://genome-sampler.readthedocs.io/en/stable/).
When you're ready to perform your own data analysis you'll transition to domain-specific plugins or distributions and their documentation.

Before attempting to run the *Using `rachis`* tutorials, configure your learning environment following the steps here.

## Install the "Tiny Distribution"

The "Tiny Distribution" is a minimal set of functionality for building and using plugins through the command line or Python 3 API.
Install the most recent release version of the *Tiny Distribution* using the [instructions on rachis-library](https://library.rachis.org/quickstart/tiny).

## Activate the ``conda`` environment and test your installation

You can now activate the environment you just created using `conda activate`, as described in the installation instructions.

````{margin}
```{include} ../_snippets/rachis-command-tip.md
```
````

To test your environment, run:

```bash
rachis info
```

You should see something like the following, though the version numbers you'll see may be different:

```
System versions
Python version: 3.12.15
Parsl version: 2026.2.23
rachis release: 2026.10
rachis version: 2026.10.0
rachis-cli version: 2026.10.0

Installed plugins
metadata: 2026.10.0
types: 2026.10.0

...
```

At this stage you have a working environment, but it doesn't do a whole lot.
To add some bioinformatics functionality, we'll next add the example plugin [`q2-dwq2`](https://github.com/caporaso-lab/q2-dwq2).

## Install q2-dwq2

All domain-specific functionality comes in the form of plugins.
Sometimes you'll install these directly, and sometimes you'll install distributions like [QIIME 2](xref:rachis-news-target#term-qiime-2) or [MOSHPIT](xref:rachis-news-target#term-moshpit) which are bundles of plugins intended to be used together.
In this case, we're going to install one specific plugin.
Run the following command from your `using-qiime2` conda environment (i.e., after having run `conda activate using-qiime2`).

```shell
pip install https://github.com/caporaso-lab/q2-dwq2/archive/refs/heads/main.zip
```

If you run `rachis info` again, you should now see a new plugin, `dwq2`, in the list of *Installed Plugins*.

```
System versions
Python version: 3.12.15
Parsl version: 2026.2.23
rachis release: 2026.10
rachis version: 2026.10.0
rachis-cli version: 2026.10.0

Installed plugins
dwq2: 0+unknown
metadata: 2026.10.0
types: 2026.10.0

...
```

## Exploring the available functionality

To see the list of available plugins, along with some additional information, run:

```shell
rachis --help
```

To see what functionality, or [Actions](xref:rachis-news-target#term-action) a plugin defines, call help on that plugin:

```shell
rachis dwq2 --help
```

To learn how to use a specific action, call help on it:

```shell
rachis dwq2 nw-align --help
```

Take a few minutes now to explore `q2-dwq2`.
What is this plugin intended to do?
What is some of the functionality that it provides?
