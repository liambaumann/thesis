# Thesis
## Run
Normally build-thesis.sh is used. This does every pass.

`latexmk -pvc` reruns only passes that changed, so it's faster.
If you forget about a watcher, this will most likely result in compilation errors.
to check: `pgrep -fl latexmk`, then `kill <pid>` and rerun.

Rebuilds to main.pdf, use skim for updates, e.g.
`skim main.pdf && latexmk -pvc main.tex`