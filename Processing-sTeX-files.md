MMT can process .tex file using https://github.com/KWARC/LaTeXML or pdflatex. (So MMT will replace or will be used within https://github.com/KWARC/localmh)

`.tex` input file are expected to be below a `source` folder that is underneath a repository folder (i.e. `sets`) that is underneath a group folder (i.e. `smglom`). Let's assume that the directory containing group folders is called `MathHub` and its parent folder `localmh` (as it was the case for `lmh` from <https://github.com/KWARC/localmh>)

An executable for MMT may be obtained by downloading https://github.com/KWARC/MMT/raw/gh-pages/deploy/mmt.jar

The LaTeXML software needed by MMT is expected to be in the folder `localmh/ext` (as for `lmh`).

Within a repository folder (like `smglom/sets` from https://gl.mathhub.info/smglom/sets) `mmt.jar` can be called with the two arguments `file` and `build.msl`, where build.msl is a file containing something like:

```
log console
log+ latexml
extension info.kwarc.mmt.stex.LaTeXML
archive add .
build smglom/sets latexml union.de.tex
```

If the relative file name `union.de.tex` (below `source`) is omitted (or `.` is given) then (currently) all files below `source` will be processed.

Note that the identifier `smglom/sets` following the keyword `build` must correspond to the `id` entry of the file `META-INF/MANIFEST.MF`.

A current alternative way to call MMT without `build.msl` file is to pass the lines separated by ` ; ` as a single command line argument in double quotes, i.e. without output:

```
mmt.jar "extension info.kwarc.mmt.stex.LaTeXML ; archive add . ; build smglom/sets latexml union.de.tex"
```

Note the spaces around ` ; `!

Further extensions are `info.kwarc.mmt.stex.PdfLatex` and `info.kwarc.mmt.stex.SmsGenerator` with corresponding build targets `pdflatex` and `sms` (instead of the above `latexml`).

Setting logging, extensions or environment variables (see [Customizing](Customizing-LaTeXML-processing)) can be done in a `startup.msl` file that needs to be in the same folder where your mmt.jar is (actually) located (not where a link to mmt.jar is given).  
