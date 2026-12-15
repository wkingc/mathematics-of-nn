# Overview

This is the code used to create the presentation at <a href="https://www.kingcopeland.com/mathematics-of-nn/" target="_blank">https://www.kingcopeland.com/mathematics-of-nn/</a>.

## Dev container

Start Docker, open this repository in VS Code with the Dev Containers extension,
and run **Dev Containers: Reopen in Container** from the Command Palette.
If you already have a container, run **Dev Containers: Rebuild Container**
to pick up runtime upgrades.

The first setup downloads Quarto and LaTeX, installs Python 3.14.11 packages
from `requirements.txt`, and restores R 4.6.2 packages from `renv.lock`.
VS Code waits for this setup to finish before connecting; the initial restore
can take a while. If setup fails, check the Dev Containers creation log.
The container keeps both package libraries outside the checkout, so you can
keep using your local `.venv`. Python 3.14 is the newest version with a
[TensorFlow 2.22.0 Linux ARM64 wheel](https://pypi.org/project/tensorflow/2.22.0/#files).

Open Codex in the VS Code sidebar or run `codex` in the container terminal
and follow the sign-in prompts. The container does not mount your host's
Codex credentials, so you may need to sign in again after rebuilding.

Once setup finishes, run `sh render.sh` from the repository root to regenerate
`mathematics_of_nn.pdf`. The first render downloads MNIST and trains the
example neural network on the CPU.
