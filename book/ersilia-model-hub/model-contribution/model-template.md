# Model template

Every model in the Ersilia Model Hub lives in its own GitHub repository, created from the [Ersilia model template](https://github.com/ersilia-os/eos-template). This page describes what each part of that repository does. Use it as a reference whether you incorporate a model manually or with the skills: either way, the result must follow these rules.

## Repository structure

```
eosXXXX/
├── metadata.yml          # all information about the model
├── install.yml           # dependencies
├── README.md             # generated automatically, don't edit
├── LICENSE
├── access.json           # folders stored with eosvc: always fit
└── model/
    ├── checkpoints/      # model weights and other model data
    └── framework/
        ├── run.sh        # entry point Ersilia calls
        ├── code/
        │   └── main.py
        ├── columns/
        │   └── run_columns.csv
        ├── examples/
        │   ├── run_input.csv
        │   └── run_output.csv
        └── fit/          # stored with eosvc
            └── training_data/  # training_data.json, README.md and data/
```

## How a model repository is created

When an Ersilia maintainer approves a model request, the model's repository is automatically created from the template. Fork it, make your changes in your fork, and open a pull request when the model is ready.

{% hint style="warning" %}
After your pull request is merged, delete your fork, so outdated copies of the model don't stay around.
{% endhint %}

## The `eos` identifier

Each model has an Ersilia Open Source (EOS) identifier, which is also the name of its repository: `https://github.com/ersilia-os/[EOS_IDENTIFIER]`.

The identifier matches the regular expression `eos[1-9][a-z0-9]{3}`: the prefix `eos`, one digit from 1 to 9 (0 is reserved for test models), and three lowercase letters or digits. Identifiers are assigned automatically when the repository is created. Don't change them.

## The `metadata.yml` file

`metadata.yml` holds all the information about the model, and it's the only place to edit it. When a pull request is merged, the Ersilia catalog, the Airtable backend, and the repository's `README.md` are updated from this file.

The file is filled in over time: some fields come from the model request, some are completed by the contributor, and some are added by Ersilia's workflows. Fields with predefined values are checked by automated tests, so spelling and capitalization must match exactly. The accepted values for each field are listed in the [metadata files](https://github.com/ersilia-os/ersilia/tree/master/ersilia/hub/content/metadata) of the Ersilia repository.

{% hint style="info" %}
If the accepted values don't cover your model, for example a disease that isn't listed as a tag, open a pull request to add it to the [metadata files](https://github.com/ersilia-os/ersilia/tree/master/ersilia/hub/content/metadata). Ersilia maintainers review these additions.
{% endhint %}

### Metadata at model request

These fields are filled in from the model request issue.

<table data-search="false"><thead><tr><th>Field</th><th>Description</th></tr></thead><tbody><tr><td>Identifier</td><td>The <code>eos</code> identifier. Filled in automatically. Don't edit.</td></tr><tr><td>Slug</td><td>A human-readable alternative to the identifier, one to four lowercase words joined by hyphens, up to 60 characters.</td></tr><tr><td>Title</td><td>A self-descriptive title, 10 to 300 characters.</td></tr><tr><td>Description</td><td>The model type, its results, and the training data, in 200 to 600 characters.</td></tr><tr><td>Tag</td><td>One to five labels that help people find the model, such as <code>Malaria</code> or <code>P.falciparum</code>. Use only the values in <a href="https://github.com/ersilia-os/ersilia/blob/master/ersilia/hub/content/metadata/tag.txt">tag.txt</a>.</td></tr><tr><td>Publication</td><td>A link to the original publication. For a peer-reviewed paper it must be a DOI link (<code>https://doi.org/...</code>), which the model test checks. Preprints should use their DOI too; check whether the preprint has since been published and, if so, cite the published version. If the model isn't published in a journal or as a preprint, contact Ersilia maintainers.</td></tr><tr><td>Source Code</td><td>A link to the original code. For models trained by Ersilia without other source code, link the ML package used for training.</td></tr><tr><td>License</td><td>The license of the original code, as an SPDX identifier, or <code>None</code> if the code has no license. Respect the original license's requirements, for example by keeping its license file with the code.</td></tr></tbody></table>

### Metadata at model contribution time

Complete these fields before you open your pull request.

<table data-search="false"><thead><tr><th>Field</th><th>Description</th></tr></thead><tbody><tr><td>Status</td><td><code>In Progress</code> during incorporation. It changes to <code>Ready</code> automatically. Don't edit.</td></tr><tr><td>Deployment</td><td>Where the model can run: <code>Local</code>, <code>Online</code>, or both.</td></tr><tr><td>Source</td><td><code>Local</code> if the model runs on Ersilia's infrastructure or the user's machine, or <code>Online</code> if it sends inputs to a server outside Ersilia. Ersilia can't guarantee the privacy of inputs sent to <code>Online</code> models.</td></tr><tr><td>Source Type</td><td><code>External</code> for third-party models, <code>Internal</code> for models developed by Ersilia, or <code>Replicated</code> for models retrained following the original authors' instructions.</td></tr><tr><td>Task</td><td><code>Annotation</code>, <code>Representation</code>, or <code>Sampling</code>.</td></tr><tr><td>Subtask</td><td>For Annotation: <code>Property calculation or prediction</code> or <code>Activity prediction</code>. For Representation: <code>Featurization</code> or <code>Projection</code>. For Sampling: <code>Similarity search</code> or <code>Generation</code>.</td></tr><tr><td>Input</td><td>The input type. Currently always <code>Compound</code>.</td></tr><tr><td>Input Dimension</td><td>The number of inputs per prediction. Currently always <code>1</code>. You can still pass a list of molecules: each prediction uses one.</td></tr><tr><td>Output</td><td><code>Score</code> (for example, a probability), <code>Value</code> (a measured or calculated property), <code>Compound</code> (a new molecule), or <code>Text</code>.</td></tr><tr><td>Output Dimension</td><td>The number of output values per input.</td></tr><tr><td>Output Consistency</td><td><code>Fixed</code> if the model always gives the same prediction for the same molecule, or <code>Variable</code> if not, as with most generative models.</td></tr><tr><td>Interpretation</td><td>How to read the results. For a classifier, include the experimental settings and the cutoff used, for example the IC50 threshold and the parasite strain.</td></tr><tr><td>Biomedical Area</td><td>One or more research areas, such as <code>ADMET</code> and <code>Malaria</code>. Use <code>Any</code> for models that apply to all areas, such as featurizers.</td></tr><tr><td>Target Organism</td><td>The pathogen or organism the model relates to, such as <code>Plasmodium falciparum</code> or <code>Homo sapiens</code>, or <code>Any</code>.</td></tr><tr><td>Publication Type</td><td><code>Peer reviewed</code>, <code>Preprint</code>, or, only in exceptional cases, <code>Other</code>.</td></tr><tr><td>Publication Year</td><td>The year the original model was published.</td></tr></tbody></table>

### Metadata updated by Ersilia

Ersilia's workflows add these fields after the pull request passes its tests. Don't edit or remove them. To learn how they're filled in, see [CI/CD workflows and testing](../developer-docs/testing-and-quality/ci-cd-workflows.md).

<table data-search="false"><thead><tr><th>Field</th><th>Description</th></tr></thead><tbody><tr><td>Contributor</td><td>The contributor's GitHub username.</td></tr><tr><td>Incorporation Date</td><td>When the model was first added to the Hub, as <code>YYYY-MM-DD</code>.</td></tr><tr><td>S3</td><td>The URL of the zipped model in Ersilia's AWS storage.</td></tr><tr><td>DockerHub</td><td>The URL of the model's Docker image.</td></tr><tr><td>Docker Architecture</td><td>The architectures the image is available for, usually <code>AMD64</code> and <code>ARM64</code>.</td></tr><tr><td>Apptainer</td><td>The URL of the model's SIF image</td></tr><tr><td>Model Size, Environment Size, Image Size</td><td>The size of the repository, the conda environment, and the Docker image, in MB.</td></tr><tr><td>Computational Performance 1 to 5</td><td>The time to run 1, 10, 100, 1,000, and 10,000 inputs, in seconds.</td></tr><tr><td>Last Packaging Date</td><td>When the model was last packaged and uploaded to Docker Hub, as <code>YYYY-MM-DD</code>.</td></tr><tr><td>Release</td><td>The model's version, following semantic versioning. The first release is <code>v1.0.0</code>.</td></tr></tbody></table>

## The `README.md` file

The `README.md` file is generated from `metadata.yml` when a pull request is merged. Don't edit it by hand.

## The `LICENSE` file

Code written for Ersilia is licensed under [GPLv3](https://www.gnu.org/licenses/gpl-3.0.en.html), so the repository's main `LICENSE` file is GPLv3. Code from third parties keeps its own license notice, in the folder where that code lives.

## The `install.yml` file

`install.yml` lists everything the model needs to run. Ersilia uses it to build the model's conda environment or Docker image. It has two required keys:

* `python`: the Python version, as a string. Python 3.8 or later.
* `commands`: a list of installation commands.

{% code title="install.yml" %}
```yaml
python: "3.10"
commands:
  - ["pip", "rdkit-pypi", "2022.3.1b1"]
  - ["conda", "pandas", "1.3.5", "default"]
```
{% endcode %}

Each entry in `commands` takes one of these forms:

* **A shell command, as a string**, passed as is: `"apt-get update"`.
* **A pip package**, as `["pip", "package", "version"]`, optionally followed by pip flags: `["pip", "mypkg", "0.1.2", "--no-deps"]`. For packages installed from Git, use a two-item list: `["pip", "git+https://github.com/user/repo.git"]`.
* **A conda package**, either in full form, `["conda", "install", "-y", "-c", "channel", "package=version"]` (recommended), or in short form, `["conda", "package", "version", "channel"]`. Ersilia adds `-y` if it's missing, and uses the default channel if none is given.

When the model runs from source, Ersilia always creates a conda environment for it. When the model is packaged in Docker, conda is used only if `install.yml` includes conda packages.

Keep the dependencies to the minimum the model needs to run, and always pin their versions, so the model keeps working over time.

## The `model` folder

The `model` folder contains exactly two subfolders:

* `framework`: the code that runs the model, with the example and columns files.
* `checkpoints`: the model's weights and other model data.

{% hint style="danger" %}
Don't put anything else directly in `model`. When Ersilia fetches a model, it keeps only these two subfolders and ignores everything else.
{% endhint %}

### The `run.sh` file

`run.sh`, in `framework`, is the entry point Ersilia calls to run the model. It takes three arguments, and only three unless strictly necessary:

```bash
bash run.sh [FRAMEWORK_DIR] [DATA_FILE] [OUTPUT_FILE]
```

In the template, it runs `main.py`:

{% code title="run.sh" %}
```bash
python $1/code/main.py $2 $3
```
{% endcode %}

### The `main.py` file

`main.py` is where most of the incorporation work happens. It's organized in two functions:

* `load_tool()` does the slow, one-time setup, such as imports, reading the checkpoints, and building the model, and returns the model.
* `run_tool(model, input_file, output_file)` runs the model on one batch: it reads the input file, makes the predictions, and writes the output file.

When a model is served, Ersilia calls `load_tool()` once and keeps the model in memory between batches, which is often several times faster than loading it for every batch. See [Warm serving](../developer-docs/running-models/warm-serving.md). Don't keep anything between batches in `run_tool()`: each batch must give the same result, whatever ran before it.

In the template, the model is a placeholder that calculates molecular weight:

{% code title="code/main.py" %}
```python
import os
import sys
import numpy as np
from rdkit import Chem
from rdkit.Chem.Descriptors import MolWt
from ersilia_pack_utils.core import read_smiles, write_out

root = os.path.dirname(os.path.abspath(__file__))
checkpoints = os.path.join(root, "..", "..", "checkpoints")


# Load the model once. When served, Ersilia keeps the result in memory between batches.
def load_tool():
    return MolWt


# Run the model on one batch.
def run_tool(model, input_file, output_file):
    _, smiles_list = read_smiles(input_file)
    outputs = np.array([[model(Chem.MolFromSmiles(smi))] for smi in smiles_list])
    assert len(smiles_list) == len(outputs)
    header = [f"feat_{str(i).zfill(3)}" for i in range(outputs.shape[1])]
    write_out(outputs, header, output_file, np.float32)


if __name__ == "__main__":
    run_tool(load_tool(), sys.argv[1], sys.argv[2])
```
{% endcode %}

`read_smiles` and `write_out`, from `ersilia_pack_utils`, read a CSV file of SMILES with a header and write the output with one column per value. In a real model, `load_tool()` usually loads the model from a third-party library or from other scripts in `code`. Many third-party models already have a command-line interface. In that case, you can write scripts that adapt the input and output, and run the model as is.

### Example files

The `framework/examples` folder holds an example input and its expected output, which Ersilia's tests use to check the model:

* `run_input.csv`: a single `smiles` column with three molecules.
* `run_output.csv`: the model's output for those three molecules, with only the output columns, not `key` or `input`.

Ersilia routinely checks the model's output against `run_output.csv`, except for models with `Variable` output consistency, so make sure it's correct.

### Columns file

The `framework/columns/run_columns.csv` file describes every output column. It has four columns:

* `name`: the column name, exactly as the model outputs it. Use lowercase letters, digits, and underscores only. For models that generate molecules, use `smi_00`, `smi_01`, and so on. For featurizers without specific names, use `feat_00`, `feat_01`, and so on, padded with zeros to the same length.
* `type`: `string`, `float`, or `integer`. A model can mix `float` and `integer` columns, but not text and numbers.
* `direction`: `high` or `low`, depending on which values mean more of what the column measures. For example, a probability of activity has direction `high`. Leave it empty if direction doesn't apply, such as for generated molecules.
* `description`: a one-line description of the column, without commas.

## Checkpoints and storage

These rules apply to every model repository:

1. Weights that the model loads at inference go in `model/checkpoints/`, not in `model/framework/code/`. Update the paths in the code to match.
2. If every file in `model/checkpoints/` is smaller than 100 MiB (104,857,600 bytes, GitHub's file size limit), commit the folder to Git. If any file is 100 MiB or larger, store the whole folder in S3 with [eosvc](../developer-docs/data-storage/ersilia-version-control.md) instead.
3. Store `model/framework/fit/` with eosvc, whatever its size. Every model has at least its [training data record](#training-data) there, and any training code goes there too.
4. Don't use Git LFS, and don't add a `.gitattributes` file with LFS rules.
5. The model must not download weights at run time, for example from Hugging Face, Google Drive, or Zenodo. Download them once, put them in `model/checkpoints/`, and load them from there.

{% hint style="info" %}
Uploading to eosvc requires AWS credentials. If you're an external contributor, an Ersilia maintainer will help you with this step.
{% endhint %}

To store a folder with eosvc, list it in an `access.json` file at the root of the repository, add it to `.gitignore`, and upload it. This example is for a model with both folders on eosvc. `fit` is always listed; list `checkpoints` only if you store it with eosvc:

{% code title="access.json" %}
```json
{
    "checkpoints": "public",
    "fit": "public"
}
```
{% endcode %}

{% code title=".gitignore" %}
```
# eosvc local bookkeeping (access policy lock)
.eosvc/

#eosvc managed
model/checkpoints/*
model/framework/fit/*
```
{% endcode %}

```bash
eosvc upload --path checkpoints
eosvc upload --path fit/training_data
```

Upload `fit/src` and `fit/data` the same way if the model includes training code.

{% hint style="danger" %}
Upload only the folders that go to eosvc, one at a time. Never run `eosvc upload --path .`. Leaving a folder out of `access.json` doesn't stop eosvc: it treats the folder as public, and the CI's `eosvc download --path .` replaces the Git copy with any copy in S3. Never keep the same files in both Git and S3. If you committed a folder before moving it to eosvc, untrack it with `git rm -r --cached model/checkpoints` (or `model/framework/fit`).
{% endhint %}

If `model/checkpoints/` stays in Git, `access.json` lists only `fit`, and `.gitignore` leaves out the `model/checkpoints/*` line.

## Training data

Every model keeps a record of the data it was trained on in `model/framework/fit/training_data/`, stored with eosvc. The record says what the data is and under which licence, or why there is none. A model with no training step, such as a descriptor calculator, also has a record, which says so.

{% hint style="warning" %}
This layout is being tested on a few models before it applies to all of them. Records made before it keep `manifest.csv`, `coverage.csv` and `provenance.csv`; a record without `manifest.csv` follows this layout.
{% endhint %}

```
training_data/
├── training_data.json   # the record: every fact, in one file
├── README.md            # generated from training_data.json; don't edit it
└── data/                # only when data is stored
    └── <file>.csv
```

`training_data.json` holds the facts about the whole record and two lists:

* `endpoints`, for an Annotation model: exactly one entry per output column of `run_columns.csv`, in the same order. An output with no data still has an entry, which says why.
* `libraries`: one entry per dataset the model depends on, such as a pretraining corpus, a fine-tuning set, a reference set, or a library it searches or draws fragments from. Representation and Sampling models list their data here; a model with no data dependency, such as a fingerprint calculator, has one entry with the status `none` that says what it computes. An Annotation model lists here any table that trained several outputs at once and belongs to none of them.

A key that doesn't apply to an entry is left out, not written as `null`. A count that applies but is zero is written as `0`.

### Data files

`data/` holds one file per endpoint, with two columns, `smiles` and `value`. The values are the labels the model was trained on, in their final format: `0`/`1` for a binary or binarised output, a number for a regression output. Several endpoints can share one file when an output has no labels of its own, for example an uncertainty or applicability-domain column that comes from the same fit as a trained output. A library that is stored has its own file, which keeps the columns of its source with `smiles` first.

Keep the data as published: don't re-standardize the molecules, change the split or choose a new threshold. For an Annotation model, store the training split when it can be rebuilt exactly, and name any test set in the entry's `note`, so nobody takes it for training data. For a Representation or Sampling model, store the data specific to the model, and record a public dataset, such as ChEMBL or GuacaMol, as a pointer with its version, size and address.

The record always describes the current weights of the model. A pull request that retrains the model on other data also updates the record and replaces the data files; no old versions are kept. When the stored data belongs to an earlier version of the model, `caveat` says so.

### The record

| Key | Content |
|---|---|
| `eos_id`, `slug`, `task`, `subtask` | as in `metadata.yml` |
| `status` | the status of the record (table below) |
| `caveat` | the one warning a user should read first, in 300 characters or fewer; details go in the entry keys |
| `licence_note` | free text on the licence, such as the origins of the structures; the licence values are in each entry |
| `label_origin` | where the labels come from: `measured`, `predicted`, `computed`, `vote`, `membership`, `proxy`, or `none` for data without labels |
| `negatives` | where the negatives come from: `measured` (obtained in the same way as the positives and found negative, for example tested and found inactive), `borrowed` (real molecules from another collection, assumed inactive but never tested), `unlabelled` (from the same collection, but not listed for that label), `synthetic` (generated by a computer), or `none` (regression data, or data without labels) |
| `training_subset` | which rows trained the weights: `full`, `train_split`, `public_only`, or `superset` (the stored file has more rows than the model was trained on), with `n_trained` when it isn't `full`; `none` when no data is stored. An output carries its own `n_trained` only when the outputs were trained on different numbers of rows |
| `data_match` | whether the stored data is the data the model saw: `exact`, `close` (same source, another version or cleaning), `stand_in` (a substitute), `not_reproduced` (it doesn't reproduce the paper); `none` when no data is stored |
| `approvals` | one item per decision confirmed when the record was made: `gate` (data, mapping, licence, bucket, upload), `decision`, `by`, `date`, `note` |

`label_origin`, `negatives`, `training_subset` and `data_match` are written in every record, also when they hold the usual value. They describe the final training step; a library whose data differs, such as a pretraining set with predicted labels, carries its own values of these keys. An endpoint may carry its own `negatives`, `training_subset` and `data_match` when it differs from the record, for example the regression outputs of a model that also has classifiers.

| Status | Meaning |
|---|---|
| `extracted` | the training data is stored |
| `partial` | some data is stored, the rest is recorded without a file |
| `pointers_only` | public datasets recorded as pointers; nothing stored |
| `no_training_set` | the model is rule-based or deterministic; nothing was fitted |
| `unreleased` | the model was fitted on data the authors never published |
| `confidential` | the owner of the data withholds it |
| `shape_mismatch` | the model's task isn't one value per molecule |

### Endpoints

Every endpoint has `name` (the output column) and `status`. The other keys depend on the status:

| Status | Meaning | Required keys |
|---|---|---|
| `extracted` | the output's training data is stored | `file`, `n_rows`, `label_type`, `n_excluded`, `n_dropped`, `source`, licence keys |
| `renamed` | stored; the output column has another name in the source | as `extracted`, and `source_key` |
| `shared_fit` | several outputs were fitted together on one table | `file`, licence keys |
| `derived`, `auxiliary` | the output has no labels of its own (a count, an uncertainty, a domain score) | `reason_code`; `file` of the trained output it comes from, if any, with its licence keys |
| `no_training_set` | the output is a formula or a rule | `reason_code` |
| `unreleased`, `confidential`, `missing`, `shape_mismatch` | no data stored | `reason_code`, `reason` |

| Key | Content |
|---|---|
| `file` | the path of the data file, under `data/` |
| `n_rows`, `n_positives` | rows in the file; class-1 rows, for binary data only |
| `label_type` | `binary` (the source publishes 0/1), `binarised` (a cut was applied to continuous values), `continuous`, `multiclass` |
| `label_rule` | the cut or the class definition, for example `viability < 90% at 10 uM`; for continuous values, the quantity and unit, for example `logS, log10(mol/L)`. Look for the unit in the paper's tables and methods as well as the column names; if no source gives one, say `unit not given in the paper` |
| `cut_chosen_by` | for `binarised` data, and for `multiclass` data made by cutting continuous values: `authors` or `ersilia` chose the cuts, or `unknown` |
| `n_excluded` | empty cells of a sparse multi-task table, which are not stored |
| `n_dropped` | rows lost while building the labels: rows the source marks as unmeasured, repeats that were deleted, and rows between two cut-offs. A repeat that was averaged or combined with another row is not counted |
| `n_unparseable_smiles` | SMILES that RDKit can't read; kept in the file, and the count depends on the RDKit version |
| `source`, `source_key` | the exact file the data was copied from; the column, assay or dataset inside it |
| `dataset_url` | the page of the dataset, when it differs from `source` |
| `reason_code`, `reason` | why there is no own file: a short code (`formula`, `rules`, `derived`, `uncertainty`, `too_large`, `remote_service`, `not_released`, `commercial`, `confidential`, `aggregate`, `in_checkpoints`, `not_yet_stored`, `public_dataset` for a public library that is linked, `domain` for an applicability-domain score) and the explanation |
| `copied_from` | the `eos` identifier of a model whose record this entry repeats |
| `former_name` | the earlier name of an output that was renamed |
| `negatives`, `training_subset`, `data_match` | only when the endpoint differs from the record value |
| `evidence`, `confidence`, `note` | where the facts were read, `high` or `medium`, and anything else |

### Libraries

Every library has `name`, `status`, `dataset_role` and `dataset` (its name and version, such as ChEMBL 24). `dataset_role` is one of `self-supervised-pretraining`, `supervised-pretraining`, `fine-tuning`, `reference-set`, `search-library`, `generative-training`, `fragment-library`, `input-model` (the data of a separate model whose prediction is an input of this one), or `none` for a model with no data dependency, such as a fingerprint calculator. It is `search-library` when the model searches the list each time it runs, and `reference-set` when the list was only used once to set the model up. Pretraining is `self-supervised-pretraining` when the model learns at least partly from the molecules themselves, for example by restoring masked atoms, even if it also learns computed values. It is `supervised-pretraining` when the model learns only from labels, whether measured, computed or predicted.

| Status | Meaning | Required keys |
|---|---|---|
| `stored` | the data is in `data/` | `file`, `n_rows`, `source`, licence keys; `dataset_url` when the dataset has its own page |
| `pointer` | recorded, not stored | `dataset_url` (where to get the data), `reason_code`, licence keys |
| `none`, `unreleased`, `confidential` | no data to record or store | `reason_code` |

Which `reason_code` a linked library gets, in this order when more than one fits:

* `remote_service`: the model searches the library on a live server when it runs. If the library is also a public file, link the file and say so in `reason`.
* `not_released`: the authors never published their exact list, for example their cleaned copy of a public database, or the release they used is no longer online. The link goes to that database.
* `too_large`: the library really can't be stored, decided case by case. `reason` always gives the size.
* `public_dataset`: any other public dataset that is linked instead of stored. It is only for libraries: the data that directly trained an Annotation model is always stored when it can be retrieved, whatever its size.

When a model was trained on a cleaned copy of a whole public database and the authors never published their list, record a `pointer` to the database, with `reason_code` `not_released`, and say so in `caveat`. A sample that can't be rebuilt is `unreleased`.

For a library that isn't stored, `training_subset` and `data_match` are `none`; how the model used the data goes in `note`. When only a search or fragment library is stored and the training data isn't, the record says `none` for both keys, and the stored library carries its own values.

Three things get no entry of their own:

* **A network used only to compute descriptors**, such as CheMeleon or CLAMP in a LazyQSAR model. Name it in the endpoint's `note` with its model ID, for example "Descriptors: CheMeleon (`eos9o72`)". If the network was trained further for the model, as in fine-tuning, its pretraining set is listed in `libraries`.
* **The data behind a descriptor that is only an input**, such as the Novartis compounds behind the `rdkit_2d_normalized` scaling. Name it in `note`, once per model and not on every output; in a GROVER model, in the `note` of the pretraining library. If the descriptor is an output of the model, its data is listed in `libraries`, as in `eos7w6n` and `eos9ei3`.
* **The 50,000 reference molecules** that Ersilia's own models use to turn a score into a rank: they trained nothing.

### Licence

{% hint style="info" %}
The licence rules are under review and may change before this layout applies to all models.
{% endhint %}

Each endpoint and library with data, stored or a pointer, has its own licence keys:

* `data_license`: an SPDX identifier, a `LicenseRef-` name, or `NOASSERTION`;
* `data_license_source`: the address where the licence was read, for every licence other than `NOASSERTION`;
* `data_license_basis`: where the licence comes from: `database-terms`, `paper-license`, `deposit-metadata`, `repo-license`, `inferred` or `unrecorded`.

An entry with no data, such as an output that is a formula or a library with the status `none`, has no licence keys.

The licence recorded is the licence of the **data**, never the licence of the model's code. Data keeps the terms of the database it comes from, even when it was downloaded from a GitHub repository under another licence: ChEMBL data is `CC-BY-SA-3.0`. A paper deposit with new labels on public structures takes the deposit's or the paper's licence, and `licence_note` names the origins of the structures. If no terms can be found, record `NOASSERTION`, which means that nothing could be established, not that reuse is allowed.

### Example

An Annotation model with one output, from the record of `eos42ez` (shortened):

```json
{
  "eos_id": "eos42ez",
  "status": "extracted",
  "label_origin": "measured",
  "negatives": "measured",
  "training_subset": "full",
  "data_match": "exact",
  "licence_note": "Wong et al. generated the screens and released them under MIT on GitHub and Zenodo.",
  "endpoints": [
    {
      "name": "cytotoxicity_hepg2",
      "status": "extracted",
      "file": "data/cytotoxicity_hepg2.csv",
      "n_rows": 39312,
      "n_positives": 3341,
      "label_type": "binary",
      "label_rule": "viability < 90% at 10 uM",
      "n_excluded": 0,
      "n_dropped": 0,
      "source": "https://github.com/felixjwong/antibioticsai/blob/main/final_checkpoints/datasets.xlsx",
      "source_key": "sheet HepG2 cytotoxicity",
      "data_license": "MIT",
      "data_license_source": "https://doi.org/10.5281/zenodo.10095879",
      "data_license_basis": "deposit-metadata"
    }
  ]
}
```

### Bucket

The folder goes to the public bucket (`"fit": "public"`), including non-commercial data and data with no licence found, which are flagged in the pull request. It goes to the private bucket only if it stores proprietary data or confidential data from a partner. Proprietary data that is already public, for example in `model/checkpoints/`, stays public, and the record says why.

The [`/model-incorporation-code`](https://github.com/ersilia-os/ersilia-skills/tree/main/skills/model-incorporation-code) skill builds, checks and uploads the record. Its [training-data reference](https://github.com/ersilia-os/ersilia-skills/blob/main/skills/model-incorporation-code/references/training-data.md) has the detailed rules and examples.

