**[Home](https://github.com/Nichodon/proof-writer/wiki)**

First, click `File -> LaTeX` or press `Ctrl-P`. A save prompt will open, then the LaTeX option window.

# Lonely Proofs
If the proof is to be compiled by itself, choose lonely proof.

Nested proof means that the proof is to be part of a document of other items. The code generated will have the `\begin{enumerate}` and `\end{enumerate}` left off. For example, if this is the current LaTeX document:

<pre>\begin{enumerate}
    \setcounter{enumi}{1}
    \item $x=45$
    % I want a proof here!
\end{enumerate}</pre>

Choose nested proof and paste the code in:

<pre>\begin{enumerate}
    \setcounter{enumi}{1}
    \item $x=45$
    \setcounter{enumi}{.....

    .....\\\end{tabular}
\end{enumerate}</pre>
# Set Counter Enabling
Say you have a document as follows: 

<pre>\begin{enumerate}
    \setcounter{enumi}{1}
    \item $x=45$
    % I want a proof here!
\end{enumerate}</pre>

That means item 2 of the list is `$x=45$`. Now say you have a proof numbered 5 that should go after the `$x=45$`. Then enable "set counter:"

<pre>\begin{enumerate}
    \setcounter{enumi}{1}
    \item $x=45$
    \setcounter{enumi}{4}\item.....
    .....\\\end{tabular}
\end{enumerate}</pre>

However, say you have a proof numbered 3 that should go after item 2. Keep "set counter" disabled:

<pre>\begin{enumerate}
    \setcounter{enumi}{1}
    \item $x=45$
    \item.....
    .....\\\end{tabular}
\end{enumerate}</pre>

Notice the absence of the LaTeX command `\setcounter`.