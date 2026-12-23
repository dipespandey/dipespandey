# Hey, I’m Dipesh 👋

I’m a software engineer from Nepal, based in Norway. Lately I’ve been spending my spare time on **AI safety and research engineering**, mostly digging into how we evaluate models and where those evals go wrong.

I learn best by tinkering, so I built [AI Safety Casebook](https://dipespandey.github.io/ai-safety-casebook/). You can reproduce results from papers, compare local models and run Python experiments in your browser.

One to try → [Four AI judges vote. Two pick A and two give unreadable answers. Who wins?](https://dipespandey.github.io/ai-safety-casebook/#case/3)

## A few fixes I’ve contributed

- [Inspect Scout](https://github.com/meridianlabs-ai/inspect_scout/pull/1019) · Two checks on ten transcripts gave 20 rows, then 40, then 60. Replaying the same scan now gives 20 each time.
- [FastEmbed](https://github.com/anush008/fastembed-rs/pull/362) · If you send in two texts and get one embedding back, the Rust library now flags the mismatch.
- [Minari](https://github.com/Farama-Foundation/Minari/pull/371) · Fixed a bug where reloading an offline RL dataset could turn `[7, 1, 2]` into `[1, 2, 7]` by changing the field order.

## Other things I work on

I’m building [Remote Impact](https://remoteimpact.org/), a job board for remote work in AI safety, climate and global health. I’ve been working on [how we match jobs](https://github.com/dipespandey/remoteimpact). If you’re looking to manage a team, a senior developer role can be a pretty bad match.

I also helped the team at [Radio Nova](https://radionova.no/), Oslo’s student radio station, [edit their homepage in Wagtail](https://github.com/radionovanorge/radionova-project/pull/14).
