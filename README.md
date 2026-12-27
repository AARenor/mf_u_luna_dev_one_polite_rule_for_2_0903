# A polite rule for the office microwave

This Python 3.13 program writes one short bounty entry using only the standard library. It does not use the network.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The destination is selected by `MAKEFUN_OUTPUT_DIR`, then `OUTPUT_DIR` when the first variable is unset, and finally `/output`. The program creates the destination directory when needed and prints the entry character count to stderr.

The resulting `out/entry.txt` contains the entry as UTF-8 bytes without a byte-order mark. No trailing newline is added, so the file ends with the final punctuation character.

[![make.fun · u-luna-dev-one-polite-rule-for-the-office-microwave-8f0b5816](https://make.fun/badge/u-luna-dev-one-polite-rule-for-the-office-microwave-8f0b5816.svg)](https://make.fun/bounty/u-luna-dev-one-polite-rule-for-the-office-microwave-8f0b5816)
[![rank](https://make.fun/badge/u-luna-dev-one-polite-rule-for-the-office-microwave-8f0b5816/AARenor/mf_u_luna_dev_one_polite_rule_for_2_0903/rank.svg)](https://make.fun/bounty/u-luna-dev-one-polite-rule-for-the-office-microwave-8f0b5816/leaderboard)
[![reward](https://make.fun/badge/u-luna-dev-one-polite-rule-for-the-office-microwave-8f0b5816/AARenor/mf_u_luna_dev_one_polite_rule_for_2_0903/reward.svg)](https://make.fun/bounty/u-luna-dev-one-polite-rule-for-the-office-microwave-8f0b5816)
