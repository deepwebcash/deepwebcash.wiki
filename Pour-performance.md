# Caution

These benchmarks are (very) out-of-date. Please see https://speed.dw.cash instead.

# Verification time

Verifying a Pour on my system:

* i7-3770S @ 3.10GHz
* 32GB RAM

On average, takes **~ 0.04328s** per Pour.

This is with the `ALT_BN128` curve implementation inside of libsnark.

# Pour generation statistics

These stats come from EC2 "m4.2xlarge" instances, which are apparently "E5-2676 v3 @ 2.40GHz" 8-core Intel CPUs.

## Tree depth 5
* Peak memory usage (Pour): **~ 2.1 GiB**
* Time: **~ 75.9438s**
* Download massif log: https://dw.cash/downloads/massif.dwcash.5

![](http://i.imgur.com/FXI9cdN.png)

## Tree depth 25
* Peak memory usage (Pour): **~ 5.2 GiB**
* Time: **~197.7387s**
* Download massif log: https://dw.cash/downloads/massif.dwcash.25

## Tree depth 30
* Peak memory usage (Pour): **~ 6.0 GiB**
* Time: **~222.4626s**
* Download massif log: https://dw.cash/downloads/massif.dwcash.30

## Tree depth 35
* Peak memory usage (Pour): **~ 6.7 GiB**
* Time: **~256.6342s**
* Download massif log: https://dw.cash/downloads/massif.dwcash.35
