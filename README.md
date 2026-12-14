# Spectral edges of random restrictions of flat unitary matrices

**Kenan Jiang** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/farrell-fourier-minors)

Select rows and columns independently from a flat unitary matrix. The paper proves almost sure convergence of the extreme squared singular values under Bernoulli and uniform fixed-size sampling. The discrete Fourier matrix is a special case. When the two limiting densities sum to more than one, the largest squared singular value eventually equals one.

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
