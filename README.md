# Beat the Heat

Interactive presentation for a Big Data and Cloud Computing final project:
**where and when do Danger-level heat-index days (42 °C or more) occur across Southeast Asia, and can they be predicted one day ahead?**

View it at <https://betharna.github.io/beat-the-heat/>.

## What is inside

- `index.html`: the presentation, one self-contained file (fonts built in, no external libraries), so it also works offline.
- `galaxy.html`, `sunrise.html` and `navy.html`: earlier styles of the same deck.
- `DECK.md`: the design brief (titles, signature element, palette, bans).
- `classic.html`: the first light-theme version with hover and click interactions.
- `assets/`: the station map and the two required screenshots (S3 listing with the user name redacted, EMR Instances tab).

## How to present

| Key | Action |
|---|---|
| Right, Space, Page Down | Next slide |
| Left, Page Up | Previous slide |
| O | Slide index; click any slide (backups B1 to B5 at the end) to jump |
| N | Speaker notes under the slide |
| P | Presenter window with notes, timer and next slide, kept in sync with the main window |
| F | Full screen |
| ? | Key help |

Everything plays with the Next key or a clicker: each press runs the next build or flies the camera to the next slide.
Nothing needs hovering or clicking. To make a PDF backup, open the page in Chrome and print to PDF (each slide prints on
its own page).

## Data

NOAA Integrated Surface Database (ISD), 2023 and 2024, read from the AWS Registry of Open Data
(`s3://noaa-global-hourly-pds/`): 26,779 files, 96.9 GiB, processed with Apache Spark on Amazon EMR. All numbers in the
slides come from the project's result tables.
