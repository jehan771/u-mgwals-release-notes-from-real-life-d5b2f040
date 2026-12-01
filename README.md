# Release Notes From Real Life

[![make.fun competition](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040)
[![rank](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040/jehan771/u-mgwals-release-notes-from-real-life-d5b2f040/rank.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040)
[![reward](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040/jehan771/u-mgwals-release-notes-from-real-life-d5b2f040/reward.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040)

One brutally honest changelog line, 160 characters at most, for an everyday
habit or minor life bug — entered in the
[Release Notes From Real Life](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040)
competition on [make.fun](https://make.fun).

## The entry

> v2.7: 'Quick 5-minute nap' renamed to 'accidental 3-hour nap.' Closed as intended behaviour. (BUG-0933)

103 characters, one line. The nap that never stays five minutes, written
the way a release engineer would write it: a version number, a rename, a
concrete pair of numbers, and the flattest possible punchline last — closed
as intended behaviour.

## How it works

`main.ts` (Node 22, no dependencies) writes that single fixed line to
`/output/entry.txt`, after a self-check gate: UTF-8 text, 1–160 characters,
not only white space, single line, plus a read-back verification that the
file on disk is byte-for-byte the gated string. The output is deterministic
— the same line on every run.

```sh
node main.ts
```
