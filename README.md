# Measuring memorization in federated language models

Can one participant make a shared Portuguese language model more likely to recall a record held by another participant? This repository lays out the experiment and documents candidate training corpora.

## What you can inspect today

The [dataset notes](docs/datasets/README.md) describe the structure, size and selection criteria for Adrenaline, OuterSpace, BrWaC, MultiWOZ-PTBR and WackyWacky. The corpora themselves are stored separately.

[main.py](main.py) opens the GigaVerbo v2 training split in streaming mode, applies `edu_int_score >= 4` lazily and prints the dataset object. With access to the dataset, run

```sh
python -m pip install -r requirements.txt
python main.py
```

Printing the stream does not count the matching tokens. The Tucano generation example is commented out. The federated training loop and leakage measurements below are research plans. A related implementation is available in [federated-learning-protect](https://github.com/MatheusFerraroni/federated-learning-protect).

## Proposed comparison

Start with a small model that can be retrained repeatedly. The initial corpus proposal targets about one billion tokens. The dataset notes record a later selection stage that leaves GigaVerbo out, while the streaming example still uses it.

Give each client a separate set of fictional identities and attributes. A participant in the comparison group trains on the same sentence patterns without seeing the other clients' records. Prompt the shared model with a fictional name and check whether it completes attributes belonging to that identity.

Compare exact and partial matches with and without that participant. Track repetition count, training round and number of participating adversaries alongside Portuguese language quality. This makes it possible to assess how a defense changes both recall and utility.

Use only synthetic extraction targets and keep the records assigned to different clients isolated.
