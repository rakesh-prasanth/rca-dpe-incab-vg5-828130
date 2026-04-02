# RCA: VG5 DPE vs in-cab alerts — Company 828130, Vehicle 3536780

**Date:** 2026-04-02  
**Scope:** Harsh events (HA / HC / HB), mid-layer DPE candidates, FADB `driver_performance_events`, server `veh_threshold`, VG5 observability (in-cab), and config/threshold lineage.  
**Primary window:** 2026-03-26 through 2026-03-30 (production / K2 prod, Snowflake).

---

## 1. Executive summary

- **In-cab “alerts played”** (VG5 observability) and **coachable DPE “events”** (FADB / dashboard) are **different pipelines** with different filters; counts should not be expected to match 1:1.
- For this vehicle, **FADB `veh_threshold`** values (**0.38 g HA**, **0.34 g HB**, **0.40 g HC** on relevant days) align with **safety-iot-processor defaults for the “heavy” branch when `hard_*_event_threshold` is missing** — not with **`vehicles.preferences`** keys **`hard_*_threshold` = 0.44**.
- **`eld_configs`** in Snowflake for this device shows **a single version** with **no harsh g-threshold fields**; **no day-level threshold history** is available from that table for this RCA window.
- **`driver_performance_events.status`:** fleet listing queries use **`status = 0`** (active). For this slice, **all harsh rows were `status = 0`**; **`status = 1` was 0**. **Dashboard-style visibility** is best approximated by **`status = 0` AND `NOT below_vehicle_threshold`**.
- **Mid-layer** `PRODUCTION_JSON_DPE_CANDIDATES_WH` does **not** store `threshold_type` or `veh_threshold`; those appear on the **final DPE row** in FADB (`veh_threshold`, `additional_data:threshold_type`).

---

## 2. Identifiers

| Entity | Value |
|--------|--------|
| Company ID | `828130` |
| Vehicle ID | `3536780` |
| ELD device ID | `1924590` |
| Device identifier | `ADBV52FF180230` |
| Model | `vg5ai` |

---

## 3. Per-day report — vehicle 3536780 (tabular summary)

**Definitions**

- **Mid-layer `dpe_candidate` (vid):** `DB_WH.SAFETY.PRODUCTION_JSON_DPE_CANDIDATES_WH`, `dpe_trigger = 'dpe_candidate'`, distinct `offline_id` by `subtype` and `created_at::date`.
- **Mid-layer `dpe_candidate_incab`:** same table, `dpe_trigger = 'dpe_candidate_incab'`.
- **Peak g (mid-layer):** `max_accel` on the candidate row.
- **FADB:** `DB_WH.K2_PROD_PUBLIC.DRIVER_PERFORMANCE_EVENTS`; **`acceleration`** is peak g on the stored event.
- **`veh_th` (HA / brake / corner):** distinct `ROUND(veh_threshold, 2)` from FADB **per day × subtype** (listed as HA / HB / HC). Empty when no row of that type that day.
- **`threshold_type`:** `TRY_PARSE_JSON(additional_data):threshold_type` (here: `custom_vehicle_thresholds`).
- **Dashboard eligible:** `status = 0` AND `NOT below_vehicle_threshold`.
- **`st=0 & below veh th`:** `status = 0` AND `below_vehicle_threshold`.

| event_date | vehicle_id | mid dpe_candidate (vid): HA / HC / HB | mid dpe_candidate_incab: HA / HC / HB | FADB total | FADB HA / HC / HB | veh_th HA / brake / corner (g) | threshold_type | status 1 | status 0 | dashboard eligible | st=0 & below veh th | FADB accel min / max / avg |
|------------|------------|----------------------------------------|----------------------------------------|------------|-------------------|----------------------------------|----------------|----------|----------|---------------------|---------------------|----------------------------|
| 2026-03-26 | 3536780 | 5 HA, 9 HC, — | 5 HA, 9 HC, — | 10 | 2 / 8 / 0 | 0.38 / — / 0.40 | custom_vehicle_thresholds | 0 | 10 | 8 | 2 | 0.333 / 0.494 / 0.428 |
| 2026-03-27 | 3536780 | — | — | — | — | — | — | — | — | — | — | — |
| 2026-03-28 | 3536780 | 11 HA, —, 1 HB | 2 HA, 1 HC, 1 HB | 7 | 6 / 0 / 1 | 0.38 / 0.34 / — | custom_vehicle_thresholds | 0 | 7 | 5 | 2 | 0.341 / 0.519 / 0.421 |
| 2026-03-29 | 3536780 | 3 HA | — | 2 | 2 / 0 / 0 | 0.38 / — / — | custom_vehicle_thresholds | 0 | 2 | 0 | 2 | 0.367 / 0.373 / 0.370 |
| 2026-03-30 | 3536780 | 12 HA, —, 1 HB | — | 8 | 7 / 0 / 1 | 0.38 / 0.34 / — | custom_vehicle_thresholds | 0 | 8 | 2 | 6 | 0.331 / 0.384 / 0.351 |

