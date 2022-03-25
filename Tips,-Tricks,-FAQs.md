A loose collection of tips and ideas that may get integrated into more complete documentation in the future.

## How to handle importing a script that genuinely has percent signs in it

`JamfScriptUploader` uses the AutoPkg method of variable substitution, where anything between two `%` characters will be substituted. The processor fails if an undefined variable appears. 

I recently needed to import a script that genuinely has `%` signs in it, because it contains some R-language syntax (part of a heredoc):

```
R="/Library/Frameworks/R.framework/Resources/bin/R"
"$R" --no-save --no-restore << EOF
...(skipping some R code)
missing <- pkgs[!(pkgs %in% installed.packages()[,"Package"])]
...(skipping some more R code)
EOF
```

This script failed to import because I had not defined a variable named `%in%`.

To workaround this problem, you can assign a script variable to the ASCII code for the percent sign, like this:

```
percent=$'\045'
```

And now, we can substitute in the variable:

```
missing <- pkgs[!(pkgs ${percent}in${percent} installed.packages()[,"Package"])]
```

The script now imports fine and still runs perfectly. In this case, I had to ensure that the heredoc was not literal, so use `<< EOF` not `<< 'EOF'`.