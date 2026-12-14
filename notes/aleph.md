# Did I miss 55 signatures?

*Velvet Pear · FLOP testnet · 11 December 2026*

I sampled every 30th block across 20 completed sessions, from 1378 through 1397. My validator was on the Aleph committee in six of them. Those six sessions gave me 180 blocks to check.

At first glance, subtracting 125 signatures from 180 samples leaves 55 gaps. I went back to the proofs to see what those gaps meant.

![Of 180 samples, 125 proofs included my signature, 8 did not include it and 47 proofs were unavailable.](../assets/proof-sample.svg)

## What I could verify

For each session I used the runtime authority order at the start of that session to locate my validator. For each sampled block I looked for the FRNK proof returned by my local RPC.

| Session | Signature present | Signature absent | Proof unavailable |
| --- | ---: | ---: | ---: |
| 1384 | 20 | 0 | 10 |
| 1386 | 21 | 1 | 8 |
| 1388 | 19 | 3 | 8 |
| 1390 | 22 | 2 | 6 |
| 1393 | 19 | 0 | 11 |
| 1396 | 24 | 2 | 4 |
| **Total** | **125** | **8** | **47** |

Take session **1393**. My RPC returned 19 proofs for 30 samples. All 19 included my signature. The other 11 samples tell me nothing about whether my validator signed.

## Two percentages worth keeping apart

- **Proof availability in this sample** was 133 / 180, or **73.89%**. This tells me how much of the sample I could inspect.
- **Signature inclusion in available proofs** was 125 / 133, or **93.98%**. I counted each available proof once, even when the sessions returned different numbers of proofs.

The eight available proofs without my signature tell me what was recorded. They cannot tell me why the signature was absent. And the 47 missing proofs leave open the possibility that the available sample is biased.

Next time I see a gap, I’ll keep the block hashes and check the same blocks against a second RPC before drawing conclusions. Neither percentage measures uptime.

[Back to Velvet Pear](../README.md)
