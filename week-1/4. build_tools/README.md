So, before starting any installation on my Linux machine, I had to install a package manager to handle and manage the installations of the packages we would be using.

Homebrew appeared to be a good option for Linux and Mac and that was what I used
https://brew.sh/

After the installation, we needed to add Homebrew to path so we used the docs
https://docs.brew.sh/Homebrew-on-Linux

and got the following command to do just that
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> ~/.bashrc

