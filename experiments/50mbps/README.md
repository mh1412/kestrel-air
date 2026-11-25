# 50 Mbps exploration

Normal builds retain their bitrate and power defaults. `air-candidate.patch`
is an explicitly applied, AR9311-only bench experiment. In an isolated
checkout of this branch, run `git apply experiments/50mbps/air-candidate.patch`
and build with `BACKEND=ar9311` and the matching patched ar_libre dependency.
The normal Makefile's CROSS_COMPILE and ARLIBRE inputs still apply.

The patch raises the encoder limit, uses batched socket writes, selects a
53 Mbps target at high link capacity, and adjusts recovery/downshift behavior.
Actual delivered bitrate, not the configured encoder target, is the metric.
Power is fixed to 18 dBm unless KA_TEST_TX_DBM selects 9..18 dBm. This is a
controlled bench setting, not a universal power recommendation.

The experimental high-rate target bypasses the receiver's bitrate cap above
50 Mbps link capacity. It is not production policy. The decrease-only hook
is implemented only for AR9311; do not apply this patch to a HiSilicon build.
Matched 16 KiB-capable radio firmware is required. Congestion backoff remains.

This is a scoped port of the bench changes onto the current branch, retaining
spectator support and current strip timing. It omits diagnostic polling from
the old test copy and is not a byte-identical reproduction of that binary.
Combined behavior needs fresh hardware validation before deployment.
