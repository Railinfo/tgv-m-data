# TGV real-time archive

An archive of the real-time updates SNCF publishes for every **TGV INOUI** and **OUIGO**
trip in France: predicted times at every stop, delays, skipped stops, cancellations, and
the delay causes SNCF gives in its disruption messages. Collected every 15 minutes since
13 December 2026 and kept as one final record per trip.

*Archive des mises à jour en temps réel publiées par SNCF pour chaque TGV INOUI et OUIGO :
horaires prévus à chaque arrêt, retards, arrêts supprimés, suppressions et causes indiquées
par SNCF. Collecte toutes les 15 minutes depuis le 13 décembre 2026, un enregistrement final
par trajet.*

## Source and licence

- **Source:** SNCF, « Réseau SNCF TGV, Intercités et TER », published on the French national
  access point [transport.data.gouv.fr](https://transport.data.gouv.fr/datasets/horaires-sncf)
  (GTFS-RT trip updates and SIRI Lite situation exchange).
- **Licence:** this database is made available under the
  [Open Database License (ODbL) 1.0](LICENSE). It uses the latest versions of the datasets
  published by SNCF under the ODbL. Any public use must credit SNCF and this archive, and
  any database adapted from it must be shared under the same licence.

These are the predictions SNCF published, as published: the last one for each stop, not an
independently confirmed arrival time. Nothing here is checked or corrected by us.

## Contents

### `trips/<year>/<date>.jsonl.gz` (branch `main`)

One file per service day, gzipped [JSON Lines](https://jsonlines.org/), one line per trip
(train number + service date), sorted by train number. Written each night for the day before.

| Field | Meaning |
|---|---|
| `train_number`, `service_date` | Train number and service date (`YYYY-MM-DD`, Europe/Paris) |
| `operator` | `TGV INOUI` or `OUIGO` |
| `origin`, `terminus` | UIC codes of the trip's first and last stop, from SNCF's trip id |
| `trip_id` | SNCF's GTFS trip id, as last published |
| `status` | Last trip status: `SCHEDULED`, `CANCELED`, … |
| `first_seen`, `last_seen`, `snapshots` | First and last feed timestamp naming the trip, and how many snapshots did |
| `stops[]` | Every stop SNCF published for the trip, in order: `uic`, `stop_id`, `status` (`SCHEDULED`, `SKIPPED`, …), `arrival` and `departure` as `{scheduled, time, delay}` (epoch seconds; `scheduled` = `time` − `delay`), and `last_seen`, the last snapshot listing the stop |
| `situations[]` | SNCF disruption messages naming the train and valid that day: `id`, `severity`, `validity`, `summary`, `description`, `cause` (the « Cause : … » text, when given), `first_seen`, `last_seen` |

A running train drops passed stops from the feed, so each stop keeps the last values SNCF
published for it. Stations can be named with SNCF's open-data GTFS `stops.txt` (the last 8
digits of `stop_id` are the UIC code).

### `raw/<date>/<feed timestamp>.json.gz` (branch `raw`)

The snapshots themselves, as collected, for the last 14 days only: the branch is rewritten
each night once those days are compacted.

## Collection

GitHub Actions in this repository fetch the feeds every 15 minutes and compact each finished
day at night. The collection code itself is not published.
