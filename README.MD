# The Hidden Cost of Fun
### Steam Games, Player Engagement, and Reviews

## About the Project

This project explores the relationship between Steam game characteristics, player engagement, and user reviews.

It investigates whether spending more time in a game is associated with a higher likelihood of recommending it, whether game price is related to positive ratings, and whether these relationships differ across game genres.

The project also applies text analysis and topic modeling to identify recurring words, phrases, and themes in positive and negative reviews.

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

The original reviews dataset contains 498,094 records. Approximately 53.49% of the reviews were matched with the games dataset. The remaining unmatched reviews were retained for analyses that did not require game metadata, such as playtime comparisons and review text analysis.

The CSV files are not included in this repository. To run the notebook, download the datasets from the links above and place the required CSV files in the same folder as the notebook:

- `steam.csv`
- `weighted_score_above_08.csv`

## Methodology

The analysis includes:

- Data inspection, cleaning, validation, and merging.
- Descriptive statistics and playtime comparisons.
- Mann–Whitney U test to compare playtime distributions between positive and negative reviews.
- Spearman rank correlation to examine the association between game price and positive rating percentage.
- Correlation heatmap to explore relationships between numerical game characteristics.
- Genre-level comparisons across ten game genres.
- Review text preprocessing, word frequency analysis, and bigram analysis.
- Latent Dirichlet Allocation (LDA) topic modeling using a shared model trained on a balanced sample of positive and negative reviews.

## Key Findings

- The Mann–Whitney U test identified a statistically significant difference between positive and negative review playtime distributions (p < 0.001). Median playtime was 10.48 hours for positive reviews and 6.83 hours for negative reviews.
- Game price showed a very weak positive association with positive rating percentage (Spearman correlation = 0.1220, p < 0.001).
- Playtime patterns varied across the ten analyzed genres. Positive reviews had higher median playtime in some genres, while negative reviews had higher median playtime in others.
- The text analysis covered 193,166 English reviews, identifying different frequently used words and phrases in positive and negative feedback.
- LDA topic modeling identified five recurring topics. Discussions involving players, money, and content represented a larger average topic share in negative reviews than in positive reviews.

These findings describe associations and recurring patterns, not causal relationships.

## Limitations

- Only 53.49% of the original reviews could be matched to the games dataset using `appid`.
- Positive reviews are considerably more common than negative reviews.
- Playtime distributions are highly right-skewed and contain extreme values.
- Games can belong to multiple genres, so a review may be represented in more than one genre group.
- LDA results depend on text preprocessing, sample selection, and the chosen number of topics. The topics are exploratory and require cautious interpretation.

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
- VS Code

## Project Structure

- `Steam_Game_Analysis.ipynb` – the notebook containing the full analysis.
- `README.md` – project description and instructions.
- `.gitignore` – excludes local dataset files from version control.

## References

The full list of datasets and technical documentation is available in the References section of the Jupyter notebook.

## Author

Viktor Toromanov

SoftUni Data Science Final Project