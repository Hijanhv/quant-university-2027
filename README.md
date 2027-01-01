# Free Quant University 2027

A year of free courses, books and tools to become a quant, in order. Each level ends with a task you can check yourself. Finish the task, tick the boxes, move on.

Two electives at the end: AI and startups.

Fork this repo to tick the boxes and track your own progress.

**Who it's for:** students and developers aiming at quant researcher, quant developer or quant trader roles. You need school maths and the patience to do the tasks, not just read.

**Cost:** nothing. Coursera courses are free when you choose "audit".

---

## Term 1: Maths (months 1 to 3)

### Level 1: Probability

- [ ] [Harvard Stat 110 lectures](https://www.youtube.com/playlist?list=PL2SOU6wwxB0uwwH80KTQ6ht66KWxbzTIo): the course most quants name first
- [ ] [Introduction to Probability, Blitzstein and Hwang](http://probabilitybook.net): the free book that goes with it
- [ ] [Brainstellar](https://brainstellar.com): interview-style probability puzzles

**Task:** solve 20 Brainstellar puzzles on paper, then check 5 of your answers with a Python simulation of 100,000 runs.

### Level 2: Linear algebra and calculus

- [ ] [Essence of Linear Algebra, 3Blue1Brown](https://www.3blue1brown.com/topics/linear-algebra): see it before you compute it
- [ ] [MIT 18.06 Linear Algebra, Gilbert Strang](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/): the full course
- [ ] [MIT 18.01SC Single Variable Calculus](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/): only if your calculus is rusty

**Task:** write least squares regression from scratch with NumPy and get the same answer as `np.linalg.lstsq`.

### Level 3: Statistics

- [ ] [MIT 18.05 Probability and Statistics](https://ocw.mit.edu/courses/18-05-introduction-to-probability-and-statistics-spring-2022/): the basics, with problem sets
- [ ] [MIT 18.650 Statistics for Applications](https://ocw.mit.edu/courses/18-650-statistics-for-applications-fall-2016/): the next step up
- [ ] [An Introduction to Statistical Learning](https://www.statlearning.com): free book, with a Python edition

**Task:** take 5 years of daily returns for one stock and test whether the average return is different from zero. Write one sentence on what your p-value does and does not mean.

---

## Term 2: Programming (months 4 to 5)

### Level 4: Python for data

- [ ] [MIT 6.0001 Intro to Python](https://ocw.mit.edu/courses/6-0001-introduction-to-computer-science-and-programming-in-python-fall-2016/): if you are new to programming
- [ ] [The Missing Semester](https://missing.csail.mit.edu): shell, git and the tools nobody teaches
- [ ] [NumPy for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html) and [pandas tutorials](https://pandas.pydata.org/docs/getting_started/intro_tutorials/index.html): the two libraries you will use daily
- [ ] [Python for Data Analysis, Wes McKinney](https://wesmckinney.com/book/): free online, written by the creator of pandas

**Task:** download 10 years of daily prices for 5 stocks with [yfinance](https://github.com/ranaroussi/yfinance). Compute daily returns, yearly volatility and the correlation matrix. Plot them.

### Level 5: C++

- [ ] [learncpp.com](https://www.learncpp.com): the best free C++ course

**Task:** write a limit order book that handles add, cancel and match, with tests. Trading firms build these, and interviewers ask about them.

---

## Term 3: Finance (months 6 to 9)

### Level 6: How markets work

- [ ] [Zerodha Varsity: Introduction to Stock Markets](https://zerodha.com/varsity/module/introduction-to-stock-markets/): plain-language basics, Indian markets
- [ ] [Financial Markets, Robert Shiller (Yale)](https://www.coursera.org/learn/financial-markets-global): a Nobel winner's course, free to audit
- [ ] [MIT 15.401 Finance Theory I, Andrew Lo](https://ocw.mit.edu/courses/15-401-finance-theory-i-fall-2008/): how assets are valued

**Task:** explain to a friend, in 5 sentences, what happens between pressing "buy" and owning the share.

### Level 7: Options and stochastic calculus

- [ ] [Zerodha Varsity: Option Theory](https://zerodha.com/varsity/module/option-theory/): options without the maths first
- [ ] [MIT 18.S096 Mathematics with Applications in Finance](https://ocw.mit.edu/courses/18-s096-topics-in-mathematics-with-applications-in-finance-fall-2013/): industry professionals teach the finance lectures
- [ ] [MIT 18.445 Stochastic Processes](https://ocw.mit.edu/courses/18-445-introduction-to-stochastic-processes-spring-2015/): Markov chains and martingales
- [ ] [Stochastic Calculus, Gregory Lawler](https://www.math.uchicago.edu/~lawler/finbook.pdf): free book from the University of Chicago

**Task:** price a European call option with the Black-Scholes formula and with a Monte Carlo simulation. Your two prices should agree within 1%.

### Level 8: Time series

- [ ] [Forecasting: Principles and Practice](https://otexts.com/fpp3/) ([Python edition](https://otexts.com/fpppy/)): the free forecasting textbook
- [ ] [QuantEcon Python lectures](https://python.quantecon.org): economics and finance models in code

**Task:** forecast next month's volatility of an index you follow. Compare it with the lazy forecast "same as last month". If you can't beat the lazy one, write down why.

---

## Term 4: Strategies and interviews (months 10 to 12)

### Level 9: Backtesting

- [ ] [backtesting.py](https://kernc.github.io/backtesting.py/): a small, readable backtesting library
- [ ] [Machine Learning for Algorithmic Trading, code](https://github.com/stefan-jansen/machine-learning-for-trading): the free notebooks from Stefan Jansen's book

**Task:** backtest a moving-average crossover with trading costs included. Then list three reasons the result is probably better than it would be live.

### Level 10: Interview prep

- [ ] [Jane Street puzzles](https://www.janestreet.com/puzzles/): a new puzzle every month or two
- [ ] [Jane Street tech blog](https://blog.janestreet.com): how a top firm thinks about code
- [ ] [Zetamac](https://arithmetic.zetamac.com): two-minute mental maths drills
- [ ] [Quant Stack Exchange](https://quant.stackexchange.com): read the top questions, answer one

**Task:** score 50 or more on Zetamac's default settings, three days in a row.

---

## Elective A: AI

- [ ] [Practical Deep Learning, fast.ai](https://course.fast.ai): build first, theory later
- [ ] [Neural Networks: Zero to Hero, Andrej Karpathy](https://karpathy.ai/zero-to-hero.html): build a GPT from scratch
- [ ] [nanoGPT](https://github.com/karpathy/nanoGPT): the smallest real GPT training code

**Task:** train a model to predict whether a stock goes up tomorrow. Test it on data it has never seen. If it does no better than a coin flip, that is the lesson: say so in your README.

## Elective B: Startups

- [ ] [YC Startup School](https://www.startupschool.org): the free course from Y Combinator
- [ ] [YC Library](https://www.ycombinator.com/library): talks and essays, searchable
- [ ] [Paul Graham's essays](https://paulgraham.com/articles.html): start with "How to Get Startup Ideas"

**Task:** write a one-page plan for a finance tool you would pay for yourself. Show it to five people who might use it.

---

## Keep going

- [awesome-quant](https://github.com/wilsonfreitas/awesome-quant): a huge list of quant libraries and data sources, for when you finish this one

## Rules I followed

- Free only. Anything that needs a card was left out.
- Every link is checked automatically on every change and once a week.
- One task per level, because reading is not learning.

Found a broken link or a better free resource? Open an issue.

## License

[CC BY 4.0](LICENSE): share and adapt it, just credit this repo.
