# WiCount: ESP32-based Wi-Fi CSI People-Counting Dataset

WiCount is an ESP32-based Wi-Fi channel state information (CSI) dataset for
device-free people counting with four classes: 0, 1, 2, and 3 occupants.
It accompanies the manuscript *TF-GateNet: Gated Fusion of Amplitude and Phase
for Wi-Fi CSI Sensing*.

Repository: https://github.com/xiong2002-jane/WiCount
Data download: https://github.com/xiong2002-jane/WiCount/releases/download/v1.0/WiCount_v1.0.zip

## Contents

- `data/original/` — 579 raw TXT files from 194 acquisition sessions and three
  receivers (R1, R2, R3). Each file contains the packets received by one
  receiver from all three transmitters; the transmitter is identified by the
  `mac` field (`1a:...`, `2a:...`, `3a:...`).
- `data/split/` — 1,710 CSV files from 190 sessions (190 sessions x 3 receivers
  x 3 transmitters). Each file contains one receiver-transmitter pair; `mac`
  is shortened to `1a`, `2a`, or `3a`.
- `splits/` — recording-group IDs for training, validation, and test
  (390 / 83 / 85 groups; 70/15/15 split, seed 42).
  A group ID `c/s_tx` corresponds to the three files
  `data/split/P=c/R{1,2,3}_s_tx.csv`.
- `sample/` — one example TXT file and one example CSV file.
- `docs/FORMAT.md` — detailed file-format notes.

Class folders `P=0` ... `P=3` denote 0, 1, 2, and 3 occupants.

## File format

### Original TXT (`data/original/P=c/R{rx}_{session}.TXT`)

CSV with header `id,mac,local_timestamp,data`:

- `id`: packet index for this receiver;
- `mac`: transmitter tag (`1a:00:00:00:00:00`, `2a:...`, `3a:...`);
- `local_timestamp`: receiver local timestamp (integer ticks);
- `data`: quoted Python list of 128 integers = 64 complex I/Q pairs for the
  64 ESP32 subcarriers.

### Split CSV (`data/split/P=c/R{rx}_{session}_{tx}a.csv`)

CSV with header `id,mac,local_timestamp,data`:

- `mac`: transmitter tag `1a`, `2a`, or `3a`;
- `data`: quoted Python list of 52 complex values, e.g. `(-5+8j)`.

`data/split/` is obtained by splitting each original file by transmitter.
The preprocessing pipeline further removes invalid subcarriers (mean amplitude
below 1e-3), leaving 41 valid subcarriers in the paper's tensors.

## Relation between original and split

A file `data/split/P=c/R{rx}_{session}_{tx}a.csv` corresponds to the
packets with transmitter tag `{tx}a` in
`data/original/P=c/R{rx}_{session}.TXT`. The original folder contains
194 sessions, while the split folder contains 190 complete sessions
(3 receivers x 3 transmitters = 9 files per session). A few sessions in
`original/` are incomplete and are not present in `split/`.
A small number of files are header-only (no CSI rows): 3 in `original/` and
9 in `split/`.

## Preprocessing and evaluation protocol

- Sliding window: 120 packets, stride 50, minimum 80 packets.
- Amplitude: 3 receivers; Savitzky-Golay smoothing (window 5, order 3, fitted
  on the training split only); global z-score using training-split statistics;
  bilinear resize to 100 x 52.
- Phase: inter-antenna phase differences over 3 RX pairs (6 cos/sin channels);
  clip to [-1, 1], bilinear resize, renormalize each cos/sin pair onto the
  unit circle.
- After filtering: 558 recording groups (390/83/85) and 2,585 windows
  (1,795/394/396 for training/validation/test).
- Splits are made at the recording-group level; no window from one recording
  group crosses splits.

## License

Creative Commons Attribution 4.0 International (CC BY 4.0),
https://creativecommons.org/licenses/by/4.0/

## Citation

If you use this dataset, please cite:

Z. Xiong, Z. Liu, C. Ao, and Z. Yang, "TF-GateNet: Gated Fusion of Amplitude
and Phase for Wi-Fi CSI Sensing," 2026 (manuscript).

## Contact

Corresponding author: Zhiyong Yang (yangzhy@nchu.edu.cn), School of Software,
Nanchang Hangkong University.
