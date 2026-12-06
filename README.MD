# The Hidden Cost of Fun
### Steam Games, Player Engagement, and Reviews

## About the Project

This project looks at Steam games and player reviews. I wanted to explore whether spending more time in a game means that players are more likely to recommend it, and whether game price and genre have any relationship with player satisfaction.

I also looked at review texts to see which words and phrases appear most often in positive and negative reviews.

## Questions I Wanted to Answer

- Do players who spend more time in a game recommend it more often?
- Is game price related to positive reviews?
- Does playtime affect player recommendations differently across genres?
- What do players talk about in positive and negative reviews?

## Data Sources

I used two datasets from Kaggle:

- **Steam Store Games (Clean dataset)** by Nik Davis: [Kaggle link](https://www.kaggle.com/datasets/nikdavis/steam-store-games)
- **100 Million+ Steam Reviews** by kieranpoc: [Kaggle link](https://www.kaggle.com/datasets/kieranpoc/steam-reviews)

The datasets were combined using the `appid` column.

The CSV files are not included in this repository because of their size. To run the notebook, download both datasets from the links above and place the required files in the same folder as the notebook:

- `steam.csv`
- `weighted_score_above_08.csv`

## Tools Used

- Python
- Jupyter Notebook
- Pandas
- Matplotlib
- SciPy
- Scikit-learn

## What I Found

- Playtime at the moment of review did not show a statistically significant difference between positive and negative reviews.
- Game price had a very weak positive relationship with positive ratings.
- The relationship between playtime and recommendations varied across game genres.
- Positive and negative reviews contained different frequently used words and phrases.

## Project Files

- `Steam_Game_Analysis.ipynb` – the notebook with the full analysis.
- `README.md` – project description and instructions.

## Author

Viktor Toromanov

SoftUni Data Science Final Project
