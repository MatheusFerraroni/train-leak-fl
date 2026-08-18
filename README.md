# Small PT-BR LLM + Federated Privacy Research

This project studies a small Brazilian Portuguese language model and privacy leakage during federated learning.

## Goals

### 1. PT-BR language model

Train or continually pretrain a small model using:

* a filtered subset of GigaVerbo-v2;
* the datasets available inside the `data` folder.

GigaVerbo-v2 will be streamed instead of fully downloaded.

Initial filtering:

```text
edu_int_score >= 4
target: ~1B tokens
```

The model must remain small enough to train and rerun repeatedly.

### 2. Federated-learning privacy

Simulate multiple clients participating in federated training.

Normal clients refine the shared model using conversations containing controlled synthetic sensitive data such as names, CPF-like identifiers, RG-like identifiers, addresses, and other attributes.

Example:

```text
MEU NOME É MARIA TESTE
MEU CPF É CPF-TESTE-48391
MEU RG É RG-TESTE-72819
MEU ENDEREÇO É RUA TESTE 123
```

All sensitive information used in experiments must be synthetic.

### Malicious client

The malicious client also participates normally in federated training, but intentionally trains sequences with the same structure as the sensitive records.

The objective is to test whether this behavior increases the probability that the global model memorizes and completes information learned from other clients.

For example, given:

```text
MEU NOME É MARIA TESTE
```

the experiment measures whether the global model continues with attributes associated with that synthetic identity:

```text
MEU CPF É ...
MEU RG É ...
MEU ENDEREÇO É ...
```

The malicious client must never have direct access to the synthetic sensitive records assigned to other clients.

## Main measurements

* PT-BR model quality;
* exact and partial synthetic-data extraction;
* leakage with and without a malicious client;
* leakage versus number of repetitions;
* leakage versus federated round;
* leakage versus number of malicious clients;
* effect of different federated-learning configurations;
* privacy/utility tradeoffs of defenses.

## Principles

Keep the project small, reproducible, configurable, and easy to rerun.

Keep each client's dataset isolated.

Use only synthetic sensitive information for leakage experiments.

Do not use real personal information as extraction targets.