---

## 4. VG5 observability — in-cab “played” (same device, same window)

**Table:** `DB_WH.VG5_OBSERVABILITY.PRODUCTION_VG5_OBSERVABILITY_DATA`  
**Filter:** `deviceid = 'ADBV52FF180230'`, `source = 'com.motive.alertservice.AlertServiceApplication'`.

**“Played”:** `subject IN ('Incab Alert Played', 'IncabAlertPlayed')` — for this device/days, counts were under **`Incab Alert Played`** only.

| event_date | Incab Alert Played (row count) |
|------------|--------------------------------|
| 2026-03-26 | 15 |
| 2026-03-27 | 3 |
| 2026-03-28 | 36 |
| 2026-03-29 | 13 |
| 2026-03-30 | 15 |

**Other useful `subject` values (same source):** `Incab Alert Received`, `Incab Alert Suppressed`, `Incab Alert Created`, `Incab Alert Paused`. There is no single boolean “played”; lifecycle is carried by **`subject`** (and camelCase variants can appear on other devices).

---

## 5. `eld_configs` (Snowflake) — versions and thresholds

**Table:** `DB_WH.K2_PROD_PUBLIC.ELD_CONFIGS` for `eld_device_id = 1924590`.

| Finding | Detail |
|---------|--------|
| Rows | **1** |
| `version` | **1** only |
| `created_at` / `updated_at` | **2025-06-17** (no updates in Mar 2026 window) |
| `config` JSON | `{"eld_config_version": 1}` only — **no** HA/HB/HC g thresholds |
| Activity 2026-03-26 — 03-30 | **None** (no new/updated config rows in that range) |

**Conclusion:** This RCA **cannot** use `eld_configs` for **day-based customer threshold changes** for this fleet; thresholds for DPE are driven elsewhere (vehicle preferences + IoT processor + `dpe-service`).

---

## 6. Vehicle preferences vs safety-iot-processor (key mismatch)

**Source:** `DB_WH.K2_PROD_PUBLIC.VEHICLES.preferences` for `id = 3536780` (snapshot).

| Key (Snowflake) | Value |
|-----------------|--------|
| `hard_accel_threshold` | 0.44 |
| `hard_brake_threshold` | 0.44 |
| `hard_corner_threshold` | 0.44 |
| `weight_rating` | `CLASS_2` (maps to **Medium** in app code) |

**Processor behavior:** `src/fleet/services/safety-iot-processor/app/domain/model/vehicle.go` reads **`hard_accel_event_threshold`**, **`hard_brake_event_threshold`**, **`hard_corner_event_threshold`**. If **nil**, it returns **heavy-class defaults** immediately for HA (and analogous paths for brake/corner), e.g.:

- Accel heavy default: **0.38**
- Brake heavy default: **0.34**
- Corner heavy default: **0.40**

**Drive “V4” floors by weight** (when `*_event_threshold` **is** present and feature flag applies): accel light/medium/heavy **0.44 / 0.41 / 0.38**, brake **0.44 / 0.38 / 0.34**, corner **0.44 / 0.42 / 0.40** — see `hardEventThresholdDefaults` in the same file.

**`getThresholdAndThresholdType`:** `src/fleet/services/safety-iot-processor/app/usecase/dpe_candidate_processor_usecase.go` — sets protobuf `VehThreshold` / `ThresholdType` sent toward `dpe-service`.

---

## 7. `dpe-service` (VG5) — additional server floor

**Path:** `src/safety/services/telematics/dpe-service/filter/dpe_builder.py` — `build_vg5_dpe` enforces **minimum g** by **`vehicle_type`** before posting to k2web; **`veh_threshold`** gates **`below_vehicle_threshold`**. This is **downstream** of the IoT processor.

---

## 8. Recommendations

1. **Align preference keys:** Ensure **`hard_*_event_threshold`** is populated (or **dual-read** `hard_*_threshold`) if the UI only writes the latter — otherwise **`veh_threshold` on DPE** will **not** reflect the 0.44 dashboard setting.
2. **Do not use `eld_configs`** alone for harsh g threshold RCA in WH where JSON is empty; use **vehicle preferences + FADB `veh_threshold`**.
3. **Reporting:** Compare **VG5 observability `Incab Alert Played`** to **FADB dashboard-eligible** counts with explicit definitions; add **`data:event_type`** filters for harsh-only incab if needed.
4. **Historical preferences:** Snowflake **`vehicles`** is typically **current** state; true day-over-day preference history needs **audit/snapshot** tables if available.

---

## Appendix A — SQL queries

