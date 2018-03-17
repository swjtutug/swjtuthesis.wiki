sed -i "s/ustc/swjtu/g" `ls`
sed -i "s/USTC/SWJTU/g" `ls`

一直在编译的过程中，latexmk等命令都是可以正常编译(相对原始模板文件，原始模板make可以正常编译，修改了部分变量名称)，但是make无法编译，一直报如下错误：
```bash
xetex swjtuthesis.dtx
This is XeTeX, Version 3.14159265-2.6-0.99992 (TeX Live 2015/Debian) (preloaded format=xetex)
 restricted \write18 enabled.

kpathsea: Running mktexfmt xetex.fmt
mktexfmt: mktexfmt is using the following fmtutil.cnf files (in precedence order):
mktexfmt:   /usr/share/texmf/web2c/fmtutil.cnf
mktexfmt:   /usr/share/texlive/texmf-dist/web2c/fmtutil.cnf
mktexfmt: mktexfmt is using the following fmtutil.cnf file for writing changes:
mktexfmt:   /home/changfu/.texmf-config/web2c/fmtutil.cnf
mktexfmt [INFO]: writing formats under /home/changfu/.texmf-var/web2c
mktexfmt [INFO]: did not find entry for byfmt=xetex, skipped
mktexfmt [INFO]: Disabled formats: 2
mktexfmt [INFO]: Not selected formats: 12
mktexfmt [INFO]: Total formats: 14
mktexfmt [INFO]: exiting with status 0
I can't find the format file `xetex.fmt'!
Makefile:26: recipe for target 'swjtuauthoryear.bst' failed
make: *** [swjtuauthoryear.bst] Error 1
```

[TeX](https://tex.stackexchange.com/questions/23164/i-cant-find-the-format-file-xelatex-fmt/364295)
中给出如下的修正：
```bash
sudo apt-get install --reinstall texlive-xetex
```

但是出现如下的```make```报错：
```bash
xetex swjtuthesis.dtx
This is XeTeX, Version 3.14159265-2.6-0.99992 (TeX Live 2015/Debian) (preloaded format=xetex)
 restricted \write18 enabled.
