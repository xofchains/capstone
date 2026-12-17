# Chess Ratings and Opening Theory

I've loved chess since I was a child, and I recently got back into it. That made me ask how a player's rating connects to opening theory. This project uses 19,113 Lichess games to compare how long games stay in a known opening at different ratings and time controls.

## Analysis question

Do higher rated players follow opening theory longer, and does that change by time control?

## Data

- `data/raw/chess.csv`: [Chess Game Dataset (Lichess)](https://www.kaggle.com/datasets/datasnaek/chess) by Mitchell J on Kaggle. It has 20,058 games, or 19,113 after I removed duplicates.
- `data/raw/openings.csv`: [a list of named chess openings](https://huggingface.co/datasets/Lichess/chess-openings) from Lichess on Hugging Face. I only looked at it. I thought I needed two files to compare, but the games file already had the opening length.

More about the source, limits and ethics is in [data/README.md](data/README.md).

## Setup

I used Python 3.14. The data is already in this repo.

```
git clone https://github.com/xofchains/capstone.git
cd capstone
pip install -r requirements.txt
jupyter notebook notebooks/analysis.ipynb
```

Then click Kernel > Restart Kernel and Run All Cells. The charts save to `output/figures/`.

## Key findings

- Higher rated games stay in a known opening longer. The average goes from 3.36 half-moves under 1200 to 7.08 at 2100+. A half-move is one player's turn.
- The correlation is only about 0.30, so rating matters but it doesn't explain everything.
- Opening length goes up with rating in blitz, rapid and classical.
- The Sicilian Defense goes from 5.7% of games under 1200 to 20% at 2100+.

![Opening length by rating band and time control](output/figures/opening_by_band_tc.png)

## Limitations and future work

- Rapid has 16,617 games, compared to 2,060 blitz and 436 classical, so I trust rapid the most.
- There are no bullet games, and every game is from Lichess between 2013 and 2017.
- A long opening doesn't prove a player knows theory. It could be pattern recognition.
- More data would make this more accurate. Lichess shares its newer games, but there are millions of them and the files are huge, so it would take stronger software and a better computer.

## Author

Andrew Szeto, December 16, 2026

## AI credit

Claude Code (Claude Opus 5.5, medium effort) helped me with folder setup, git commands, picking the dataset, checking the data cleaning, the reusable function, the time control fix, chart formatting, the opening table code, testing the notebook, planning, and wording in the notebook and READMEs.
