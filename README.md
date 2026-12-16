# Tech Core

**Learn • Build • Explore**

## Student Marks Prediction Using Simple Linear Regression

![Python](https://img.shields.io/badge/Python-3.14-008CA3?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-172026?logo=jupyter&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-Regression-008CA3)
[![MIT](https://img.shields.io/badge/License-MIT-172026)](LICENSE)

Build your first machine learning model with Tech Core. Give it study hours and let it
estimate an exam score. No previous machine learning knowledge is needed.

**[Start with the notebook](student_marks_prediction.ipynb)** — it has 26 short sections
with explanations, code, and saved results. You can read it on GitHub without installing anything.

## What you will learn

- Open and check a small dataset.
- Draw a graph of study hours and marks.
- Train a simple model and make predictions.
- Check how close the predictions are to real scores.

![Study hours and marks with the learned regression line.](assets/regression_line.png)

## Run it on your computer

### 1. Install the tools

- [Python 3.14](https://www.python.org/downloads/).
- [VS Code](https://code.visualstudio.com/).
- Microsoft's **Python** and **Jupyter** extensions, from the Extensions tab in VS Code.

We use Python's built-in virtual environment. **No Anaconda or Conda is needed.**

### 2. Open the project

On the published GitHub repository, choose **Code → Download ZIP**, then extract it.
In VS Code, choose **File → Open Folder** and select the extracted project folder.
Open **Terminal → New Terminal** for the commands below.

If you prefer Git, the intended clone command after publication is:

```bash
git clone https://github.com/TechCoreLK/student-marks-prediction.git
cd student-marks-prediction
```

### 3. Set up Python

A virtual environment is a folder that holds this project's Python packages.
Copy the commands for your operating system, one line at a time.

**Windows — PowerShell**

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

If activation is blocked, use `.\.venv\Scripts\python.exe -m pip install -r requirements.txt`.
If `py` is missing, use `python -m venv .venv` after checking that `python --version` is 3.14.

**Linux or macOS — Terminal**

```bash
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

If Python 3.14 is named `python3` on your computer, use that in the first line.
On Linux, install the matching Python venv package if Python reports it is missing.
On macOS, reopen the terminal after installing Python from python.org.

### 4. Run the notebook

1. Open `student_marks_prediction.ipynb` in VS Code.
2. Click **Select Kernel** at the top right. Choose **Python Environments → .venv**
   (you may first need to click **Select Another Kernel**).
3. Press **Shift+Enter** to run one cell and move forward. Read and run from top to bottom.
4. In Section 23, change `custom_hours = 6.0` to try another number.

To start over, restart the kernel and choose **Run All**. Save the notebook to keep its outputs.

<details>
<summary>If something does not work</summary>

- **Missing library:** select `.venv` as the kernel and install `requirements.txt` there.
- **Kernel not listed:** use **Python: Select Interpreter** in the Command Palette.
  Select `.venv\Scripts\python.exe` on Windows or `.venv/bin/python` elsewhere, then choose it as the kernel.
- **NameError:** a previous cell may have been skipped. Restart and run all cells.
- **Download failed:** follow the dataset instructions below.

</details>

## Dataset

The data comes from [AdiPersonalWorks/Random](https://github.com/AdiPersonalWorks/Random).
It has **25 rows** and two columns: **Hours** (study hours) and **Scores** (exam marks).
We treat scores as marks out of 100. The source does not explain who collected the data,
which students it describes, or how study hours were measured.

The source had no license or redistribution statement when checked on 2026-12-16;
the [GitHub API](https://api.github.com/repos/AdiPersonalWorks/Random) reported `license: null`.
Permission is unclear, so the CSV is **downloaded locally and ignored by Git**.
The project's MIT license does not cover the dataset.

Section 08 downloads a fixed source version the first time you run it. Later runs use
your local copy. If the download fails, create a `dataset` folder and save
[this CSV](https://raw.githubusercontent.com/AdiPersonalWorks/Random/ec5181bd4719e7591d84b7d6843a967a556c04ac/student_scores%20-%20student_scores.csv)
as `dataset/student_scores.csv`.
[Original source link](https://raw.githubusercontent.com/AdiPersonalWorks/Random/master/student_scores%20-%20student_scores.csv).

## The idea

Linear regression learns a straight line:

$$\hat{y} = mx + c$$

- $x$: study hours.
- $\hat{y}$: predicted score.
- $m$: slope, or how much the line rises for one extra hour.
- $c$: intercept, or the line's value at zero hours.

Our model's equation, rounded for display, is:

$$\text{predicted score} \approx 9.68 \times \text{hours} + 2.83$$

Training finds these numbers from examples. Predictions use their full, unrounded values.

## Results

We train on **20 rows** and test on **5 different rows**: an **80/20 split**.
`random_state=42` keeps that split the same each time.

| Metric | Result | Meaning |
| --- | --- | --- |
| MAE | 3.9208 | Average error in marks |
| MSE | 18.9432 | Average squared error |
| RMSE | 4.3524 | Square root of MSE, in marks |
| R² | 0.9678 | Fit compared with using the test-score mean |

**R² is not an accuracy percentage.** It compares squared errors, not the number of
correct answers. A value of 1 is perfect, 0 matches the mean-based reference, and it
can be negative. Here, 0.9678 does not mean “96.78% accurate.”

| Study hours | Predicted marks |
| --- | --- |
| 2 | 22.19 |
| 4 | 41.56 |
| 6 | 60.92 |
| 8 | 80.28 |

**Study hours alone cannot determine exam marks.** Sleep, prior knowledge, teaching,
and study methods also matter. These are estimates from a tiny dataset, not guarantees.
The model can predict outside 0–100. Use it for learning, not grading students.

## Files

```text
student-marks-prediction/
├── assets/
│   ├── study_hours_scatter.png
│   └── regression_line.png
├── dataset/
│   └── student_scores.csv       # Downloaded locally
├── student_marks_prediction.ipynb
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

The notebook creates the dataset folder and saves both graphs at 300 dpi.
`.venv/` and the CSV stay on your computer and are ignored by Git.

## Try it yourself

- Predict marks for 4 or 8 hours.
- Calculate a prediction by hand using the equation.
- Change a graph's title or color.
- Try 12 hours and read the warning.

To contribute, fork the repository and open a pull request with your improvement.
Run all notebook cells before submitting, keep the graphs and results up to date,
and preserve the dataset attribution.

## Stay connected

[GitHub](https://github.com/TechCoreLK) ·
[Instagram](https://www.instagram.com/techcorelk/) ·
[Email](mailto:techcorelk@gmail.com)

Original project code and explanations use the [MIT License](LICENSE).
Tested with Python 3.14.0 on Windows; Linux/macOS instructions have not been tested here.

Explore, experiment, and **star the repository** if you found it useful.

**Tech Core — Learn • Build • Explore**
