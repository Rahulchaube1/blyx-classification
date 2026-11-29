<img src="assets/logo.png" width="88" height="88" alt="Blyx penguin sorting prediction shapes into a four-cell confusion matrix.">

# Blyx Classification

Measure the mistakes a binary classifier makes at a decision threshold. The same accuracy can hide very different false-positive and false-negative costs. This library exposes the confusion counts and lets the caller assign the costs.

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-classification](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-classification.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-classification)

## Run the example

Install the Blyx 0.2.1 CLI, Rust 1.85 or newer, and a system linker. From this repository:

```sh
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

The example prints precision `0.5`, recall `0.5`, and total cost `6` for one false alarm costing 1 and one missed positive costing 5.

## Use in another Blyx project

```sh
git clone --depth 1 --branch v0.1.1 https://github.com/Rahulchaube1/blyx-classification.git vendor/classification
```

```blyx
use vendor::classification::classification;
fn main() {
    let table = class_confusion([1, 0, 1, 0], [0.9, 0.6, 0.4, 0.1], 0.5);
    println!(class_cost(at(table, 1), at(table, 3), 1.0, 5.0));
}
```

Save the program beside the `vendor` directory and run `blyxc native-run main.blyx`. For a shared Git project, a submodule can pin the exact library commit. The library has no package dependencies.

## API

| Function | Result |
| --- | --- |
| `class_confusion(labels, scores, threshold)` | Counts in the order TP, FP, TN, FN. One pass over aligned vectors. An empty vector signals invalid input. |
| `class_probability(score)`, `class_label(value)` | Check a probability in [0,1] or a binary label 0 or 1. |
| `class_positive(score, threshold)` | True when the score meets or exceeds the threshold. |
| `class_precision(tp, fp)`, `class_recall(tp, missed)`, `class_f1(tp, fp, missed)` | Binary positive-class metrics. A zero denominator gives 0. |
| `class_cost(fp, missed, fp_cost, fn_cost)` | Weighted error cost. Supply counts for totals or rates for cost per observation. |

Use equally sized, nonempty vectors, finite probabilities, and a threshold in [0,1]. Supply nonnegative counts and costs to the scalar helpers. Pick a threshold on validation data and evaluate it on separate held-out observations.

[Blyx package catalog](https://www.blyx-lang.space/packages) · [Blyx compiler](https://github.com/Rahulchaube1/blyxxxx/releases/tag/v0.2.1)

## Contribute

Run the documented tests, then open a pull request with a small input that reproduces the behavior you want to change. Include the expected result and your Blyx compiler version. [Package issues](https://github.com/Rahulchaube1/blyx-classification/issues) · [Ecosystem catalog](https://www.blyx-lang.space/packages)

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).
