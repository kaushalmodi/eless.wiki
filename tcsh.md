# Wiki


## Example `eless` config in tcsh

```shell
setenv PAGER eless # Show man pages using eless

alias info  '\info \!* | eless'

alias diff  '\diff \!* | eless'
alias diffg '\diff \!* | eless --gui'

alias ev eless
```
