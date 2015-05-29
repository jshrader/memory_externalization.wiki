## Bibtex
### Getting it to work
To use natbib, I put the following in my .tex file:
```
\documentclass[letterpaper,12pt]{article}

\usepackage[round]{natbib} % Even though round is supposed to be default, it always makes square for me

\begin{document}
...

\bibliography{sample1}
\bibliographystyle{plainnat}
\end{document}
```

I still can't get Harvard style to work, which is a bummer since citeasnoun handles repeated citations well.

### Help
http://en.wikibooks.org/wiki/LaTeX/Bibliography_Management#BibTeX

### Natbib
http://merkel.zoneo.net/Latex/natbib.php
