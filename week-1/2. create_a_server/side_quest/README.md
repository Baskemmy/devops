# Side Quest: Bringing Ubuntu Into the Repo

I was setting up my Ubuntu VM while still working on the project from my Windows PC. Then I thought: if this VM is supposed to feel like a different computer, why not treat it like a different contributor too? I decided to use Ubuntu as `bask-ubuntu` and practice working on the same GitHub repo from two environments.

The idea was for me to take screenshots and notes on Ubuntu, then use Windows to organize the main README files and explain what I had done. A little collaboration simulation, even though both contributors were still me.

## Getting Ubuntu ready

My Ubuntu machine didn't have Git, Snap, or VS Code set up yet. I opened the terminal, updated the package list, and installed Git:

```bash
sudo apt update
sudo apt install git
```

Then I followed the [Snapcraft instructions for installing VS Code on Ubuntu](https://snapcraft.io/install/code/ubuntu) to set up Snap and install VS Code. Once Snap was ready, I installed Code with:

```bash
sudo snap install code --classic
```

After that, I could open VS Code on Ubuntu and work with the same project files there.

![Ubuntu desktop with Visual Studio Code installed](images/Screenshot%20From%202026-11-26%2016-45-40.png)

## Pulling the project into Ubuntu

I opened the project in VS Code on Ubuntu and used its integrated terminal. The terminal prompt showed I was working as `bask` on the Ubuntu machine. I ran `git pull` to bring in the latest changes from the repo's `main` branch. It completed as a fast-forward and pulled the new server README and Ubuntu installation guide into the VM.

![VS Code open on Ubuntu](images/Screenshot%20From%202026-11-26%2016-54-04.png)

![Git pull bringing the project updates into Ubuntu](images/Screenshot%20From%202026-11-26%2016-54-20.png)

While figuring out which Git identity I was using, I searched for a `git whoami` command. The results showed me there isn't a built-in `git whoami`; Git identity is checked with `git config`, including `git config user.name` and `git config user.email`. That was another small thing I had to learn while setting up a second working environment.

![My search for how to check the active Git identity](images/Screenshot%20From%202026-11-26%2017-15-11.png)

## Making a fork for the other contributor

I created a fork of `Baskemmy/devops` under my other GitHub account. At the time, the account name was `emmabaskdigital-gif`, and I kept the repo name `devops`. I set the description to “Public repo documenting my DevOps journey” and left **Copy the main branch only** selected.

Lol, I thought I needed a new account so the work could show up as a pull request from the other side. I later realized a separate account wasn't required to open a PR on a public repo. I still wanted to keep this account for the exercise, though, so I could experience the workflow as two contributors.

![Creating my devops fork](images/Screenshot%20From%202026-11-26%2017-19-58.png)

I cloned the fork onto the Ubuntu VM, created a branch called `bask-ubuntu`, and used that branch for my changes. The PR screen shows the setup I was aiming for: the original repo's `main` branch as the base, and my fork's `bask-ubuntu` branch as the compare branch. GitHub showed that the branches could be merged automatically.

![Setting up the pull request from my fork](images/Screenshot%20From%202026-11-26%2017-41-14.png)

I titled the pull request **“Added the ubuntu cli screenshots to week-1/server_images_cli.”** The PR showed one commit and 14 changed files. I opened it, then merged it into `Baskemmy/devops:main`.

![The pull request before it was merged](images/Screenshot%202026-11-26%20174244.png)

![The open pull request in the repository](images/Screenshot%202026-11-26%20174203.png)

![The pull request successfully merged into main](images/Screenshot%20From%202026-11-26%2017-43-08.png)

## Renaming the account and fixing `origin`

After that, I changed the second GitHub account's username to `bask-ubuntu`. The copy of the repo already on Ubuntu still had the old account name in its `origin` URL, so I had to update the remote to point to the renamed fork.

I checked the existing remote first:

```bash
git remote -v
```

Then I changed `origin` to the same `devops` repo under the new username and checked it again:

```bash
git remote set-url origin https://github.com/bask-ubuntu/devops.git
git remote -v
```

LOLLLL, I had to enter that update three times. I kept forgetting that I hadn't shared my clipboard between Windows and Ubuntu for security reasons, so I was retyping the command on the Ubuntu machine each time.

![Comparing the original repo with my renamed bask-ubuntu fork](images/Screenshot%20From%202026-11-26%2018-14-51.png)

That last comparison also shows the screenshots being moved into this `side_quest/images` folder. GitHub listed three files as renamed without changes, so I had moved the images rather than editing their contents. That's how this side quest turned into part of the project documentation: Ubuntu was my second working environment, and the screenshots from that environment became the story I was writing from Windows.