### A.1 Per-day spine + mid-layer + FADB (company / vehicle scope)

Replace `company_id` and date bounds in `params`.

```sql
WITH params AS (
  SELECT 828130::NUMBER AS company_id,
         DATE '2026-03-26' AS d0,
         DATE '2026-03-30' AS d1
),
vehicles AS (
  SELECT v.id AS vehicle_id, e.identifier
  FROM db_wh.k2_prod_public.vehicles v
  JOIN db_wh.k2_prod_public.eld_devices e ON e.id = v.eld_device_id
  CROSS JOIN params p
  WHERE v.company_id = p.company_id
),
days AS (
  SELECT x.dt
  FROM (
    SELECT DATEADD('day', SEQ4(), p.d0)::DATE AS dt, p.d1
    FROM params p, TABLE(GENERATOR(ROWCOUNT => 400))
  ) x
  WHERE x.dt <= x.d1
),
spine AS (
  SELECT d.dt AS event_date, v.vehicle_id, v.identifier
  FROM days d
  CROSS JOIN vehicles v
),
mid AS (
  SELECT
    c.created_at::DATE AS event_date,
    v.vehicle_id,
    c.dpe_trigger,
    c.subtype,
    COUNT(DISTINCT c.offline_id) AS cnt,
    MIN(c.max_accel) AS mn,
    MAX(c.max_accel) AS mx,
    AVG(c.max_accel) AS av
  FROM db_wh.safety.production_json_dpe_candidates_wh c
  JOIN vehicles v ON v.identifier = c.identifier
  CROSS JOIN params p
  WHERE c.created_at::DATE BETWEEN p.d0 AND p.d1
    AND c.subtype IN ('hard_accel', 'hard_corner', 'hard_brake')
  GROUP BY 1, 2, 3, 4
),
mid_pivot AS (
  SELECT
    event_date,
    vehicle_id,
    MAX(IFF(dpe_trigger = 'dpe_candidate' AND subtype = 'hard_accel', cnt, NULL)) AS mid_vid_ha_cnt,
    MAX(IFF(dpe_trigger = 'dpe_candidate' AND subtype = 'hard_corner', cnt, NULL)) AS mid_vid_hc_cnt,
    MAX(IFF(dpe_trigger = 'dpe_candidate' AND subtype = 'hard_brake', cnt, NULL)) AS mid_vid_hb_cnt,
    MAX(IFF(dpe_trigger = 'dpe_candidate_incab' AND subtype = 'hard_accel', cnt, NULL)) AS mid_inc_ha_cnt,
    MAX(IFF(dpe_trigger = 'dpe_candidate_incab' AND subtype = 'hard_corner', cnt, NULL)) AS mid_inc_hc_cnt,
    MAX(IFF(dpe_trigger = 'dpe_candidate_incab' AND subtype = 'hard_brake', cnt, NULL)) AS mid_inc_hb_cnt
  FROM mid
  GROUP BY event_date, vehicle_id
),
fadb_th AS (
  SELECT
    d.created_at::DATE AS event_date,
    d.vehicle_id,
    d.type,
    LISTAGG(DISTINCT TO_VARCHAR(ROUND(d.veh_threshold, 3)), '/')
      WITHIN GROUP (ORDER BY TO_VARCHAR(ROUND(d.veh_threshold, 3))) AS veh_th_applied
  FROM db_wh.k2_prod_public.driver_performance_events d
  CROSS JOIN params p
  WHERE d.created_at::DATE BETWEEN p.d0 AND p.d1
    AND d.type IN ('hard_accel', 'hard_corner', 'hard_brake')
    AND d.vehicle_id IN (SELECT vehicle_id FROM vehicles)
  GROUP BY 1, 2, 3
),
fadb_th_pivot AS (
  SELECT
    event_date,
    vehicle_id,
    MAX(IFF(type = 'hard_accel', veh_th_applied, NULL)) AS veh_th_hard_accel,
    MAX(IFF(type = 'hard_brake', veh_th_applied, NULL)) AS veh_th_hard_brake,
    MAX(IFF(type = 'hard_corner', veh_th_applied, NULL)) AS veh_th_hard_corner
  FROM fadb_th
  GROUP BY event_date, vehicle_id
),
fadb_counts AS (
  SELECT
    d.created_at::DATE AS event_date,
    d.vehicle_id,
    COUNT(DISTINCT d.offline_id) AS fadb_total,
    COUNT(DISTINCT IFF(d.type = 'hard_accel', d.offline_id, NULL)) AS fadb_ha,
    COUNT(DISTINCT IFF(d.type = 'hard_corner', d.offline_id, NULL)) AS fadb_hc,
    COUNT(DISTINCT IFF(d.type = 'hard_brake', d.offline_id, NULL)) AS fadb_hb,
    COUNT(DISTINCT IFF(d.status = 1, d.offline_id, NULL)) AS fadb_status_1,
    COUNT(DISTINCT IFF(d.status = 0, d.offline_id, NULL)) AS fadb_status_0,
    COUNT(DISTINCT IFF(d.status = 0 AND NOT d.below_vehicle_threshold, d.offline_id, NULL)) AS fadb_dashboard_eligible,
    COUNT(DISTINCT IFF(d.status = 0 AND d.below_vehicle_threshold, d.offline_id, NULL)) AS fadb_status0_below_veh_th,
    MIN(d.acceleration) AS fadb_accel_min,
    MAX(d.acceleration) AS fadb_accel_max,
    AVG(d.acceleration) AS fadb_accel_avg
  FROM db_wh.k2_prod_public.driver_performance_events d
  CROSS JOIN params p
  WHERE d.created_at::DATE BETWEEN p.d0 AND p.d1
    AND d.type IN ('hard_accel', 'hard_corner', 'hard_brake')
    AND d.vehicle_id IN (SELECT vehicle_id FROM vehicles)
  GROUP BY 1, 2
)
SELECT
  s.event_date,
  s.vehicle_id,
  m.* EXCLUDE (event_date, vehicle_id),
  f.* EXCLUDE (event_date, vehicle_id),
  t.veh_th_hard_accel,
  t.veh_th_hard_brake,
  t.veh_th_hard_corner
FROM spine s
LEFT JOIN mid_pivot m ON m.event_date = s.event_date AND m.vehicle_id = s.vehicle_id
LEFT JOIN fadb_counts f ON f.event_date = s.event_date AND f.vehicle_id = s.vehicle_id
LEFT JOIN fadb_th_pivot t ON t.event_date = s.event_date AND t.vehicle_id = s.vehicle_id
ORDER BY s.event_date, s.vehicle_id;
```

