So, before starting any installation on my Linux machine, I had to install a package manager to handle and manage the installations of the packages we would be using.

Homebrew appeared to be a good option for Linux and Mac and that was what I used
https://brew.sh/

After the installation, we needed to add Homebrew to path so we used the docs
https://docs.brew.sh/Homebrew-on-Linux

and got the following command to do just that
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> ~/.bashrc




I just noticed something o


I forked but pulling is only pulling my fork

By default, git pull only fetches from origin (your fork)—you must add the original repository as an upstream remote and pull specifically from upstream.

Why This Happens

When you clone your fork, Git automatically names your fork origin. It has no connection to the original repository you forked from unless you explicitly add it.

How to Fix It (3 Steps)

1. Add the original repository as upstream:bash
   git remote add upstream https://github.com
   Use code with caution.
   (Replace the URL with the link to the original repository, not your fork.)
2. Pull directly from upstream instead of origin:bash
   git pull upstream main
   Use code with caution.
   (Use master instead of main if the original repo's default branch is master.)
3. Push those pulled updates up to your fork on GitHub:

bash
git push origin main
Use code with caution.
(Tip: Going forward, always run git pull upstream main to grab new commits from the original project, then git push origin main to update your fork.)
If you run into any trouble, paste the output of git remote -v and I can give you the exact commands for your repository!

I started looking for a way to keep the thrree in sync 
I have the fork, a different banch for pr the three have to be in sync

To keep upstream, your fork's main, and your PR branch all in sync, pull from upstream into main, push main to your fork (origin), and then merge main into your PR branch.

The 3-Step Sync Workflow

(Make sure you have already added the original repo with git remote add upstream <ORIGINAL_REPO_URL>.)
1. Update your local main from upstream:bash
git checkout main
git pull upstream main
Use code with caution.
2. Push the updated main to your fork (origin):bash
git push origin main
Use code with caution.
(Now upstream/main, local main, and origin/main are 100% identical.)
3. Bring those updates into your PR branch and push it:bash
git checkout your-pr-branch
git merge main
git push origin your-pr-branch
Use code with caution.
(Replace your-pr-branch with your actual branch name. If you prefer a cleaner commit history without merge commits on your PR, use git rebase main and git push --force-with-lease origin your-pr-branch instead of git merge main.)

Quick Visual of the Flow

• upstream/main ➔ pull into ➔ local main
• local main ➔ push to ➔ origin/main (your fork)
• local main ➔ merge/rebase into ➔ your-pr-branch ➔ push to ➔ origin/your-pr-branch (updates your open PR automatically)