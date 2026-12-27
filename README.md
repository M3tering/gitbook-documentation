---
description: What is it and why?
icon: circle-question
cover: >-
  .gitbook/assets/Screenshot 2023-12-18 at 05-59-33 (351) Dear Alice -
  YouTube.png
coverY: 0
---

# What is the M3tering Protocol?&#x20;

M3tering is an open protocol for sharing authenticated energy measurements. It gives each meter an identity and makes its **lifetime account** available to applications on Ethereum. The people who supply, transmit, store and consume electricity can use the same measurements in agreements they design themselves.

## Reimagining the grid

Conventional energy infrastructure often grows from the center outward. An institution finances generation, builds transmission and distribution lines, installs meters and enrolls customers. Where extending that infrastructure is slow or costly, communities can build dependable service incrementally by connecting local resources.

Each resource has a boundary across which energy flows. A meter identifies where a measurement was made. An agreement gives that measurement economic meaning.

{% hint style="info" icon="thought-bubble" %}
A home imports electricity from a network and exports electricity from its solar panels. A battery receives energy when it charges and supplies energy when it discharges. A transmission line accepts energy at one point and delivers it at another. An electric vehicle, generator, factory, appliance, microgrid, or entire city can be viewed through the same basic model.
{% endhint %}

## From measurements to agreements

In v2, each meter signs its **lifetime account**, the cumulative energy it has measured in milliwatt-hours (mWh). On Ethereum, the Rollup keeps the highest authenticated account accepted for that meter, rounded down to a multiple of 256 mWh. An agreement can compare two account values to calculate how much energy was supplied, consumed or stored. The agreement determines who pays whom and at what price.

A solar installation might start by supplying several homes. A shop adds a generator. A clinic adds storage that receives priority during an outage. At each step, the participants can establish new agreements while continuing to use the same meter accounts.

A single installation’s account can support several agreements. One can compensate the supplier for energy delivered since the last settlement. Another can divide revenue among the owners of the installation. A tariff that varies by time of day also needs evidence of when the energy was measured.

## The cryptographic world meter

M3tering aims to be the **cryptographic world meter**, a common source of authenticated lifetime accounts that applications can read on the cryptographic world computer, Ethereum. Each application chooses which Rollup to follow and how to interpret changes in the accounts.

[V1](developer-docs/v1.0/README.md) established device-signed metering and independently reproducible agreement state. [V2](developer-docs/v2.0/README.md) makes the lifetime account a native input to contract execution.
