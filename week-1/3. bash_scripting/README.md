# Showing My Git Branch in the Terminal

I wanted the Ubuntu terminal prompt to show more than just the current folder. I added a small Bash function to read the current Git branch, then included it in `PS1` so the branch appears beside the path whenever I am inside a repo.

I added this to my `~/.bashrc`:

```bash
parse_git_branch() {
  git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
}

export PS1='\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[01;33m\]$(parse_git_branch)\[\033[00m\]\$ '
```

With this in my prompt, I can see my username, machine, current folder, and Git branch while I work.