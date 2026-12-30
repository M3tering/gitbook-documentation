---
description: What is it and why?
icon: circle-question
cover: >-
  .gitbook/assets/Screenshot 2023-12-18 at 05-59-33 (351) Dear Alice -
  YouTube.png
coverY: 0
---

# What is the M3tering Protocol?&#x20;

M3tering is an open protocol for sharing authenticated energy measurements. People who supply, transmit, store and consume electricity can agree on a measurement while choosing their own rules for ownership, pricing and payment.

[V2](developer-docs/v2.0/README.md) is the current protocol. It gives each [M3ter](developer-docs/m3ters.md) a **lifetime account** that anyone can verify from signed evidence and that applications can read on Ethereum.

## Reimagining the grid

Conventional energy infrastructure often grows from the center outward. An institution finances generation, builds transmission and distribution lines, installs meters and enrolls customers. Where extending that infrastructure is slow or costly, communities can build dependable service incrementally by connecting local resources.

Each resource has a boundary across which energy flows. Participants agree on which meter represents that boundary. An agreement gives that measurement economic meaning.

{% hint style="info" icon="thought-bubble" %}
A home imports electricity from a network and exports electricity from its solar panels. A battery receives energy when it charges and supplies energy when it discharges. A transmission line accepts energy at one point and delivers it at another. An electric vehicle, generator, factory, appliance, microgrid, or entire city can be viewed through the same basic model.
{% endhint %}

## From measurements to agreements

Each meter signs the cumulative energy it has measured. Independent participants can relay those signatures or prove many readings together. A [Rollup](developer-docs/v2.0/state-evaluation-rollup.md) on Ethereum verifies the evidence and keeps the highest accepted account for each meter. An agreement can compare two account values to calculate how much energy was supplied, consumed or stored. The agreement determines who pays whom and at what price.

A solar installation might start by supplying several homes. A shop adds a generator. A clinic adds storage that receives priority during an outage. At each step, the participants can establish new agreements while continuing to use the same meter accounts.

A single installation’s account can support several agreements. One can compensate the supplier for energy delivered since the last settlement. Another can divide revenue among the owners of the installation. A tariff that varies by time of day also needs evidence of when the energy was measured.

## The cryptographic world meter

M3tering aims to be the **cryptographic world meter**, a common source of authenticated lifetime accounts that applications can read on the cryptographic world computer, Ethereum. Each application chooses which Rollup to follow and how to interpret changes in the accounts.

Any participant can [publish or preserve evidence](developer-docs/v2.0/data-payload-format.md), run a prover or [choose a Rollup](developer-docs/v2.0/state-evaluation-rollup.md#choosing-a-rollup-in-an-application) independently. These choices let communities share infrastructure without granting any one publisher, prover or application the power to decide which measurements everyone else must use.

[From V1 to V2](developer-docs/v2.0/README.md#from-v1-to-v2) explains how the protocol evolved from independently evaluating energy agreements to making the underlying measurements available to many applications.
