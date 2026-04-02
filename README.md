# RCA: VG5 DPE vs in-cab alerts (Company 828130)

Standalone copy of an internal root-cause analysis for sharing (Snowflake + fleet pipeline).

## Contents

| File | Description |
|------|-------------|
| [`data/RCA_DPE_Incab_Company828130_Vehicle3536780.md`](data/RCA_DPE_Incab_Company828130_Vehicle3536780.md) | Full RCA: per-day metrics, `eld_configs`, vehicle preferences vs IoT processor keys, VG5 observability, SQL appendix |

## Summary (high level)

- In-cab **alerts played** (VG5 observability) and coachable **DPE events** (FADB / dashboard) use different pipelines; counts will not match 1:1.
- FADB `veh_threshold` for the studied vehicle aligned with **processor defaults** when `hard_*_event_threshold` keys were missing, not with `hard_*_threshold` = 0.44 on the vehicle row.
- **`eld_configs`** in Snowflake did not contain harsh g-threshold history for this device.

**Study window:** 2026-03-26 — 2026-03-30 · **Vehicle** 3536780 · **Device** ADBV52FF180230

---

*This repo contains no customer PII beyond numeric IDs already present in the RCA. Do not add credentials or Snowflake tokens.*
