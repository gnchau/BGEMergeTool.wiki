# Using the JointCalledSet Class

The `JointCalledSet` class is designed to represent and analyze a joint set of genetic variant calls obtained from exome sequencing (exo) and imputation (imp) datasets. It provides methods for loading, merging, and analyzing these datasets. This article will guide you through the basic usage of the class and its various methods.

## Initialization

To create an instance of the `JointCalledSet` class, you need to provide the following arguments:

- `exo_path` (str): Path to the exome variant call file in VCF format.
- `imp_path` (str): Path to the imputation variant call file in VCF format.
- `output_directory` (str): Directory where the output files will be saved.
- `priority` (str, optional): The priority dataset ('exome' or 'imputation'). Defaults to 'exome'.

Example:

```python
from joint_called_set import JointCalledSet

exo_path = "/path/to/exome.vcf.gz"
imp_path = "/path/to/imputation.vcf.gz"
output_directory = "/path/to/output/"

jc = JointCalledSet(exo_path, imp_path, output_directory)
```

During initialization, the class loads the exome and imputation datasets, performs sample matching, and merges the datasets while giving priority to the specified dataset (`exome` by default). It also calculates the overlap between the datasets.

## Methods

### Merging and Exporting

- `load_sets(self, exo_path, imp_path)`: Loads exome and imputation datasets into Hail tables.
  - This method is called during initialization and is not typically used directly.

- `set_priority(self, new)`: Sets a new priority for the dataset ('exome' or 'imputation').
  - This method allows you to change the priority dataset, which determines which dataset's variant calls will be preserved when merging.

- `describe(self)`: Describes the merged dataset.
  - This method calls the `describe` method on the merged Hail dataset, providing a summary of the data.

- `export_table(self, out_type, file_name_prefix='merged', overwrite=False)`: Exports the merged dataset in the specified format.
  - `out_type` (str): Output format ('vcf', 'PLINK', 'plink', 'hail').
  - `file_name_prefix` (str, optional): Prefix for the output file name. Defaults to 'merged'.
  - `overwrite` (bool, optional): If True, overwrite existing output files.
  - This method allows you to export the merged dataset in various formats, such as VCF, PLINK, or Hail's native format.

- `export_flat(self, lst, fname)`: Exports a list to a flat file.
  - `lst` (obj): The list or string to be exported.
  - `fname` (str): The file name for the exported list.
  - This method is used internally to export lists or strings to flat files.

- `export_samples(self, sample_file_prefix='jc_samples')`: Exports the list of matching samples to a file.
  - `sample_file_prefix` (str, optional): Prefix for the sample file name. Defaults to 'jc_samples'.
  - This method exports the list of samples that match between the exome and imputation datasets to a file.

### Multi-allelic Splitting

- `split_multi(self)`: Splits multi-allelic variants and updates the internal dataset.
  - This method splits multi-allelic variants into individual bi-allelic variants and updates the internal dataset (`self.exome_split`).

- `count_multi_split(self)`: Counts the number of variants and samples after multi-allelic splitting.
  - This method is used internally to update the count of variants and samples after splitting multi-allelic variants.

### Concordance and Overlap

- `concordance(self, output_name=None, graph_out=True)`: Calculates concordance between exome and imputation datasets.
  - `output_name` (str or list, optional): Output file name or list of output file names, ordered by [col, row].
  - `graph_out` (bool, optional): If True, generates histograms for sample and variant discordance distributions.
  - This method calculates the concordance between the exome and imputation datasets, filtering to bi-allelic sites. It saves the concordance tables and generates histograms for sample and variant discordance distributions.

- `calc_overlap(self, output_name=None)`: Calculates the overlap matrix of variants and samples between datasets.
  - `output_name` (str, optional): Output file name for the list of overlapping variants.
  - This method calculates the overlap of variants and samples between the exome and imputation datasets. It can optionally export the list of overlapping variants to a file.

### Utilities

- `save_log(self)`: Saves the log string to the logging file.
  - This method exports the log string, which contains information about the various operations performed during the analysis, to a log file.

- `shape` (property): Lazily evaluated property returning the shape (variants, samples) of the merged dataset.
  - This property returns the shape (number of variants and samples) of the merged dataset as a tuple.

## Example Usage

```python
jc = JointCalledSet(exo_path, imp_path, output_directory)

# Split multi-allelic variants
jc.split_multi()

# Calculate concordance and export results
jc.concordance(output_name=['sample_conc', 'site_conc'])

# Calculate overlap and export list of overlapping variants
jc.calc_overlap(output_name='overlapping_variants')

# Save log
jc.save_log()

# Export merged dataset as VCF
jc.export_table('vcf', file_name_prefix='merged_dataset')
```

This example demonstrates how to create a `JointCalledSet` instance, export the merged dataset as a VCF file, split multi-allelic variants, calculate concordance and export the results, calculate the overlap between datasets and export the list of overlapping variants, and save the log file.

For more detailed information on each method and its arguments, please refer to the docstrings in the source code. This script is very much a work in progress, and any feedback would be greatly appreciated!