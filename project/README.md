# Compress a photo with SVD

You build a notebook that finds a photo's strongest pieces by hand and holds them against NumPy's SVD, keeps the photo in a share of its numbers and measures what was lost, and does the same to a colour photo of your own. This is the project of *Linear Algebra for AI* on [faydenai.com](https://faydenai.com/learn/linear-algebra/la-project).

It takes about 2.5 hours. You need: your own computer, with uv, or Colab, which needs a Google account; a photo of your own, as a JPEG or a PNG.

## How to do it

Work in `starter/`, one notebook a part, from the top. A cell under **Your turn** is yours to finish, and the cell after it checks your work. `solution/` is the finished project: read it when you are stuck, or afterwards, to compare.

On your own computer, these lines open the starter in Jupyter; Colab, from each part's link below, is the other way in.

```bash
git clone https://github.com/FaydenAI/learn-linear-algebra.git
cd learn-linear-algebra/project/starter
uvx --from jupyterlab --with numpy --with matplotlib --with scikit-learn jupyter-lab
```

| Part | What you build | Open |
|---|---|---|
| 1. The photo as numbers | A colour photo is a grid of pixels, and each pixel is three lights: red, green and blue. Here you turn it into one matrix of greys, the matrix the rest of the project works on. | [notebook](starter/01-the-photo-as-numbers.ipynb) · [in Colab](https://colab.research.google.com/github/FaydenAI/learn-linear-algebra/blob/main/project/starter/01-the-photo-as-numbers.ipynb) |
| 2. The strongest piece, by hand | The lesson on eigenvectors showed how a computer finds the strongest line: move any arrow again and again, and see where it points. Here you do that to the grey photo, and find its strongest piece without NumPy's SVD. Then you hold your answer against NumPy's. | [notebook](starter/02-the-strongest-piece-by-hand.ipynb) · [in Colab](https://colab.research.google.com/github/FaydenAI/learn-linear-algebra/blob/main/project/starter/02-the-strongest-piece-by-hand.ipynb) |
| 3. Keep the strongest, and measure the gap | Now NumPy's SVD does the splitting. You keep the strongest pieces, count what they cost and measure how far the result is from the photo. Then you find out why a photo can be kept in so few numbers, when the same greys in random places cannot. | [notebook](starter/03-keep-the-strongest-and-measure-the-gap.ipynb) · [in Colab](https://colab.research.google.com/github/FaydenAI/learn-linear-algebra/blob/main/project/starter/03-keep-the-strongest-and-measure-the-gap.ipynb) |
| 4. Your own photo, in colour | A colour photo is three matrices, one for each light. Keep each one's strongest pieces, put the three back together, and you have the photo in a share of its numbers. You try it on the course's photo first, then on one of your own. | [notebook](starter/04-your-own-photo-in-colour.ipynb) · [in Colab](https://colab.research.google.com/github/FaydenAI/learn-linear-algebra/blob/main/project/starter/04-your-own-photo-in-colour.ipynb) |

Run on Python 3.13, NumPy 2.5.5, scikit-learn 1.9.1, matplotlib 3.11.2, Pillow 13.0.0. Checked on 2026-12-01.
