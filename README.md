# cognex measurement analysis

pulls part measurements from a Cognex camera and turns them into 3-sigma tolerances. statistics with a hard hat.
made during my internship at Valeo.

it grabs the numbers, does mean / std / CV, works out ±3σ limits, and makes plots.

## files

- `cognex_script.py`: talks to the Cognex camera, saves `GOOD_parts.csv`
- `limits.py`: 3σ limits, saves `tolerance_limits.csv`
- `statistical_analysis.py`: the full thing, stats, CV, gaussian plots, saves `summary_statistics.csv`, `statistical_tolerances.csv` and one plot per feature in `plots/`
- `plot_std.py`: quick plot of the std of the blob features

## run

```bash
pip install pandas numpy matplotlib

python cognex_script.py          # camera needs to be on the network
python limits.py
python statistical_analysis.py
python plot_std.py
```

## good to know

- the camera's `IP` and `PORT` are at the top of `cognex_script.py`. change them if yours is different.
- it logs in as `admin` with no password. that's how the camera came. only run it on a network you trust.
- everything gets saved in the folder you run it from.
