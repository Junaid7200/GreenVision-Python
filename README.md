# GreenVision Python and ML Course Work

My work from the GreenVision Python and machine learning course (batch 1): a set of solved Python practice problems and the final assessment, a problem set on machine learning basics with a focus on k-nearest neighbors.

## What is inside

| File | What it is |
| --- | --- |
| `Hundred python problems solution/100-python-problems-solved.ipynb` | Solutions to the course's Python practice problems, up to question 87: input handling, conditionals, loops, pattern printing, strings, lists and small functions. The question sheets are in `images/`. |
| `Final_exam_.ipynb` | Final assessment (Problem Set 1), 22 exercises. Short written answers on ML applications, evaluation metrics, unsupervised tasks and how k-NN behaves; NumPy and Pandas exercises; k-NN with scikit-learn (decision regions for k = 1, 3, 5, 7, 9, a train/validation split and a sweep over k = 1 to 14); and speed comparisons of distance calculations and of `sorted` vs `heapq.nsmallest` with `%timeit`. |
| `Final_exam_.html`, `Final_exam_.pdf` | Exported copies of the final assessment. |
| `train_data.txt`, `test_data.txt` | The two-feature, two-class dataset used in the k-NN exercises. |
| `final assement of green vision batch 1.PNG` | The assessment sheet. |

## Results noted in the notebook

- Using `numpy.linalg.norm` for Euclidean distance was the fastest option measured (about 1.75 microseconds, against about 19.3 microseconds for the plain Python version).
- Selecting the 3 smallest of 10,000 values with `heapq.nsmallest` took about 398 microseconds, against about 2.38 milliseconds with `sorted`.

## Tech

Python, NumPy, Pandas, Matplotlib, scikit-learn, mlxtend, Jupyter.

## How to run

```bash
pip install numpy pandas matplotlib scikit-learn mlxtend watermark notebook
jupyter notebook Final_exam_.ipynb
```

Run the notebook from the repo root so it can find `train_data.txt` and `test_data.txt`.
