# Party-Level-Determinants-of-Electoral-Coalition-Entry
# Replication materials

**Paper:** Party-Level Determinants of Electoral Coalition Entry: A Multinomial Logit Analysis of Philippine Political Parties
**Author:** Arjan Aguirre

## What is here

| File | Purpose |
|---|---|
| `coalition_replication.Rmd` | Reproduces every table, figure, and number in the paper |
| `data/Party-election_PH_Dataset_updated.xlsx` | Party-election dataset (349 rows; the paper uses the 172 presidential-election rows) |
| `data/presidential_survey_C_values.csv` | Candidate-viability (C) values for the ten coalition anchors (supplementary analysis) |
| `data/Aguirre_SurveyDataset.xlsx` | Original presidential survey dataset (source of the C values) |
| `paper/MLE_Final_Paper.tex` | LaTeX source of the paper |
| `figures/` | Created when the .Rmd is run |

## How to run

1. Install R (4.1 or later) and RStudio.
2. Install the packages:
   ```r
   install.packages(c("readxl", "dplyr", "stringr", "ggplot2", "nnet", "MASS", "rmarkdown"))
   ```
3. Open `coalition_replication.Rmd` in RStudio with the replication folder as the working directory, then click **Knit** (or run `rmarkdown::render("coalition_replication.Rmd")`).
4. The knitted HTML shows the output; figures are saved to `figures/`. The random seed is fixed (`set.seed(1234)`), so simulated intervals are reproducible.

## Estimation approach

The multinomial logit log-likelihood and its gradient are written by hand and maximized with `optim()` (BFGS); standard errors come from the inverse Hessian, with a party-clustered sandwich version. `nnet::multinom()` is used only to validate the hand-coded estimator on Model 3. Models 4 and 5 show perfect separation (anchor vote share is zero for every independent party and positive for every coalition entrant), so they are estimated by penalized likelihood with a normal penalty (scale 1.5 for intercepts and anchor variables, 1 for other party-level variables, 0.5 for ideological distance).

## Data dictionary: `Party-election_PH_Dataset_updated.xlsx`

| Variable | Description |
|---|---|
| `party_name` | Party name (cleaned to a party ID in the code for clustering) |
| `election_year` | Election year |
| `pres_cycle` | 1 = presidential-election year, 0 = midterm (the paper uses `pres_cycle == 1`) |
| `pres_part` | Presidential/VP participation: 0 none, 1 presidential candidate only, 2 VP only, 3 both |
| `senate_part`, `house_part` | 1 if the party fields candidates in the Senate / House |
| `coalition` | Outcome: 0 independent, 1 incumbent coalition, 2 challenger coalition |
| `coalition_lag` | Coalition status at the previous election (0, 1, 2) |
| `seatshare_lag`, `votes_lag` | Lagged House seat share and vote share (percent) |
| `party_ideology`, `ruling_ideology`, `ideo_distance` | Party and incumbent ideology (five-point scale) and their absolute difference |
| `coalition_anchor_party` | Anchor party of the party's coalition (blank for independents) |
| `coalition_anchor_seatshare`, `coalition_anchor_votes` | Anchor party's lagged seat share and vote share (blank for independents; set to zero before standardizing) |

Anchor variables are structurally missing for independent parties, which have no coalition and therefore no anchor.

## Sources

Electoral data: Commission on Elections (COMELEC) records and the Constituency-Level Elections Archive (CLEA). Presidential preference surveys: Social Weather Stations (1997, 1998, 2003, 2004) and Pulse Asia Research (2009, 2015, 2021, 2022). Check the terms of use of each source before redistributing derived data.

## Checking your run

Compare the knitted output with the paper: the model-comparison table (Table 3), the Model 3 and Model 4 coefficient tables (Tables 4 and 5), the predicted probabilities (Table 6), and the hand-coded versus `nnet::multinom()` check in section 4 of the .Rmd.

