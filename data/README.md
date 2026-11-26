# data/

DREAMT is not included in this repository. It is a restricted-access PhysioNet
dataset: each person needs their own credentialed PhysioNet account and must sign
the dataset's data use agreement at <https://physionet.org/content/dreamt/2.1.0/>.

Download only the files this project uses (about 13 GB) with PhysioNet's Python
package, from the repository root:

```bash
pip install physionet
physionet login
physionet download dreamt --version 2.1.0 --output data/dreamt \
    --include "participant_info.csv" --include "data_64Hz/*"
physionet verify data/dreamt/dreamt-2.1.0 \
    --include "participant_info.csv" --include "data_64Hz/*"
```

That gives:

```
data/dreamt/dreamt-2.1.0/participant_info.csv
data/dreamt/dreamt-2.1.0/data_64Hz/S002_whole_df.csv
...
```

Pass `data/dreamt/dreamt-2.1.0` as `--root` to the example script. Everything in
this folder except this README is git-ignored.
