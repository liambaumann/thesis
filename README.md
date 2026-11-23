# Thesis
## Run
Normally build-thesis.sh is used. This does every pass.

`latexmk -pvc` reruns only passes that changed, so it's faster.

Rebuilds to main.pdf, use skim for updates, e.g.
`skim main.pdf && latexmk -pvc main.tex`