# Data

## Source
`raw/chess.csv`: "Chess Game Dataset (Lichess)" by Mitchell J on Kaggle
https://www.kaggle.com/datasets/datasnaek/chess
It holds 20,058 games played on lichess.org, collected through the Lichess API.

Downloaded: December 6, 2026

`raw/openings.csv`: list of named chess openings from Lichess on Hugging Face
https://huggingface.co/datasets/Lichess/chess-openings
I only looked at this file. My results all come from `chess.csv`.

## Limits
- 945 duplicate game IDs. 429 rows are exact copies. In the other 516 only `start_time`/`end_time` differ: one copy has the exact millisecond time and the other is rounded.
- `start_time` and `end_time` are Unix milliseconds, not dates, and many are rounded.
- `time_increment` is text like `10+0` (minutes + seconds per move).
- It's only Lichess games from about 2013–2017, so it doesn't stand for all chess players.

## Ethics
`white_id` and `black_id` are real Lichess usernames. I only use them to count games and never to single out a player.

Consent: Lichess covers this in its terms of service, which players agree to when they sign up, but they may not realize their games can end up in a Kaggle dataset.

Who is missing: chess.com and over-the-board players are not in this data. There is also no age, gender or country, so I can't tell which groups are undercounted.
