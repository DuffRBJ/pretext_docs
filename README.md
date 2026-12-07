# Calculus II Practice Problems (PreTeXt)

73 problems converted from five Calculus II exams (Exams 1–4 and the Final), grouped by topic.
Probability problems were left out (Exam 2 #8 and Final #16c).

Every problem has a `<solution>` that currently reads "Solution to be added." On the website
each solution appears as a collapsible "Solution" link under the problem.

## Layout

- `source/main.ptx` – the document; it includes one file per topic
- `source/sec-*.ptx` – the problems. Each `<exercise>` has an `xml:id` and a
  `<!-- Source: ... -->` comment naming the original exam and problem number
- `assets/images/` – figures used by the problems (`.svg` for the web, `.pdf` for print)
- `publication/publication.ptx` – website settings
- `publication/review.ptx` – print settings that hide the solution placeholders

## Building

```
pip install -r requirements.txt
pretext build web      # website, in output/web
pretext build print    # review PDF, in output/print
pretext view web       # preview the website locally
pretext deploy         # publish to GitHub Pages
```

The `preview` target builds the site without contacting Runestone Academy's servers,
for machines with no outside network access. Use `web` everywhere else.

## Problem map

| # | Topic | Source | xml:id |
|---|---|---|---|
| 1.1 | Techniques of Integration | Exam 1, #1 | `int-equivalent-integral` |
| 1.2 | Techniques of Integration | Exam 1, #2 | `int-trig-sub-tan` |
| 1.3 | Techniques of Integration | Exam 1, #3 | `int-pfd-form` |
| 1.4 | Techniques of Integration | Exam 1, #4 | `int-first-step` |
| 1.5 | Techniques of Integration | Final, #1 | `int-which-trig-sub` |
| 1.6 | Techniques of Integration | Exam 1, #5 | `int-eval-pfd-1` |
| 1.7 | Techniques of Integration | Exam 1, #6 | `int-eval-parts-1` |
| 1.8 | Techniques of Integration | Exam 1, #7 | `int-eval-trig-power` |
| 1.9 | Techniques of Integration | Exam 1, #8 | `int-eval-parts-cyclic` |
| 1.10 | Techniques of Integration | Exam 1, #9 | `int-eval-trig-sub-1` |
| 1.11 | Techniques of Integration | Exam 1, #10 | `int-eval-long-division` |
| 1.12 | Techniques of Integration | Final, #2a | `int-eval-parts-2` |
| 1.13 | Techniques of Integration | Final, #2b | `int-eval-trig-sub-2` |
| 1.14 | Techniques of Integration | Final, #2c | `int-eval-pfd-2` |
| 1.15 | Techniques of Integration | Final, #2d | `int-eval-tan` |
| 1.16 | Techniques of Integration | Final, #16a | `int-tf-arcsin` |
| 2.1 | L'Hospital's Rule and Improper Integrals | Exam 1, #11a | `lim-lhospital-1` |
| 2.2 | L'Hospital's Rule and Improper Integrals | Exam 1, #11b | `lim-lhospital-2` |
| 2.3 | L'Hospital's Rule and Improper Integrals | Final, #3 | `lim-lhospital-3` |
| 2.4 | L'Hospital's Rule and Improper Integrals | Exam 1, #12 | `imp-integral-1` |
| 2.5 | L'Hospital's Rule and Improper Integrals | Final, #4 | `imp-integral-2` |
| 2.6 | L'Hospital's Rule and Improper Integrals | Final, #16b | `imp-tf-arcsin` |
| 3.1 | Applications of Integration | Exam 2, #1 | `app-area-sine` |
| 3.2 | Applications of Integration | Exam 2, #2 | `app-area-cube-root` |
| 3.3 | Applications of Integration | Exam 2, #3 | `app-volume-sqrt` |
| 3.4 | Applications of Integration | Exam 2, #4 | `app-volume-two-regions` |
| 3.5 | Applications of Integration | Final, #6 | `app-area-volume-parabola-line` |
| 3.6 | Applications of Integration | Exam 2, #5 | `app-average-value` |
| 3.7 | Applications of Integration | Exam 2, #6 | `app-arc-length` |
| 3.8 | Applications of Integration | Exam 2, #7 | `app-work-spring-1` |
| 3.9 | Applications of Integration | Final, #7 | `app-work-spring-2` |
| 4.1 | Sequences | Exam 2, #9 | `seq-general-term` |
| 4.2 | Sequences | Exam 2, #10 | `seq-increasing-bounded` |
| 4.3 | Sequences | Exam 2, #11a | `seq-factorial-ratio` |
| 4.4 | Sequences | Exam 2, #11b | `seq-log-denominator` |
| 4.5 | Sequences | Final, #5 | `seq-factorial-odd` |
| 4.6 | Sequences | Exam 3, #1 | `seq-rational` |
| 5.1 | Infinite Series | Exam 3, #2 | `ser-divergence-test` |
| 5.2 | Infinite Series | Exam 3, #3 | `ser-root-test` |
| 5.3 | Infinite Series | Exam 3, #4 | `ser-direct-comparison-choice` |
| 5.4 | Infinite Series | Exam 3, #5 | `ser-ratio-inconclusive` |
| 5.5 | Infinite Series | Exam 3, #6 | `ser-reindex` |
| 5.6 | Infinite Series | Exam 3, #7 | `ser-ln-n-over-n` |
| 5.7 | Infinite Series | Exam 3, #8a | `ser-geometric-1` |
| 5.8 | Infinite Series | Exam 3, #8b | `ser-geometric-2` |
| 5.9 | Infinite Series | Final, #8 | `ser-geometric-3` |
| 5.10 | Infinite Series | Exam 3, #9 | `ser-telescoping` |
| 5.11 | Infinite Series | Exam 3, #10a | `ser-ratio-test` |
| 5.12 | Infinite Series | Exam 3, #10b | `ser-limit-comparison` |
| 5.13 | Infinite Series | Final, #9a | `ser-comparison-quadratic` |
| 5.14 | Infinite Series | Final, #9b | `ser-divergence-quadratic` |
| 5.15 | Infinite Series | Exam 3, #11 | `ser-alternating-sqrt` |
| 5.16 | Infinite Series | Exam 3, #12 | `ser-alternating-error` |
| 5.17 | Infinite Series | Exam 3, #13 | `ser-cos-n-pi` |
| 5.18 | Infinite Series | Exam 3, #14 | `ser-integral-test` |
| 6.1 | Power Series and Taylor Series | Exam 4, #1 | `ps-interval-1` |
| 6.2 | Power Series and Taylor Series | Final, #10 | `ps-interval-2` |
| 6.3 | Power Series and Taylor Series | Exam 4, #2 | `ps-representation` |
| 6.4 | Power Series and Taylor Series | Exam 4, #3 | `ps-exponential` |
| 6.5 | Power Series and Taylor Series | Exam 4, #4 | `ps-integral` |
| 6.6 | Power Series and Taylor Series | Exam 4, #5a | `ps-sum-cos` |
| 6.7 | Power Series and Taylor Series | Exam 4, #5b | `ps-sum-arctan` |
| 6.8 | Power Series and Taylor Series | Exam 4, #6 | `ps-taylor-sin` |
| 6.9 | Power Series and Taylor Series | Final, #11 | `ps-maclaurin-cos` |
| 7.1 | Parametric Equations, Polar Coordinates, and Conics | Exam 4, #7 | `pol-cartesian-to-polar` |
| 7.2 | Parametric Equations, Polar Coordinates, and Conics | Exam 4, #8 | `pol-polar-point` |
| 7.3 | Parametric Equations, Polar Coordinates, and Conics | Exam 4, #9 | `pol-circle` |
| 7.4 | Parametric Equations, Polar Coordinates, and Conics | Exam 4, #10 | `pol-rose-cos` |
| 7.5 | Parametric Equations, Polar Coordinates, and Conics | Final, #12 | `pol-slope` |
| 7.6 | Parametric Equations, Polar Coordinates, and Conics | Final, #13 | `pol-rose-sin` |
| 7.7 | Parametric Equations, Polar Coordinates, and Conics | Exam 4, #11 | `par-curve-1` |
| 7.8 | Parametric Equations, Polar Coordinates, and Conics | Final, #14 | `par-curve-2` |
| 7.9 | Parametric Equations, Polar Coordinates, and Conics | Final, #15 | `con-matching` |
