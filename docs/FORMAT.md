# WiCount file format

## TXT (original)

One file per receiver and session. Example: `P=0/R1_10.TXT`.

```
id,mac,local_timestamp,data
1,1a:00:00:00:00:00,1607457,"[0,0,-5,7,-5,8,...]"
```

- `id`: packet index.
- `mac`: transmitter tag, one of `1a:...`, `2a:...`, `3a:...`.
- `local_timestamp`: receiver local clock value (integer).
- `data`: quoted list of 128 integers (64 I/Q pairs).

## CSV (split)

One file per receiver-transmitter pair and session.
Example: `P=0/R1_10_1a.csv`.

```
id,mac,local_timestamp,data
1,1a,1607457,"[(-5+8j),(-4+8j),...]"
```

- `mac`: `1a`, `2a`, or `3a`.
- `data`: quoted list of 52 Python complex numbers.

## Group IDs

A recording group ID in `splits/*.txt` is `c/s_tx`, where `c` is the class
(0-3), `s` is the session number, and `tx` is the transmitter (1, 2, or 3).
It maps to `data/split/P=c/R1_s_txa.csv`, `R2_s_txa.csv`, and `R3_s_txa.csv`.