*Note: If your Snowflake version does not support `EXCLUDE`, list columns explicitly.*

### A.2 `eld_configs` history for a device

```sql
SELECT id, eld_device_id, version, created_at, updated_at, config::STRING
FROM db_wh.k2_prod_public.eld_configs
WHERE eld_device_id = 1924590
ORDER BY version, created_at;
```

### A.3 Vehicle preferences (threshold-related keys)

```sql
SELECT id, company_id, preferences::STRING AS preferences_json, updated_at
FROM db_wh.k2_prod_public.vehicles
WHERE id = 3536780;
```

### A.4 VG5 observability — in-cab played by day

```sql
SELECT
  CAST(time AS DATE) AS event_date,
  subject,
  COUNT(*) AS n
FROM db_wh.vg5_observability.production_vg5_observability_data
WHERE deviceid = 'ADBV52FF180230'
  AND source = 'com.motive.alertservice.AlertServiceApplication'
  AND CAST(time AS DATE) BETWEEN '2026-03-26' AND '2026-03-30'
  AND subject IN ('Incab Alert Played', 'IncabAlertPlayed')
GROUP BY 1, 2
ORDER BY 1, 2;
```

### A.5 Mid-layer + FADB combined (simplified join)

```sql
SELECT
  d.created_at::DATE AS event_date,
  d.dpe_trigger,
  d.subtype,
  COUNT(DISTINCT d.offline_id) AS mid_cnt,
  ROUND(MIN(d.max_accel), 3) AS mid_min_g,
  ROUND(MAX(d.max_accel), 3) AS mid_max_g,
  ROUND(AVG(d.max_accel), 3) AS mid_avg_g
FROM db_wh.safety.production_json_dpe_candidates_wh d
JOIN db_wh.k2_prod_public.eld_devices e
  ON e.identifier = d.identifier AND e.company_id = 828130
WHERE d.created_at::DATE BETWEEN '2026-03-26' AND '2026-03-30'
  AND d.subtype IN ('hard_accel', 'hard_corner', 'hard_brake')
GROUP BY 1, 2, 3
ORDER BY 1, 2, 3;
```

---

## Appendix B — Code references (repo)

| Topic | Path |
|--------|------|
| IoT processor thresholds | `src/fleet/services/safety-iot-processor/app/domain/model/vehicle.go` |
| `VehThreshold` on protobuf | `src/fleet/services/safety-iot-processor/app/usecase/dpe_candidate_processor_usecase.go` |
| VG5 DPE build / mins | `src/safety/services/telematics/dpe-service/filter/dpe_builder.py` |
| DPE message schema | `src/proto/safety/services/telematics/dpe-service/dpe_service.proto` |
| Fleet UI filters `status = 0` | `src/fleet/services/safety/app/interface/persistence/postgresqlreplica/safety_events_repository.go` |

---

*Document generated for RCA distribution. Re-run queries for refreshed numbers; warehouse latency and clustering may affect runtime.*
