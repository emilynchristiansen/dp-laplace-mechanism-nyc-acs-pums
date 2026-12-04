## What this is

This project applies the Laplace mechanism, a differential privacy algorithm, to ACS PUMS data. I used 2024 1-year data from the 55 PUMAs (Public Use Microdata Areas) that make up New York City. PUMAs are geographic areas defined by the U.S. Census Bureau. The Census Bureau conducts the American Community Survey (ACS) annually, measuring more variables, more frequently, than in the 10-year census. The 1-year PUMS file contains records for about 1% of the population, and uses weighting to make estimates for the total individuals and households in that population.

Among the variables measured is tenure, whether the people living in a housing unit own or rent it, recorded as: "Owned with mortgage or loan (include home equity loans)," "Owned free and clear," "Rented," and "Occupied without payment of rent." Tenure is measured at the household level, so the counts in this project are household counts.

The Census Bureau needs to protect the data of its survey respondents. They use different methods to ensure privacy across different datasets and releases. For the 2020 national 10-year Census, differential privacy (DP) was applied. Conversely, the Census Bureau does not currently use DP for the PUMS, which I discuss in the write up. That being said, the NYC PUMAs taken together make a large enough dataset that the noise added by DP doesn't overwhelm the true counts.

I used the Laplace mechanism on tenure, broken down by borough. I first generated a histogram showing the true distribution of tenure in each borough, using raw sample household counts. Each household falls into exactly one borough × tenure bar, so the sensitivity is 1. I created additional histograms with different amounts of noise, which is what the Laplace mechanism generates. The Laplace mechanism adds noise to true counts, so that the true values are not revealed. As you add more noise (i.e., use a smaller epsilon), a single data point will affect the output less, making it more private. At the same time, adding more noise (and in turn more privacy) can reduce the accuracy of the private output. I experimented with different epsilons to discover how much different epsilons distorted the data. I also compared the raw noisy counts to a clipped version, in which negative noisy counts were set to 0.

I used [IBM's diffprivlib](https://github.com/IBM/differential-privacy-library) to apply the Laplace mechanism.

## What this found

I used several different epsilons: 0.01, 0.05, 0.1, 0.5, 1, 2.47, 10, and 17.14. I wanted to use epsilons both below, at, and above 1, since 1 is a common default. I used 2.47 because the 2020 U.S. Census used this as the total epsilon for all housing unit tables in the redistricting data. 17.14 is the total budget for the persons file in that same release. The Census split these budgets across many tables, while I applied each epsilon to a single histogram, so my results are not directly comparable to the Census's.

The outputs at most of the epsilons looked very similar to the true output. Only at the epsilon of 0.01 did I start to see noticeable distortion, and this was most prominent in categories with fewer total counts. Presumably, it is these types of groups that the Census Bureau wants to figure out how to protect before implementing DP for the PUMS, which they are still researching, though they have said DP may not be the approach they end up using.

## How to replicate

**Data:** U.S. Census Bureau, 2024 American Community Survey 1-year PUMS (household file). I filtered the household file to New York City's 55 PUMAs and added a borough column based on each household's PUMA, saved as `pums_tenure_nyc.csv` (one row per household, with columns `borough` and `TEN`). The raw PUMS data is not included in this repo; it can be downloaded from the [Census Bureau's PUMS page](https://www.census.gov/programs-surveys/acs/microdata.html).

**Requirements:** Python with pandas, numpy, matplotlib, diffprivlib, plotly, and Pillow. The first cell installs diffprivlib (with scikit-learn < 1.6 for compatibility).

**Steps:**
1. Put `pums_tenure_nyc.csv` in the same folder as the notebook (or upload it, if using Google Colab).
2. Open `DP_Laplace_Histograms.ipynb` and run all cells from top to bottom. Later cells depend on variables created in earlier ones.

**Outputs:**
- `true_histogram.png`: true household counts by borough and tenure
- `noisy_eps*.png`: noisy histograms at ε = 0.01, 0.1, 1, 2.47, and 10
- `true_vs_noisy_2eps.png` and `true_vs_noisy_counts.csv` / `_table.png`: true vs. noisy counts at ε = 0.01 and 2.47
- `error_table.png`: average relative error by tenure and ε, over 100 noisy draws
- `dp_histogram_animation.html`: interactive animation of the bars as ε changes
- `histogram_crossfade.gif`: animated crossfade between histograms
- error_vs_epsilon.png: average relative error by ε, raw vs. clipped

Noise draws use fixed random seeds, so results are reproducible.
