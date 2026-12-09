# The Hidden Cost of Fun
### Steam Games, Player Engagement, and Reviews

## About the Project

This project explores Steam games and player reviews. It investigates whether spending more time in a game is associated with a higher likelihood of recommending it, and whether game price and genre are related to player satisfaction.

It also examines review text to identify frequently used words and phrases in positive and negative reviews.

## Research Questions

- Do players who spend more time in a game recommend it more often?
- Is game price related to positive reviews?
- Does the relationship between playtime and recommendations vary across game genres?
- What themes appear in positive and negative reviews?

## Data Sources

This project uses two independent datasets from Kaggle:

- **Steam Store Games (Clean dataset)** by Nik Davis: [Kaggle link](https://www.kaggle.com/datasets/nikdavis/steam-store-games)
- **100 Million+ Steam Reviews** by kieranpoc: [Kaggle link](https://www.kaggle.com/datasets/kieranpoc/steam-reviews)

The datasets were combined using the `appid` column.

The CSV files are not included in this repository. To run the notebook, download the datasets from the links above and place the required CSV files in the same folder as the notebook:

- `steam.csv`
- `weighted_score_above_08.csv`

## How to Run

1. Clone or download this repository.
2. Download the two datasets from the Kaggle links above.
3. Place both CSV files in the project folder, alongside the notebook.
4. Open `Steam_Game_Analysis.ipynb` in Jupyter Notebook or VS Code.
5. Run the notebook cells in order.

Required Python libraries:

- pandas
- matplotlib
- scipy
- scikit-learn

## Tools Used

- Python
- Jupyter Notebook
- Pandas
- Matplotlib
- SciPy
- Scikit-learn

## Key Findings

- Playtime at the moment of review did not show a statistically significant difference between positive and negative reviews (Mann–Whitney U test, p = 0.1079).
- Game price showed a very weak positive association with positive ratings (Spearman correlation = 0.1220, p < 0.001).
- The relationship between playtime and recommendations varied across game genres.
- Positive and negative reviews contained different frequently used words and phrases.

## Project Structure

- `Steam_Game_Analysis.ipynb` – the notebook containing the full analysis.
- `README.md` – project description and instructions.
- `.gitignore` – excludes local dataset files from version control.

## Author

Viktor Toromanov

SoftUni Data Science Final Project