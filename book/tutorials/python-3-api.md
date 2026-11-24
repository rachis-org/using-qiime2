(python-3-api-tutorial)=
# Using the Python 3 API

:::{note}
This tutorial uses plugins from the [QIIME 2](https://qiime2.org) distribution (`q2-feature-table` and `q2-diversity`), rather than the *Tiny Distribution* used in the other tutorials in *Using `rachis`*.
To follow along, install the most recent release of QIIME 2 using the [instructions on rachis-library](https://library.rachis.org/quickstart/qiime2).

The feature table and sample metadata of the gut-to-soil study ([Meilander et al.](https://doi.org/10.1093/ismeco/ycaf089)) are used here.
Download them from the study's Zenodo record as follows:

```shell
wget -O table.qza 'https://zenodo.org/records/15390940/files/asv-table.qza?download=1'
wget -O sample-metadata.tsv 'https://zenodo.org/records/15390940/files/gut-to-soil-tutorial-sample-metadata.tsv?download=1'
```
:::

The [Python 3 API](xref:rachis-news-target#term-python-3-api) (previously called the Artifact API) is a Python 3 application programming interface (API) for [`rachis`](xref:rachis-news-target#term-rachis).
The Python 3 API supports interactive computing with `rachis` using the Python 3 programming language.
This API is intended for advanced/technical users.
The API is automatically generated, and its availability depends on which [plugins](xref:rachis-news-target#term-plugin) are currently installed.
It has been optimized for use in the [Jupyter Notebook](https://jupyter.org/), which is currently our primary target for use of this API.
The Python 3 API is a part of `rachis`; no additional software needs to be installed to use it.

## Using Python to run `rachis`

We'll now explore some QIIME 2 [methods](xref:rachis-news-target#term-method) and [visualizers](xref:rachis-news-target#term-visualizer), this time in the Python interpreter instead of the command line interface.
First, we'll load an [`Artifact`](xref:rachis-news-target#term-artifact), in this case a feature table.
We'll then pass that to the `q2-feature-table` plugin's `rarefy` method, which will return a new Artifact.

```python
>>> from qiime2.plugins import feature_table
>>> from qiime2 import Artifact
>>> unrarefied_table = Artifact.load('table.qza')
>>> rarefy_result = feature_table.methods.rarefy(table=unrarefied_table, sampling_depth=9614)
>>> rarefied_table = rarefy_result.rarefied_table
```

## Interoperability with other Python libraries

While we recommend working with `Artifacts` directly, it is possible to access the underlying data in one or more compatible *views* (Python objects/data structures or file formats).
For example, you may want to process the rarefied feature table that was just created as a `pd.DataFrame` object.
You can do this as follows:

```python
>>> import pandas as pd
>>> df = rarefied_table.view(pd.DataFrame)
>>> df.head()
          dfe49b114b341451829a85ad3db7e48b  ...  1c3b5b0b6faba059c71e08b0563fb84c
00b62637                               0.0  ...                               0.0
00ce9aa6                               0.0  ...                               0.0
016287d9                               0.0  ...                               0.0
017d5b5e                               0.0  ...                               0.0
01a38419                               0.0  ...                               0.0

[5 rows x 38003 columns]
```

You can also view the artifact's data as a `biom.Table` object:

```python
>>> import biom
>>> biom_table = rarefied_table.view(biom.Table)
>>> print(biom_table.head())
# Constructed from biom file
#OTU ID	00b62637	00ce9aa6	016287d9	017d5b5e	01a38419
dfe49b114b341451829a85ad3db7e48b	0.0	0.0	0.0	0.0	0.0
98a192747a128cac1169b232e28b6264	0.0	0.0	0.0	0.0	0.0
7ad473837fc7452b3e031d737b8617d6	0.0	0.0	0.0	0.0	0.0
3f481b73a3e78f31a934114631eb2c60	0.0	0.0	0.0	0.0	0.0
7be8e9060944b7776dadd2d0a7445fec	0.0	0.0	0.0	0.0	0.0
```

A powerful feature of `rachis` is that you can export different types of views from artifacts as illustrated here, then operate on the resulting data types, and import those data back into `rachis`.
This is useful if there are some operations that are available on the view's data type (e.g., the `pandas.DataFrame`) that are not available through the Python 3 API.

:::{tip}
You will lose all artifact provenance in the process, because `rachis` can't track what happens to data outside of `rachis`.
:::

You can import the `pandas.DataFrame` back into a new artifact as follows:

```python
imported_artifact = Artifact.import_data("FeatureTable[Frequency]", df)
```

The `rarefied_table` artifact can be passed to methods of other QIIME 2 plugins.
Here we'll compute the *Observed Features* alpha diversity metric using the `q2-diversity` plugin.
The resulting `Artifact` will be of type `SampleData[AlphaDiversity]`, and we can access a `pd.Series` as a view of this `Artifact`.

```python
>>> from qiime2.plugins import diversity
>>> alpha_result = diversity.pipelines.alpha(table=rarefied_table, metric='observed_features')
>>> alpha_diversity = alpha_result.alpha_diversity
>>> alpha_diversity.view(pd.Series)
00b62637    424
00ce9aa6    304
016287d9    194
017d5b5e    304
01a38419    266
           ... 
ff07e892    242
ff30e8b0    350
ff83cb9b    283
ff8ac918    163
ocaba       129
Name: observed_features, Length: 1018, dtype: int64
```

Finally, we can save our `Artifacts` as `.qza` files and exit the interpreter as follows:

```python
>>> rarefied_table.save('rare.qza')
'rare.qza'
>>> alpha_diversity.save('obs_features.qza')
'obs_features.qza'
>>> exit
```

## Combining interfaces

Another powerful feature of `rachis` is that you can combine interfaces.
For example, you could develop a Python script that automatically processes files for you to generate results as we just did, and then perform analysis of those files using the command line interface, [rachis-cli](xref:rachis-news-target#term-rachis-cli).
For instance, you could now continue your analysis and view some results on the command line as follows:

```shell
rachis diversity alpha-group-significance \
  --i-alpha-diversity obs_features.qza \
  --m-metadata-file sample-metadata.tsv \
  --o-visualization obs-f-group-significance.qzv
```

The above command as an API call is:

```python
>>> from qiime2 import Metadata
>>> metadata = Metadata.load('sample-metadata.tsv')
>>> group_significance = diversity.actions.alpha_group_significance(alpha_diversity=alpha_diversity, metadata=metadata)
```
