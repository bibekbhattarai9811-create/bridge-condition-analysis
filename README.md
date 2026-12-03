# Bridge Condition Analysis (National Bridge Inventory)

Can basic facts about a US bridge (when it was built, its size and its traffic) predict whether it is
in good condition?

## Data
The National Bridge Inventory, downloaded as a CSV from the National Transportation Atlas Database
(`NTAD_National_Bridge_Inventory_-6282134062105639862.csv`). The file is large and is not included here.

## Method
- Correlation checks: bridge length against daily traffic, and year built against the lowest condition rating.
- Logistic regression predicting "good" condition (`BRIDGE_CONDITION == "G"`) from year built, average
  daily traffic, length, deck width and truck share. Features are standardized. 25% of rows are held out,
  stratified by class.
- Linear regression predicting daily traffic from year built, lanes, roadway width and truck share.

## Results
| Question | Result |
|---|---|
| Bridge length vs. daily traffic | correlation 0.11 (weak) |
| Year built vs. lowest condition rating | correlation 0.44 (newer bridges tend to rate higher) |
| Good condition, logistic regression | 68% accuracy on 34,373 test bridges |
| Same test, always guessing "not good" | 52% accuracy |
| Daily traffic, linear regression | RMSE about 19,900 vehicles per day |

Precision and recall for "good" bridges were 0.67 and 0.65.

## Limitations
- 68% is a modest result. It is not accurate enough to decide which bridges to inspect.
- Material, climate and maintenance history are not used.
- The traffic model has a large error.
- Results describe associations, not causes.

## Run it
Open `bridge_condition_analysis.ipynb` in Jupyter or Google Colab, put the CSV in the working folder and
update the path in the first cell. Needs pandas, seaborn, matplotlib and scikit-learn.
