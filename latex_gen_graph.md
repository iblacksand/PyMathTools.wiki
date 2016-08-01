# latex_gen_graph

generates a tikz graph with the provided points

*if there are too many points try using* ```pdflatex --enable-write18 --extra-mem-bot=10000000 --synctex=1 <filename>``` *to make it compile*

writes a file in the directory it is run in

# Arguments:
* array - A 2d array where the first column is the x value and the second is the y  

* title(str) - the title of the graph. This will also be the title of the produced tex file

* xaxis(str) - the label for the x axis

* yaxis(str) - the label for the x axis

* xmin - the min x value on the x axis

* ymin - the min y value on the y axis

* xmax - the max x value on the x axis

* ymax - the max y value on y axis

# Code

```python
array = [[0,0], [1,1], [2,2], [4,4], [5,5]]
latex_gen_graph(array, "Line of the form $y = x$", "$x$", "$y$", 0, 0, 5, 5) # makes sample.tex(below)

def latex_gen_graph(array, title, xaxis, yaxis, xmin, ymin, xmax, ymax):
    w = open(title + ".tex", "w+")
    w.write("\\documentclass{amsart}\n\\usepackage{pgfplots}\n\\begin{document}\n\\begin{tikzpicture}\n\\begin{axis}[\ntitle = {"+ title + "},\nxlabel={"+ xaxis +"},\nylabel={" + yaxis + "},\nxmin = " + str(xmin) + ", xmax=" + str(xmax) + ",\n")
    w.write("ymin=" + str(ymin) + ", ymax=" + str(ymax) + ",\nlegend pos=north west,\nymajorgrids=true,\ngrid style=dashed,\n]\n\n")
    w.write("\\addplot[\ncolor=blue,\nmark=square,\n]\ncoordinates {\n")
    for i in range(len(array)):
        w.write("(" + str(array[i][0]) + "," + str(array[i][1]) + ")")
    w.write("\n};\n\n")
    w.write("\end{axis}\n\end{tikzpicture}\n\end{document}")
```

### sample.tex

```latex
\documentclass{amsart}
\usepackage{pgfplots}
\begin{document}
\begin{tikzpicture}
\begin{axis}[
title = {Line of the form $y = x$},
xlabel={$x$},
ylabel={$y$},
xmin = 0, xmax=5,
ymin=0, ymax=5,
legend pos=north west,
ymajorgrids=true,
grid style=dashed,
]

\addplot[
color=blue,
mark=square,
]
coordinates {
(0,0)(1,1)(2,2)(4,4)(5,5)
};

\end{axis}
\end{tikzpicture}
\end{document}
```
