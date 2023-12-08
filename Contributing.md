## Welcome to polyphy contributor’s guide.

- This document focuses on getting any potential contributor familiarized with the development processes, but [other kinds of contributions](https://opensource.guide/how-to-contribute) are also appreciated.
- If you are new to using [git](https://git-scm.com/) or have never collaborated in a project previously, please have a look at [contribution-guide.org](https://www.contribution-guide.org/). Other resources are also listed in the excellent [guide created by FreeCodeCamp](https://github.com/FreeCodeCamp/how-to-contribute-to-open-source) [1](https://polyphy.readthedocs.io/en/latest/contributing.html#contrib1).
- Please notice, all users and contributors are expected to be **open**, **considerate**, **reasonable**, and **respectful**. When in doubt, [Python Software Foundation’s Code of Conduct](https://www.python.org/psf/conduct/) is a good reference in terms of behavior guidelines.

## Issue Reports

- If you experience bugs or general issues with polyphy, please have a look on the [issue tracker](https://github.com/%3CUSERNAME%3E/polyphy/issues). If you don’t see anything useful there, please feel free to fire an issue report.

```
Tip:
Please don’t forget to include the closed issues in your search. Sometimes a solution was already reported, and the problem is considered solved.
```

- New issue reports should include information about your programming environment (e.g., operating system, Python version) and steps to reproduce the problem. Please try also to simplify the reproduction steps to a very minimal example that still illustrates the problem you are facing. By removing other factors, you help us to identify the root cause of the issue.

## Documentation Improvements

- You can help improve `polyphy` docs by making them more readable and coherent, or by adding missing information and correcting mistakes.

- `polyphy` documentation uses [Sphinx](https://www.sphinx-doc.org/en/master/) as its main documentation compiler. This means that the docs are kept in the same repository as the project code, and that any documentation update is done in the same way was a code contribution.

     e.g., [reStructuredText](https://www.sphinx-doc.org/en/master/usage/restructuredtext/) or [CommonMark](https://commonmark.org/) with [MyST](https://myst-parser.readthedocs.io/en/latest/syntax/syntax.html) extensions.


> Tip: Please notice that the [GitHub web interface](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files) provides a quick way to propose changes in Polyphy’s files. While this mechanism can be tricky for normal code contributions, it works perfectly fine for contributing to the docs and can be quite handy.
>
> If you are interested in trying this method out, please navigate to the docs folder in the source [repository](https://github.com/%3CUSERNAME%3E/polyphy), find which file you would like to propose changes, and click on the little pencil icon at the top to open [GitHub’s code editor](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files). Once you finish editing the file, please write a message in the form at the bottom of the page describing which changes you have made and what are the motivations behind them and submit your proposal.
