# Hackathon on Water Scarcity 2025 - Baseline Model Repository

This repository offers a streamlined toolkit for training baseline models to predict river discharge and generating submission files for the [Hackathon Mines Paris 2025](https://www.kaggle.com/competitions/hackathon-mines-paris-2025). The baseline model forecasts water discharge at 52 evaluation stations using meteorological data, soil composition, hydrographic catchment characteristics, and other relevant features. You're encouraged to explore alternative modeling approaches or tailor models per station, provided your final submission conforms to the Codabench format.

## Installation

### Using Poetry

```bash
# Clone the repository
git clone https://github.com/mickael-hayne/data_challenge_mines2025.git
cd data_challenge_mines2025

# Install Poetry if needed
curl -sSL https://install.python-poetry.org | python3 -

# Install dependencies
poetry install
```

### Using requirements.txt

```bash
pip install -r requirements.txt
```

## Data

- **Download:**  
  Acquire the dataset from [Kaggle](https://www.kaggle.com/competitions/hackathon-mines-paris-2025).  
- **Setup:**  
  Place the "dataset" folder in the repository root.

## Notebook Workflow

0. **Preprocessing**  
   - `01 - Data Preprocessing.ipynb`  
   - `02 - Feature Engineering.ipynb`  

1. **Model Training & Submission**  
   - `03 - Modelisation.ipynb`  
   - `04 - Prediction Computation.ipynb`  

2. **Exploration & Analysis**  
   - `05 - Performance Comparison.ipynb`  
   - `06 - Single Model Optimisation.ipynb`  

![](https://i.ibb.co/MkgNX7fK/notebook-1.png)
![](https://i.ibb.co/xtZ5L2FM/notebook-2.png)
![](https://i.ibb.co/d4qgXr8z/notebook-3.png)
![](https://i.ibb.co/yBWSMHCz/notebook-4.png)
## Submission

After executing the notebooks, package your predictions and submit via [Kaggle](https://www.kaggle.com/competitions/hackathon-mines-paris-2025).

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
