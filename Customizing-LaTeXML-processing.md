The following environment variables can be set either in your shell or in your build.msl file using `envvar` in order to customize LaTeXML processing. For `envvar` the value of variables must be given within double quotes, i.e. `envvar LATEXMLEXPIRE "30"`. Use:

 - LATEXMLC to set the path to your LaTeXML client. The default is to use `/path/to/localmh/ext/perl5lib/bin/latexmlc`.
 - LATEXMLPROFILE to set the `--profile` argument of LaTeXML. The default is `stex-smglom-module`.
 - LATEXMLEXPIRE to set the `--expire` argument of LaTeXML. The default is `10`. Setting it to `-1` avoids the server `latexmls` that is expected to be in the PATH augmented by `/path/to/localmh/ext/perl5lib/bin`.
 - LATEXMLPORT to set the `--port` argument of LaTeXML. The default is to use no port argument in order to use the default of LaTeXML (that is currently "3334").
 - LATEXMLPRELOADS to set a space separated list of additional `--preload=` arguments. The default is none.
 - LATEXMLPATHS to set a space separated list of additional `--path=` arguments. Despite this setting `/path/to/localmh/sty` is always passed as `--path=` argument.

When creating .pdf files the variable PDFLATEX may be used to set the pdflatex binary. By default `xelatex` from your PATH will be used.

Also the variables STEXSTYDIR, TEXINPUTS, and PERL5LIB influence the processing.
By default they are set to `/path/to/localmh/ext/sTeX/sty`, `.//:/path/to/localmh/sty:/path/to/localmh/ext/sTeX/sty//:`, and `/path/to/localmh/ext/perl5lib/lib/perl5:/path/to/localmh/ext/LaTeXML/blib/lib` respectively. Given variables TEXINPUTS or PERL5LIB are extended at the front by these defaults. A user-defined STEXSTYDIR variable should denote a single directory and will be used as given.

Note that the above absolute path `/path/to/localmh/` is just an example that may be different on your system. The folder `localmh` (that may even be called differently, too) will be computed from your input files.
