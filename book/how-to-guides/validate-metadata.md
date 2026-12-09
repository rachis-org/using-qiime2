(metadata-validation)=
# How to validate metadata

[`rachis`](https://rachis.org) (and therefore the tools that build on it, like [QIIME 2](https://qiime2.org) and [MOSHPIT](https://moshpit.qiime2.org)) validates a [metadata](xref:rachis-news-target#term-metadata) file every time it loads one, for example when you pass it to an [action](xref:rachis-news-target#term-action).
If the file doesn't follow the [metadata file format](#metadata-formatting-reference), loading fails and an error that describes the problem is printed to the display.
An example, if you had a duplicated sample identifier, might be: `Metadata IDs must be unique. The following IDs are duplicated: '8092ad80'`.
The error reports the first problem found, so after fixing it, load the file again to check for others.

% CLAUDE: add our admonition about the rachis command to the margin here, since this is a page readers might frequently land on who are not familiar with rachis.

To explicitly check a file before you use it in an analysis, you can run `rachis tools inspect-metadata`.
As an example, download the [sample metadata](xref:rachis-news-target#term-sample-metadata) of the gut-to-soil study ([Meilander et al.](https://doi.org/10.1093/ismeco/ycaf089)) from its Zenodo record and inspect it:

```shell
wget -O sample-metadata.tsv 'https://zenodo.org/records/15390940/files/gut-to-soil-tutorial-sample-metadata.tsv?download=1'
rachis tools inspect-metadata sample-metadata.tsv
```

The output begins and ends as follows:

```
                 COLUMN NAME  TYPE
============================  ===========
                      Bucket  categorical
                SampleNumber  numeric
                  SampleType  categorical
                 FLWC Detail  categorical
             FLWC Age Months  categorical
...
============================  ===========
                        IDS:  1660
                    COLUMNS:  38
```

If the command prints this table, the file passed validation.
The table lists each column with its type, *categorical* or *numeric* (see "Column types" in the [metadata file format](#metadata-formatting-reference) reference), and ends with the number of IDs (here, samples) and columns.
Check the types against what you expect, because a valid file can still be read differently than you intended:

- `Bucket` holds bucket numbers, but is categorical because the file's `#q2:types` [comment directive](#comments-and-empty-rows) declares it so.
- `FLWC Age Months` is categorical because one of its values is a range, `1 - 24`, rather than a number.

To find values like that one, explore the file with `rachis metadata tabulate`, which makes a [visualization](xref:rachis-news-target#term-visualization) of it.

```{embed} #metadata-confidential-warning
```
