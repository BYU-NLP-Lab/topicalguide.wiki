This document covers how to create code that interfaces with a custom formatted dataset or creating an analysis tool for creating topic distributions for a dataset.
For importing a dataset using a standard document format see [[Importing a Dataset|Documentation: Importing a Dataset]].

### Datasets

To implement your own dataset interface create your own python script in the `import_tool/dataset/interfaces` directory. Then create a python class that inherits from the `AbstractDataset` class found in `import_tool/dataset/interfaces/abstract_dataset.py` (also, there is a AbstractDocument class that must be implemented). From there follow the comments found in the previously named file. To make the dataset class work with the command-line utility add your class in the `import_tool/dataset/interfaces/__init__.py` file. Note that there is a `--dry-run` flag when using the command-line utility to aid with debugging.

### Analyses

Documentation coming soon.