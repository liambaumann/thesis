# Thesis
## Run
Normally build-thesis.sh is used. This does every pass.

`latexmk -pvc` reruns only passes that changed, so it's faster.
If you forget about a watcher, this will most likely result in compilation errors.
to check: `pgrep -fl latexmk`, then `kill <pid>` and rerun.

Rebuilds to main.pdf, use skim for updates, e.g.
`latexmk -pvc main.tex`
(`skim main.pdf && latexmk -pvc main.tex`, if skim is not your default pdf viewer? maybe?).

If the build is ever stuck, you can clean rerun with `latexmk -C`, followed by the usual `latexmk -pvc main.tex`.