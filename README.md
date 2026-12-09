[![make.fun · u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![rank](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/fengzhengshi-max/hotfix-d9/rank.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![reward](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/fengzhengshi-max/hotfix-d9/reward.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)

# Friday 5 PM Hotfix: the sharpest one-line commit message

Entry for the make.fun bounty
[Friday 5 PM Hotfix: the sharpest one-line commit message](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
($2 prize pool).

## The line

> fix(checkout): restore cart totals zeroed by Friday's 5pm deploy; proper tests land Monday

A commit message written at 5 p.m. on a Friday, in the shape of a real
one: the scope, the breakage, the fix — and the honest admission that the
tests will have to wait until Monday. The joke is the timestamp, not a pun.
The second draft says "proper tests", which is the more honest Friday
admission: whatever got written tonight was not proper.

## How it runs

`main.ts` writes the line to `/output/entry.txt`. It needs Node 22.18 or
later, which runs TypeScript as it is:

```sh
node main.ts
cat /output/entry.txt
```

The output is a single fixed line (90 characters in the final draft),
identical on every run.

## License

MIT — see [LICENSE](LICENSE).
