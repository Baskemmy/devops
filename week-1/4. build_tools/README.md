# Build Tools on My Ubuntu VM

Before I could install the build tools for the projects, I needed a package manager on Ubuntu. I chose Homebrew, which I had found while looking for an option that worked on Linux and macOS. I followed the [Homebrew installation guide](https://brew.sh/) and then the [Linux setup instructions](https://docs.brew.sh/Homebrew-on-Linux) to add it to my shell environment.

I added Homebrew to my current terminal session and saved the same setup command in `.bashrc` so it would be available in future terminals:

```bash
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> ~/.bashrc
```

Once `brew` was working, I used it to install the tools I needed. The Java and JavaScript folders contain the details of what I installed and the issues I ran into.

## Keeping my fork and branch in sync

While working through the fork and pull request workflow, I noticed that `git pull` was only updating from my fork. That made sense once I understood the remotes: `origin` points to my fork, while the original `Baskemmy/devops` repo needs its own `upstream` remote.

I started looking for a way to keep the original repo, my fork's `main`, and my PR branch in sync. This is the command I worked out to add the original repo as `upstream`:

```bash
git remote add upstream https://github.com/Baskemmy/devops.git
```

The sync sequence I worked out was to update local `main` from the original, push it to my fork, then merge `main` into my working branch and push that branch:

```bash
git switch main
git pull upstream main
git push origin main

git switch bask-ubuntu
git merge main
git push origin bask-ubuntu
```

That way, the changes flow from the original repository to my fork's `main`, and then into the branch I use for my pull request. The Java and JavaScript setup notes below record the tools I installed during this part of the work.

- [My Java setup](java/README.md)
- [My JavaScript setup](javascript/README.md)