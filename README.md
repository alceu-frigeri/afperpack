afperpack
==========

Personal package/preferences.

For more details,  see the 
[documentation](http://mirrors.ctan.org/macros/latex/contrib/afperpack/doc/afperpack.pdf).
	
--------------

## Requirements
* none besides a fairly recent LaTeX distribution as recent as 
[2026/06/01](https://ctan.org/pkg/l3kernel).

## Installation
The stable version is available at [CTAN](https://ctan.org/pkg/afperpack).

## Usage
Just place
```latex
  \usepackage{afperpack}
```
in the preamble, for further details, see the 
[documentation](https://mirrors.ctan.org/macros/latex/contrib/afperpack/doc/afperpack.pdf).

## Contacting Author

For bug reports and enhancement suggestions, the preferred way is to use
[the project's issues page](https://github.com/alceu-frigeri/afperpack/issues).

Please be ready to provide an example code showing the bug, if any.

* git: https://github.com/alceu-frigeri/afperpack

-------------
Copyright 2025-present by Alceu Frigeri

 This work may be distributed and/or modified under the
 conditions of

 * The [LaTeX Project Public License](http://www.latex-project.org/lppl.txt), version 1.3c (or later), and/or
 * The [GNU Affero General Public License](https://www.gnu.org/licenses/agpl-3.0.html), version 3 (or later)

This work has the LPPL maintenance status *maintained*.

The Current Maintainer of this work is Alceu Frigeri

-------------

## This work consist of the files

* afperpack.sty
  - the package itself
    
* README.md  (this file)
  - quick introduction

* afperpack.tex
  - package documentation
* afperpack.pdf
  - documentation in PDF format
    
-------------

## Change log

* Version 1.1a (this)
  - fixed \\SetHs missing \<cs>fxphi
  - better expltool (linter) compliance
  - documentation typos.

* Version 1.1
  - using \\pkginfograbProvidesExplPackage
  - added \\SetHs (helper cmd for bode diagrams, to be used with tikzfxgraph)

* Version 1.0b
  - switching over pkginfograb package's info
  - adding package options: landscape/quests/fxgraph/dotncross

* Version 1.0a
  - correcting a few typos in documentation (including #1) and (argh) .sty file
  - added a (forgotten) optional parameter to \\cab (see documentation).

* Version 1.0 
  - Initial setup.
