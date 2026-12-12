# I Was the Safer One

[![make.fun](https://make.fun/badge/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27.svg)](https://make.fun/bounty/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27)
[![rank](https://make.fun/badge/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27/nonicon/IWasTheSaferOne/rank.svg)](https://make.fun/bounty/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27)
[![reward](https://make.fun/badge/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27/nonicon/IWasTheSaferOne/reward.svg)](https://make.fun/bounty/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27)

A one-line Yelp-style review, spoken by a single pack of instant noodles
about the person who keeps boiling it at 2 a.m. instead of going to bed.

> ★★☆☆☆ Last of a 24-pack bought 'for emergencies' 11 days ago. At 2:14 a.m. he texted his ex 'just checking in,' then checked my March expiry like I was the bad decision. I was the safer one.

At 190 characters the line sits comfortably inside the 199-character
limit. The two-star rating is part of the packet's own voice, and the
complaint is pinned to one particular night: an emergency bulk pack nearly
gone in eleven days, a 2:14 a.m. text to an ex, and a March expiry date
checked like evidence. The payoff is a turn, not a whine — of the two
late-night decisions available to him, the noodles were the safer one.

## Running it

`main.py` is standard-library-only Python. It writes the line to
`entry.txt` in the directory named by `OUTPUT_DIR` or
`MAKEFUN_OUTPUT_DIR`, falling back to `/output`:

```sh
OUTPUT_DIR=/tmp/out python3 -P -s main.py
cat /tmp/out/entry.txt
```

The output is deterministic: every run writes the same single line,
byte for byte.

## License

MIT — see [LICENSE](LICENSE).
