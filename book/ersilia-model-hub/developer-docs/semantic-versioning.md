---
description: This page describes how versioning is handled in Ersilia
---

# Semantic versioning

In general, all Ersilia versions use `vMAJOR.MINOR.PATCH` (for example `v1.2.0`). No date-based or build-number schemes.

The core rule is to choose the version by the effect on the people who use the thing, not by which files changed.

### Model versioning in the Ersilia Model Hub

Every model is released as `v1.0.0` when it is incorporated. After that, every change merged into `main` is released.

#### Major: the change can break existing uses

* Checkpoints change (retraining, fine-tuning, new weights).
* Output columns change: a column is added, removed, renamed or reordered, or its type changes.

#### Minor: same output columns, same values

* Code, dependency or Docker image changes where outputs match the previous release.
* Serving and performance changes with matching outputs: for example, speed-ups, bounded memory, smaller images, an added GPU option.
* Bug fixes that do not change values users already have (for example, inputs that failed now return a result).

#### Patch: nothing that runs has changed

* Metadata, README or licence-field updates.
* Descriptions or direction in `run_columns.csv`, with column names, order and types unchanged.

{% hint style="warning" %}
Be mindful of major releases since they imply that many processes will have to be triggered down the line, including pre-calculations in Isaura.
{% endhint %}

### Package versioning

The Git tag, the GitHub release name and `[project].version` in `pyproject.toml` must all match. A release is blocked otherwise. Publish to PyPI from a GitHub Action triggered by a release. Packages start at `v0.1.0`.

#### Major: re-thought functionality, existing code or scripts can break

* Remove or rename a public function, class, argument, CLI command or flag.
* Important changes in the functionality of the package.
* Change an input or output file format incompatibly.

#### Minor: new capability, occasionally breaking

* Add a public function, class, argument (with a default), CLI command or flag.
* Deprecate something (it still works, with a warning).

#### Patch: same interface, same behaviour

* Bug fixes that make the package behave as documented.
* Internal refactors, performance improvements without interface change.
* Dependency pin updates that do not change behaviour.
* Documentation, README and CI changes that ship in a release.

{% hint style="danger" %}
Do not abuse major versioning. Oftentimes, during package development, important changes are introduced before a package is _widely_ used. If the package is very recent and it has not been announced yet, refrain from bumping to a major version.&#x20;
{% endhint %}
