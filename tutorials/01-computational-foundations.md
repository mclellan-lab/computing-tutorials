# Useful Topics for Vibe Coders and Protein Engineers

*by Connor*

I use Visual Studio Code (VS Code) for all the things listed below. This is up to you, but I prefer it.

I can also do file transfers if I am connected to a server via SSH, so you don't also have to use Cyberduck or WinSCP.

> **A note on operating systems:** The commands in this guide are Linux/macOS commands, and the example paths are from a Mac. If you are on Windows, the simplest route is to do your work on the lab server over SSH (see [Working on the Lab Server](#working-on-the-lab-server)), since the server runs Linux. If you want to work locally, install [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) (Windows Subsystem for Linux) and use its terminal in VS Code.

## Contents

1. [Linux and CLI Fundamentals](#linux-and-cli-fundamentals)
2. [Git and GitHub](#git-and-github)
3. [Software Environments](#software-environments)
4. [Working on the Lab Server](#working-on-the-lab-server)
5. [Can't I just have Claude do all of this?](#cant-i-just-have-claude-do-all-of-this)
6. [Prompting Tips and Common Failure Modes](#prompting-tips-and-common-failure-modes)
7. [Working Safely with Agents](#working-safely-with-agents)
8. [Data and Credentials Hygiene](#data-and-credentials-hygiene)
9. [Reproducibility](#reproducibility)
10. [Quick Reference](#quick-reference)

---

## Linux and CLI Fundamentals

The main commands you will be using are for navigating and editing files or directories.

> **Tip:** In VS Code, you can open a terminal from the top menu with **Terminal → New Terminal**.

### Navigating directories

If I want to know which directory I am currently working in, I can run:

```bash
pwd
```

This means 'print working directory'

To identify my current working directory. When you open your terminal, you are in the home directory, so your output should be something like this:

```
/Users/connormullins
```

To see what is inside my current directory, I can run 'list' using:

```bash
ls
```

If I want to create a folder within my current directory named 'learninglinux' I can run 'make directory' using:

```bash
mkdir learninglinux
```

If I then wanted to change my current directory to my new folder, I can run 'change directory' using:

```bash
cd learninglinux
```

There are **way** more commands than this, but these are the fundamentals that underlie a lot of the things that we use

### Path notation

> You can skip to the next section if you want, but continue reading if you're cool.

Continuing on, there are some symbols and terminologies that you might want to be familiar with.

| Symbol | Meaning |
|---|---|
| `/` | Refers to your root directory |
| `~` | Refers to your home directory |
| `.` | Refers to your current directory |
| `..` | Refers to the parent directory of your current |
| `./` | Means 'starting from my current directory' (you will notice in VS Code, when you type the `./`, there is a dropdown of all of the files that 'starting from my current directory' refers to.) |
| `../` | Means 'starting from my parent directory' (see above, the same applies) |

These seem useless, but they can come in handy when you are running scripts. We might touch on this later, but keep it in mind for now.

---

## Git and GitHub

This section was difficult for me until I started using it. Strangely, Git is not something that is taught in classes, but is usually something people just expect you to know.

For this reason, you have 4th year CS majors who email code to one another instead of using GitHub.

> **Git** is a version control system that allows you to track changes to files and code over time.
>
> **GitHub** is a platform that hosts Git repositories remotely, allowing you to store, share, and collaborate on projects.

### Getting started

First, make a [GitHub account](https://github.com/) (optional)! You can personalize it if you'd like. This is where all of your repositories can be seen by the public or hidden away forever. A **repository (repo)** is a collection of files and their version history.

If you are interested in making your own code and using GitHub to host that, there are other steps, but I imagine most are interested in using repos that are already on GitHub.

### Downloading (cloning) a repository

To download a repo to your computer, you **clone** it. On the repo's GitHub page, click the green **Code** button and copy the URL. Then, in your terminal, navigate to where you want the repo to live and run:

```bash
git clone https://github.com/dauparas/ProteinMPNN.git
```

This creates a new folder with the same name as the repo (here, `ProteinMPNN`). You can move into it with:

```bash
cd ProteinMPNN
```

### Understanding repository structure

When you go to a repo, there is a lot at first glance, and many of these things you will see on virtually any well-made repo. We can try to make sense of these things before doing any work.

#### Common Repository Directories

| Directory | Description |
|---|---|
| `src/` | Core source code for the software. |
| `scripts/` | Scripts for executing specific tasks or workflows. |
| `configs/` | Configuration files defining parameters and settings. |
| `examples/` | Example inputs, commands, and workflows. |
| `docs/` | Documentation for installing and using the software. |
| `tests/` | Tests used to verify that the code functions correctly. |
| `utils/` | Reusable helper functions and utilities. |
| `data/` | Input data or datasets used by the software. |
| `weights/` | Pretrained model weights. |
| `notebooks/` | Jupyter notebooks for analysis or demonstrations. |
| `outputs/` | Files generated during program execution. |

#### Common Repository Files

| File | Description |
|---|---|
| `README.md` | Overview, installation instructions, and usage examples. |
| `LICENSE` | Terms governing how the software can be used and distributed. |
| `.gitignore` | Specifies files and directories that Git should ignore. |
| `requirements.txt` | Lists required Python packages. |
| `environment.yml` | Defines a Conda environment and its dependencies. |
| `setup.py` | Configures Python package installation. |

### Tracking and saving your changes

Once you start editing code (or having Claude edit it for you), Git lets you see exactly what changed and go back if something breaks. The core commands are:

```bash
git status
```

Shows which files have been modified since your last save point.

```bash
git diff
```

Shows the exact lines that changed.

```bash
git add .
git commit -m "short description of what changed"
```

(people often joke that the hardest part is coming up with a good commit message. Less is more)

`git add .` stages all of your changes, and `git commit` saves them as a snapshot (called a **commit**) with a message describing it.

```bash
git pull
git push
```

`git pull` downloads new changes from GitHub, and `git push` uploads your commits to GitHub. You can only push to repos you have write access to, such as your own or the lab's. For someone else's repo, you would first **fork** it (make your own copy on GitHub) and push to that.

To try something risky without touching your working version, make a **branch**:

```bash
git switch -c my-experiment
```

> **Tip:** Commit before you let an agent make large changes. If you don't like the result, `git diff` shows you what it did, and you can undo it by returning to your last commit.

---

## Software Environments

When you download code from GitHub, you will often need to install other pieces of software before you can run it. These are called **dependencies**.

For example, ProteinMPNN is written in Python but also relies on Python packages like PyTorch and NumPy to function.

The problem is that different repositories may require different versions of these packages. One model might need Python 3.10, while another might need Python 3.12.

Rather than constantly installing and uninstalling different versions of Python and its packages, we can create separate **environments** for each of our projects.

> Think of an environment as a separate toolbox containing all of the software needed to run a particular program.

### Conda

I use Conda to create and manage my environments. If you don't already have Conda installed, I recommend [Miniforge](https://github.com/conda-forge/miniforge).

Once you have installed it, you can create an environment using:

```bash
conda create -n myenv python=3.11 pip
```

Here, `myenv` is just a name I chose for my environment. You can name it whatever you want. I also specified that I want Python 3.11 and pip (recursively named pip installs packages) installed in this environment.

Now that we have created an environment, we need to activate it:

```bash
conda activate myenv
```

You will notice that your terminal now has `(myenv)` at the beginning of your prompt. This tells you which environment you are currently using.

When you are finished, you can leave the environment with `conda deactivate`, and you can see all of your environments with `conda env list`.

### Installing Packages

Now let's say I want to install NumPy into my environment.

I can do this using `pip`, which is a package installer for Python:

```bash
python -m pip install numpy
```

Alternatively, I can install NumPy using Conda:

```bash
conda install numpy
```

You generally only need to use one of these commands, not both.

### What About GitHub Repositories?

Most well-made repositories will tell you what dependencies you need to install in their `README.md`.

Sometimes, they will provide a `requirements.txt` file containing a list of all the Python packages needed to run their code.

Rather than installing these packages individually, you can run:

```bash
python -m pip install -r requirements.txt
```

Other repositories may provide an `environment.yml` file, which tells Conda how to create an entire environment for you:

```bash
conda env create -f environment.yml
```

This saves us the trouble of figuring out which packages and versions we need ourselves.

---

## Working on the Lab Server

Most of our heavy computation (structure prediction, design runs, scoring) happens on the lab server rather than on a laptop. You connect to it over **SSH** (Secure Shell), which gives you a terminal on the server.

### Connecting with SSH

From a terminal, run:

```bash
ssh [eid]@[server].biosci.utexas.edu
```

Once connected, your terminal prompt changes, and every command you run now runs on the server, not on your laptop.

In VS Code, the **Remote - SSH** extension does this for you: click the green icon in the bottom-left corner, choose **Connect to Host**, and enter the same `[eid]@[rosalind or rossman].biosci.utexas.edu`. VS Code then opens the server's files in the normal file explorer, so you can edit files, open terminals, and drag and drop files to transfer them.

### Keeping jobs running after you disconnect

If you start a long job in an SSH terminal and your laptop sleeps or your connection drops, the job usually dies with it. **tmux** solves this by keeping a terminal session alive on the server.

```bash
tmux new -s myrun
```

Starts a new session named `myrun`. Start your job inside it. To leave the session running in the background, press `Ctrl+b`, release, then press `d` (this is called detaching). Later, you can come back with:

```bash
tmux ls
tmux attach -t myrun
```

`tmux ls` lists your sessions, and `tmux attach -t myrun` reconnects to the one you want.

### Checking the GPUs

The GPUs are shared, so check before you launch anything:

```bash
nvidia-smi
```

This shows each GPU, how much memory is in use, and which processes are using it. If a GPU is already busy, pick a free one. For many programs, you can choose by setting an environment variable before the command:

```bash
CUDA_VISIBLE_DEVICES=1 python my_script.py
```

Here `1` is the GPU number shown in `nvidia-smi`. Ask the lab about our norms for sharing GPUs and disk space.

---

## Can't I just have Claude do all of this?

Yes! But, humor me and try to understand the basics so we have some idea about what our agents are doing.

From here, we can use [Claude Code](https://claude.com/product/claude-code) or [ChatGPT Codex](https://chatgpt.com/download/). I prefer Claude, but take your pick.

When you open Claude desktop app, you will see a `</>` at the top left. This is Claude Code. Open it. If you have already cloned the repo you want to work in, click on choose folder and navigate to the folder that was downloaded (it should have the same name as the repo). From there, you can direct Claude to install dependencies and start runs with parameters that you set. If you have an inputs folder that you would like to add, put it at the root of the repo so it can easily be called. Same with outputs. You can also add an SSH connection by clicking choose environment and adding a new one via SSH.

### Giving Claude project context with CLAUDE.md

Claude Code reads a file named `CLAUDE.md` in the root of your project at the start of each session. Use it to tell Claude the things you would otherwise repeat every time, for example:

- What the project does and how the folders are organized
- Which conda environment to use
- The standard command for running your pipeline
- Rules, such as "never modify files in `data/raw/`" or "ask before deleting anything"

Keep it short and update it as the project changes.

---

## Prompting Tips and Common Failure Modes

### Prompting tips

- **Be specific about inputs and outputs.** "Run ProteinMPNN on `inputs/design.pdb` and write results to `outputs/`" works much better than "run ProteinMPNN."
- **State your parameters.** If a number matters (temperature, number of sequences, chains to design), give it explicitly instead of letting Claude choose.
- **Ask for a plan first.** For anything non-trivial, ask Claude to explain what it intends to do before it does it.
- **Start small.** Test on one structure or a handful of sequences before launching the full run.
- **Verify against something you know.** Run a case where you already know the answer, and check that the output makes sense.

### Common failure modes

- **Wrong or invented details.** Claude can use a flag, function, or package that does not exist, or one from a different version. Check against the repo's `README.md`.
- **Silently changed parameters.** Claude may choose or change a setting to get something working. Ask it to list every parameter it used.
- **Claiming success without checking.** "It worked" is not the same as correct output. Open the output files yourself.
- **Fixing the symptom, not the cause.** When something fails, Claude may work around the error instead of fixing it. Read the error message, and ask why it happened.
- **Running ahead of you.** Agents can chain many steps quickly. Ask Claude to stop and check in at important points.

---

## Working Safely with Agents

An agent can run commands, create files, and overwrite or delete things. A few habits keep that safe:

- **Read before you approve.** When Claude asks permission to run a command, read it. Be especially careful with anything containing `rm` (delete), `mv` (move or overwrite), or anything that touches a folder outside your project.
- **Work inside a Git-tracked folder.** Commit before big changes so you can always see and undo what happened.
- **Protect raw data.** Keep original data somewhere Claude is not working, or have a backup copy, and write results to a separate `outputs/` folder.
- **Use a folder you can afford to lose.** Open Claude Code in the specific project folder, not your entire home directory.
- **You are responsible for the result.** The agent does the typing, but you are responsible for the science. If you cannot explain what a step did, ask Claude to explain it before moving on.

---

## Data and Credentials Hygiene

### Keep secrets out of GitHub

API keys, tokens, passwords, and SSH keys should never be committed to a repo, even a private one. Use a `.gitignore` file in the root of your project to tell Git to skip them, plus any large or sensitive files:

```
.env
*.key
data/raw/
outputs/
weights/
```

Large files such as model weights and outputs generally do not belong in Git either.

### Be careful with unpublished data

Unpublished sequences, structures, and results may be sensitive. Before you share them with any AI tool or put them on a public repo, check with the lab or your institution about what is allowed.

---

## Reproducibility

A result is only useful if you can reproduce it later. For every important run, save:

- **The exact command** you ran, including all parameters. Ask Claude to write it to a text file or log.
- **The code version**, using the commit ID. You can print it with:

  ```bash
  git rev-parse HEAD
  ```

- **The environment**, using:

  ```bash
  conda env export > environment.yml
  ```

- **Random seeds**, when the program lets you set them.
- **Inputs alongside outputs**, in a folder named for the run, so you know which input produced which result.

> **Tip:** At the end of a session, ask Claude to write a short `run_log.md` summarizing what was run, with which parameters and which files were produced.

---

## Quick Reference

| Command | What it does |
|---|---|
| `pwd` | Print the current working directory |
| `ls` | List the contents of the current directory |
| `mkdir name` | Make a new directory |
| `cd name` | Move into a directory |
| `cd ..` | Move up to the parent directory |
| `git clone <url>` | Download a repository |
| `git status` | See which files changed |
| `git diff` | See exactly what changed |
| `git add .` and `git commit -m "message"` | Save your changes as a commit |
| `git pull` / `git push` | Download / upload changes |
| `git switch -c name` | Create a new branch |
| `conda create -n myenv python=3.11 pip` | Create an environment |
| `conda activate myenv` | Activate an environment |
| `conda deactivate` | Leave the current environment |
| `conda env list` | List all environments |
| `python -m pip install -r requirements.txt` | Install a repo's listed packages |
| `conda env create -f environment.yml` | Build an environment from a repo's file |
| `ssh your-username@server-address` | Connect to the lab server |
| `tmux new -s name` | Start a persistent session |
| `tmux attach -t name` | Reconnect to a session |
| `nvidia-smi` | Check GPU usage |