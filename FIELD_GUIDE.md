# Field guide

File names follow `{table}/{train|valid|test}/day-{01…07}-{role}.parquet`. The five roles below align **within a table and a day**. Use sample IDs rather than row numbers. Full column names and exact Arrow types are in [schema.json](schema.json).

| File role | Keys and values |
|---|---|
| watch_events/features | event_id, day_index, split, hour_bin, author_id, session_id, user_id; historical content and counts with masks |
| watch_events/labels | event_id, watch_time_s_capped (float64 seconds, 0–600 inclusive) |
| room_forecasts/features | forecast_id, day_index, split, hour_bin, author_id, session_id; historical content and counts with masks; no user ID |
| room_forecasts/queries | forecast_id, future_horizon_s (20 float32 offsets in seconds) |
| room_forecasts/labels | forecast_id; future content and counts with masks |

**Identity and time.** Each identifier is the first 128 bits of a domain-separated HMAC-SHA256, encoded as 32 hexadecimal characters. Sample keys identify exposures or snapshot pairs; shared author and session pseudonyms allow grouping, not matching individual events across tasks. Day indices are relative to the seven-day local window; the hour is 0–23 in Asia/Shanghai. No precise wall-clock timestamp is supplied. Repeated observations can remain linkable.

**Content.** In each stream, `history_cv`, `history_asr` and `history_comment` have shapes [20,64], [20,16] and [20,16]. Each has a Boolean `_mask` of shape [20]. Room labels use the same shapes and naming with `future_`. A slice spans 30 seconds; positions are ordered oldest to newest. The latest historical content slice is always masked. A future content window must close strictly before the split cutoff (target time + 30 seconds). Masked values are zero-filled; valid embeddings are unperturbed float32 vectors, not raw video, audio or text.

**Counts.** `history_counts` is [7,4] for watch and [5,4] for room. `future_counts` is [20,4] and exists only in room labels. Count values are int32; the corresponding `_mask` has the same shape. The four ordered channels are: all entrants (E), organic entrants (N), entrants watching at least ten seconds (T), and their organic subset (U). Each slice is released only if the source counts are valid and each disjoint cell U, N−U, T−U, E−N−T+U is either zero or at least five. Otherwise the four counts are jointly suppressed. The latest two history count slices are always masked; future counts exist only at positions 14–20 (one-based) and require target time + 40 seconds strictly before the split cutoff. Where the mask is true, zero is a genuine observation. Do not treat suppressed counts as genuine zeros when fitting transformations.

**Targets.** Watch time is the nonnegative duration in milliseconds capped at 600,000 and divided by 1,000, after checking that the full watch completed before the split cutoff. A watch-time label of 600 does not distinguish longer sessions. In the room stream the snapshot gap Δ is at least 600 seconds and below 660; the 20 offsets are Δ−570, Δ−540, …, Δ. A final query above 600 seconds is valid and is unrelated to the capped watch label. At exposure-time inference the predictor may instead be queried at fixed times 30,60,…,600 seconds.