entering extended mode
(./swjtuthesis.dtx (/usr/share/texlive/texmf-dist/tex/latex/base/docstrip.tex
Utility: `docstrip' 2.5e <2014/09/29>
English documentation    <2014/09/29>

**********************************************************
* This program converts documented macro-files into fast *
* loadable files by stripping off (nearly) all comments! *
**********************************************************

********************************************************
* No Configuration file found, using default settings. *
********************************************************

)

Generating file(s) swjtuthesis.cls swjtunumerical.bst swjtuauthoryear.bst swjtu
bachelor.bst 

Processing file swjtuthesis.dtx (class) -> swjtuthesis.cls
                                (numerical) -> swjtunumerical.bst
                                (authoryear) -> swjtuauthoryear.bst
                                (bachelor,numerical) -> swjtubachelor.bst
File swjtuthesis.dtx ended by \endinput.
Lines  processed: 4580
Comments removed: 1816
Comments  passed: 0
Codelines passed: 2696

* Happy TeXing!
 )
No pages of output.
Transcript written on swjtuthesis.log.
latexmk -xelatex -halt-on-error -interaction=nonstopmode -synctex=1 main.tex
Latexmk: This is Latexmk, John Collins, 22 April 2016, version: 4.45.
Latexmk: applying rule 'bibtex main'...
Rule 'bibtex main': File changes, etc:
   Changed files, or newly in use since previous run(s):
      './swjtunumerical.bst'
------------
Run number 1 of rule 'bibtex main'
------------
For rule 'bibtex main', running '&run_bibtex(  )' ...
------------
Running 'bibtex  "main"'
------------
This is BibTeX, Version 0.99d (TeX Live 2015/Debian)
The top-level auxiliary file: main.aux
The style file: swjtunumerical.bst
Database file #1: bib/swjtu.bib
Warning--empty title in twh
Warning--empty title in huston
(There were 2 warnings)
Latexmk: applying rule 'pdflatex'...
Rule 'pdflatex': File changes, etc:
   Changed files, or newly in use since previous run(s):
      'swjtuthesis.cls'
------------
Run number 1 of rule 'pdflatex'
------------
------------
Running 'xelatex  -halt-on-error -interaction=nonstopmode -synctex=1 -recorder  "main.tex"'
------------
This is XeTeX, Version 3.14159265-2.6-0.99992 (TeX Live 2015/Debian) (preloaded format=xelatex)
 restricted \write18 enabled.
entering extended mode
(./main.tex
LaTeX2e <2016/02/01>
Babel <3.9q> and hyphenation patterns for 3 language(s) loaded.
(./swjtuthesis.cls
Document Class: swjtuthesis 2018/03/16 v3.0.2 SWJTU thesis template

! LaTeX Error: File `ctexbook.cls' not found.

Type X to quit or <RETURN> to proceed,
or enter new name. (Default extension: cls)

Enter file name: 
! Emergency stop.
<read *> 
         
l.57 ..., openany, zihao=-4]{ctexbook}[2015/05/14]
                                                  ^^M
No pages of output.
Transcript written on main.log.
Latexmk: Missing input file: 'ctexbook.cls' from line
  '! LaTeX Error: File `ctexbook.cls' not found.'
Latexmk: Log file says no output from latex
Latexmk: For rule 'pdflatex', no output was made
Latexmk: Errors, so I did not complete making targets
Collected error summary (may duplicate other messages):
  pdflatex: Command for 'pdflatex' gave return code 256
Latexmk: Use the -f option to force complete processing,
 unless error was exceeding maximum runs of latex/pdflatex.
Makefile:23: recipe for target 'main.pdf' failed
make: *** [main.pdf] Error 12
```

latexmk这个编译都出问题了，但是之后将```sudo apt-get remove  --purge texlive*```卸载，实现了正常编译，可能出现了包冲突。

问题在于不知道怎么可以正常编译原始模板。

格式问题，没有使用```%```符号，```swjtuthesis.dtx```文件问题。
```bash
xetex swjtuthesis.dtx
This is XeTeX, Version 3.14159265-2.6-0.99996 (TeX Live 2016) (preloaded format=xetex)
 restricted \write18 enabled.
entering extended mode
(./swjtuthesis.dtx
(/usr/local/texlive/2016/texmf-dist/tex/latex/base/docstrip.tex
Utility: `docstrip' 2.5e <2014/09/29>
English documentation    <2014/09/29>

**********************************************************
* This program converts documented macro-files into fast *
* loadable files by stripping off (nearly) all comments! *
**********************************************************

********************************************************
* No Configuration file found, using default settings. *
********************************************************

)

Generating file(s) swjtuthesis.cls swjtunumerical.bst swjtuauthoryear.bst swjtu
bachelor.bst 

Processing file swjtuthesis.dtx (class) -> swjtuthesis.cls
                                (numerical) -> swjtunumerical.bst
                                (authoryear) -> swjtuauthoryear.bst
                                (bachelor,numerical) -> swjtubachelor.bst
File swjtuthesis.dtx ended by \endinput.
Lines  processed: 4576
Comments removed: 1808
Comments  passed: 0
Codelines passed: 2700

* Happy TeXing!
 )
No pages of output.
Transcript written on swjtuthesis.log.
latexmk -xelatex -halt-on-error -interaction=nonstopmode -synctex=1 main.tex
Latexmk: This is Latexmk, John Collins, 22 April 2016, version: 4.45.
Latexmk: applying rule 'pdflatex'...
Rule 'pdflatex': Rules & subrules not known to be previously run:
   pdflatex
Rule 'pdflatex': The following rules & subrules became out-of-date:
      'pdflatex'
------------
Run number 1 of rule 'pdflatex'
------------
------------
Running 'xelatex  -halt-on-error -interaction=nonstopmode -synctex=1 -recorder  "main.tex"'
------------
This is XeTeX, Version 3.14159265-2.6-0.99996 (TeX Live 2016) (preloaded format=xelatex)
 restricted \write18 enabled.
entering extended mode
(./main.tex
LaTeX2e <2016/03/31>
Babel <3.9r> and hyphenation patterns for 83 language(s) loaded.
(./swjtuthesis.cls
Document Class: swjtuthesis 2018/03/16 v3.0.2 SWJTU thesis template

! LaTeX Error: Missing \begin{document}.

See the LaTeX manual or LaTeX Companion for explanation.
Type  H <return>  for immediate help.
 ...                                              
                                                  
l.24 《
        [西南交通大学研究生学位论文撰写规范](http://gs.swjt...
No pages of output.
Transcript written on main.log.
Latexmk: Log file says no output from latex
Latexmk: For rule 'pdflatex', no output was made
Latexmk: Errors, so I did not complete making targets
Collected error summary (may duplicate other messages):
  pdflatex: Command for 'pdflatex' gave return code 256
Latexmk: Use the -f option to force complete processing,
 unless error was exceeding maximum runs of latex/pdflatex.
Makefile:23: recipe for target 'main.pdf' failed
make: *** [main.pdf] Error 12
```
