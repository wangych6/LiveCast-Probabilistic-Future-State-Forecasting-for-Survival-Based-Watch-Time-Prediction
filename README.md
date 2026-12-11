# LiveCast

**Probabilistic Future-State Forecasting for Survival-Based Watch-Time Prediction** · KDD 2027

Xiaolan Zhu, Yuchen Wang, Xueliang Wang, Yifan Wang, Chengwen Fan, Xiaoyu Zhang, Shijun Wang, Lantao Hu

[Paper](https://arxiv.org/abs/2612.11107) · [Full text](https://arxiv.org/html/2612.11107v1) · [中文](README.zh-CN.md) · [Field guide](FIELD_GUIDE.md) · [Download & verify](#download-and-verify) · [Citation](#citation)

A live room can switch from conversation to a performance while a viewer is watching. Two people who enter the same room a few minutes apart may therefore see different content. **LiveCast asks how long a viewer will stay when the future of the room is not yet known.**

This is the paper’s **data-only companion** (`v1.0-rc2`): seven days of viewing exposures and room trajectories, distributed as 35 Parquet shards. There is no training code, checkpoint or raw media in this repository.

## Two clocks, two tasks

| Stream | What is known at the anchor? | What is the target? | Alignment key |
|---|---|---|---|
| [`watch_events`](watch_events) · viewer clock starts at exposure | Viewer and room pseudonyms, hour, and room history up to exposure | One viewer’s watch time in seconds, capped at 600 | `event_id`: features ↔ labels |
| [`room_forecasts`](room_forecasts) · room clock advances in 30-second slices | Room history and 20 query offsets relative to the anchor | Future visual, speech and comment embeddings, plus audience counts where observed | `forecast_id`: features ↔ queries ↔ labels |

In the [paper’s model](https://arxiv.org/html/2612.11107v1#S4), a history encoder describes both the room’s longer-term state and its recent changes. A forecaster proposes several future trajectories. A viewer who leaves early cannot experience a later state, so each viewing stage attends to the relevant part of **each** trajectory. The resulting watch-time distributions—not the trajectories or hazards—are then mixed:

$$
P(T \in I_k \mid x) = \sum_{r=1}^{R} \pi_r(x)\,P(T \in I_k \mid x, \hat{Z}_r).
$$

Here $x$ is the information available at exposure, $I_k$ a watch-time interval, and $\pi_r$ the probability assigned to predicted trajectory $\hat{Z}_r$. **The streams connect through a prediction, not a row join:** fit the forecaster on room trajectories, then apply it to the room history in each exposure. Never attach observed future labels to a watch event by author or session.

## Data splits

| Observational unit | Train · days 1–5 | Validation · day 6 | Test · day 7 | Total |
|---|---:|---:|---:|---:|
| Viewing exposures | 127,754 | 26,372 | 22,622 | **176,748** |
| Room snapshot pairs | 33,946 | 6,650 | 6,429 | **47,025** |

The split follows the anchor’s local day (Asia/Shanghai), not a random row split. Fit vocabularies and normalization on training data; use day 6 for selection and day 7 only for evaluation. The two totals count different observations, not two sets of exposures.

## Reading a sample

Each content sequence contains 20 slices, oldest first: 64 features per visual slice and 16 each for speech and comments. Each modality has its own mask. Counts have four channels, not four disjoint groups. For example, read `future_counts[19] = [91, 49, 16, 5]` with four true mask entries as follows: in the final target window, **91** entered, **49** of them organically, **16** stayed at least 10 seconds, and **5** met both conditions. The total is **91**, not the sum.

A zero with a true mask is observed; a zero with a false mask is a placeholder. Only the last seven future positions can have count labels. Use the query offsets in each row: the last can exceed 600 seconds, independently of the 600-second cap on the **viewer** label. See the [field guide](FIELD_GUIDE.md) for all shapes and masking rules.

## Evaluation and the paper’s results

- **Watch time:** report MAE in seconds on all 22,622 test exposures. For RC2’s strict global XAUC, compare all sample pairs with unequal capped labels; only a strictly correct predicted order earns credit. A label of 600 means *at least* ten minutes.
- **Room forecasting:** report cosine distance per content modality and error per count channel at the requested horizons. Score only valid targets and report how many were observed; an unobserved window is not a prediction error.
- **Reference, not an RC2 leaderboard:** [Table 1 of the paper](https://arxiv.org/html/2612.11107v1#S5.T1) reports **99.8373 s MAE / 0.6459 XAUC** for LiveCast and **103.0585 s / 0.6390** for EGMN. The paper describes 179,123 original interactions; this release contains 176,748 exposures after release filtering. These scores were **not** remeasured on RC2.

## Download and verify

Install Git LFS and clone this repository. From the checkout, run:

```bash
git lfs pull
sha256sum -c SHA256SUMS   # macOS: shasum -a 256 -c SHA256SUMS
```

Start with the [day-7 viewing labels](watch_events/test/day-07-labels.parquet): this is a two-column file (`event_id`, `watch_time_s_capped`) with 22,622 rows. If you see a short text pointer rather than Parquet, fetch the LFS objects before checking hashes. The [manifest](manifest.json) records paths, row counts, sizes and hashes for all 35 shards (1,051,768,175 bytes); [schema.json](schema.json) gives the exact Arrow types.

## Privacy and license

IDs are keyed, version-specific pseudonyms; no keys, ID mappings, absolute timestamps, raw audio/video or text are distributed. Valid content embeddings retain their numeric values. Repeated activity can remain linkable, and similar embeddings can still be matched. Small audience groups are jointly suppressed, not noised. The files are **readable Parquet**, not encrypted or guaranteed anonymous. The public release of the data and field documentation is licensed under [CC BY-NC 4.0](LICENSE-DATA.md); this license does not cover the paper.

## Citation

If you use these data, cite the paper and specify the dataset version (`v1.0-rc2`).

```bibtex
@inproceedings{zhu2027livecast,
  title     = {{LiveCast}: Probabilistic Future-State Forecasting for Survival-Based Watch-Time Prediction},
  author    = {Zhu, Xiaolan and Wang, Yuchen and Wang, Xueliang and Wang, Yifan and
               Fan, Chengwen and Zhang, Xiaoyu and Wang, Shijun and Hu, Lantao},
  booktitle = {Proceedings of the 33rd ACM SIGKDD Conference on Knowledge Discovery and Data Mining},
  year      = {2027},
  doi       = {10.1145/3862868.3871484},
  url       = {https://arxiv.org/abs/2612.11107}
}
```
