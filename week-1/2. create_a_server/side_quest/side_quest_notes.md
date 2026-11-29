# Side Quest: Ubuntu as My Second Contributor

## The idea

I was still working on Windows while I finished setting up my Ubuntu VM. Then it struck me: if Ubuntu is supposed to act like a new computer, why not treat it like a different user managing the code too? I decided to use `bask-ubuntu` as the Ubuntu-side contributor and practice working on the same GitHub repo from both environments.

My plan was to take screenshots and notes on Ubuntu, then use Windows to organize the main README files and write explanations from those screenshots. It was my little attempt at simulating collaboration on one repo.

## Setting up Ubuntu

The Ubuntu machine didn't have Git, Snap, or VS Code ready. I opened the terminal and installed Git:

```bash
sudo apt update
sudo apt install git
```

Then I followed the [Snapcraft instructions for installing VS Code on Ubuntu](https://snapcraft.io/install/code/ubuntu) to set up Snap and VS Code. Once Snap was available, I installed Code with:

```bash
sudo snap install code --classic
```

I opened the repo in VS Code on Ubuntu and ran `git pull` from its integrated terminal. The terminal showed a fast-forward update from `Baskemmy/devops` on `main`, bringing in the new server README and `side_quest/installation.md`.

While getting oriented, I searched for a `git whoami` command. I learned that Git doesn't have that command built in; the search results pointed to `git config user.name` and `git config user.email` for checking the identity configured for a repo.

## Forking and opening my PR

I created a fork of `Baskemmy/devops` in my second GitHub account. The account was initially named `emmabaskdigital-gif`; I kept the repo name `devops`, described it as “Public repo documenting my DevOps journey,” and left **Copy the main branch only** selected.

Lol, I thought I needed a new account so I could see the pull request process from the other side. I later realized I could have forked the public repo from my usual account, but I kept the second account for the collaboration exercise.

I cloned the fork onto Ubuntu and worked on a branch called `bask-ubuntu`. On GitHub, I compared that branch against `Baskemmy/devops:main` and opened the PR with the title **“Added the ubuntu cli screenshots to week-1/server_images_cli.”** GitHub showed one commit, 14 files changed, and that the branches could be merged automatically. I submitted the PR and it was merged into the original repo's `main` branch.

## Renaming the account and updating `origin`

After the PR, I changed the second account's username to `bask-ubuntu`. The repo already cloned on Ubuntu still had the old username in its `origin` remote, so I checked the remote:

```bash
git remote -v
```

Then I pointed `origin` at the fork under the new username and checked it again:

```bash
git remote set-url origin https://github.com/bask-ubuntu/devops.git
git remote -v
```

LOLLLL, I had to enter that update three times. I kept forgetting that I hadn't shared my clipboard between Windows and Ubuntu for security reasons, so I had to retype the command on the Ubuntu machine each time.

When I compared the renamed fork with the original repo, GitHub showed three image files moved into `side_quest/images` with no content changes. Those are the screenshots I used to tell this story.