# Data

The data sets are not part of this repository. Both are provided by iTrust, Centre for Research
in Cyber Security, Singapore University of Technology and Design, on request
(https://www.sutd.edu.sg/itrust/itrust-labs/datasets/, "Request dataset").

## SWaT (Secure Water Treatment), December 2015 release

Two Excel files: the normal recording (495,000 one-second records are used after the label
filter) and the attack recording (449,919 one-second records, 36 attacks evaluated). Put both
files in `code/`, under these names:

- `SWaT_Dataset_Normal_v1.xlsx`
- `SWaT_Dataset_Attack_v0.xlsx`

Facts about these files that the scripts check and the article reports (Section 3.2):

- Actuators are recorded as 2 = on / open, 1 = off / closed, 0 = valve in transit.
- The attack recording has 449,919 records over 450,000 s: 81 s are missing on 31 December
  between attacks 30 and 31.
- No cell is blank in any column that either layer reads.
- 771 seconds labelled "Attack" lie outside the 36 listed attack windows.

## WADI (Water Distribution), release A2 (19 November 2019)

Two CSV files, in `code/`:

- `WADI_14days_new.csv` (784,571 one-second records of normal operation)
- `WADI_attackdataLABLE.csv` (172,801 records; 15 attacks in 14 labelled windows; the file ends
  with two empty rows)

## Checking that you have the same files

SHA-256 of the files used for the article:

| File | Size (MB) | SHA-256 |
|---|---|---|
| `SWaT_Dataset_Normal_v1.xlsx` | 124.5 | `fb7bb0a9c10f86ad29d8f2ae4fd09284e7db70c76350f5b2afcca58d9ace6c49` |
| `SWaT_Dataset_Attack_v0.xlsx` | 110.6 | `6cc72c24425453879bac1565cae4c6f35ad585a578510ab2a27b325d1bac2e8d` |
| `WADI_14days_new.csv` | 470.9 | `80098fee5baf0a3994bf7add7c7631c254e4ef361a8e7d73387a3461dc356c0d` |
| `WADI_attackdataLABLE.csv` | 104.2 | `7c5877b21b8a5b4904e9feb00b1ef184932a6b8b12b3c46ee7d08ec2d3094aa2` |

A file saved again by a spreadsheet program has another checksum even if its content is the
same, so the scripts also check the content:

`paper1_sanity_checks.py`, `paper1_dose_response.py` and `paper1_reference_poison.py` print
"these are the files of the paper" when the row counts and the attack windows agree with those
of the article, and skip the comparisons with the article otherwise.
