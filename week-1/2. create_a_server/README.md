# My First Cloud Server on Digital Ocean

After setting up the Ubuntu VM, I wanted to take the next step and create a server I could reach over the internet. This was not my first time going through the whole process: choosing a cloud server, connecting to it from my Ubuntu machine, and then using Windows and Ubuntu side by side to work with the same project. But it was the first time I would create a server without default SSH keys at time of server initialization (Though I added it later after creating the server as root user).

I used DigitalOcean for the server. I kept screenshots as I went, so this is the story of what I actually did and what I ran into.

## 1. Getting started in DigitalOcean

I signed in to DigitalOcean and opened the **Create Droplet** page. At first, the page showed a San Francisco plan with 2 CPUs and 4 GB of RAM at $24 per month. That was more than I needed for this practice server, so I changed the configuration before creating anything. DigitalOcean also asked me to add a payment method before it would let me continue.

![DigitalOcean dashboard](server_images_digital_ocean/Screenshot%202026-11-26%20042954.png)

![My first Droplet plan selection and payment prompt](server_images_digital_ocean/Screenshot%202026-11-26%20043052.png)

## 2. Choosing a smaller Droplet

I selected Ubuntu **24.04 LTS x64** and changed the region to London. For this exercise, I chose a Basic, regular plan with **1 vCPU, 512 MB RAM, and a 10 GB disk**. The displayed estimate was **$4 per month**. Once I added a payment method, DigitalOcean let me create the Droplet.

The Droplet was named `ubuntu-s-1vcpu-512mb-10gb-lon1` and placed in my `first-project` project (I didn't have the strength to rename anything so I just kept to the defaults... My costs were ticking with time and I had on $5 to experiment with...). Well, that aside, I waited for its status to become active, then opened the networking page to find the connection details.

![The selected London Ubuntu plan and estimated cost](server_images_digital_ocean/Screenshot%202026-11-26%20150721.png)

![DigitalOcean creating the Droplet](server_images_digital_ocean/Screenshot%202026-11-26%20150801.png)

![Droplet networking details and first SSH connection prompt](server_images_digital_ocean/Screenshot%202026-11-26%20150925.png)

## 3. Connecting from Ubuntu

On Ubuntu, I already had an SSH key in my `.ssh` folder. I used that key to connect to the server as `root`. The first SSH connection asked me to confirm the server's host key; after accepting it, I got the Ubuntu server login message and a root shell.

From Ubuntu Terminal, the command I used was:

```bash
ssh -i .ssh/id_rsa root@SERVER_PUBLIC_IP
```

I checked the server's `.ssh` directory and opened `authorized_keys` in Nano, then exited the remote session. The screenshots show the server session, the key files on my Ubuntu machine, and the connection closing when I logged out.

![First terminal view of the server session](server_images_cli/Screenshot%20From%202026-11-26%2016-08-33.png)

![SSH key files in my Ubuntu account](server_images_cli/Screenshot%20From%202026-11-26%2016-09-29.png)

![Checking authorized_keys on the server](server_images_cli/Screenshot%20From%202026-11-26%2016-10-08.png)

![SSH session opened from Ubuntu](server_images_cli/Screenshot%20From%202026-11-26%2016-14-17.png)

![Ubuntu server login and system information](server_images_cli/Screenshot%20From%202026-11-26%2016-14-27.png)

![Checking files in the server home directory](server_images_cli/Screenshot%20From%202026-11-26%2016-14-44.png)

![Logging out of the SSH session](server_images_cli/Screenshot%20From%202026-11-26%2016-14-53.png)

I tried to connect again afterwards, but that attempt was refused. So, I had a successful login in one session and a failed reconnect in another; This was because I had already deleted the droplet to save costs as the test was completed.

![SSH reconnect refused](server_images_cli/Screenshot%20From%202026-11-26%2016-17-23.png)

## 4. Preparing Ubuntu for my project

After I was done with my tests on the server, I was also finishing the Ubuntu VM that I planned to use as my Linux workstation. I tried `git` and found it wasn't installed yet, so I installed it with `apt`:

```bash
sudo apt update
sudo apt install git
```

I also wanted VS Code on Ubuntu. Snap was already installed, so I updated the package list and installed VS Code as a classic Snap:

```bash
sudo apt update
sudo snap install code --classic
```

The install completed successfully. Then I went into my `devops` folder and opened it in VS Code with `code .`.

![Installing Git on the Ubuntu VM](server_images_cli/Screenshot%20From%202026-11-26%2016-20-37.png)

![Installing Snap and VS Code, then opening the devops folder](server_images_cli/Screenshot%20From%202026-11-26%2016-40-59.png)

## 5. Working from Windows and Ubuntu

This was the part I was aiming for: Windows and Ubuntu open side by side, both working with the `devops` repository. I used `git pull` in the Ubuntu terminal to bring in the latest changes, and the terminal showed the README and side-quest installation notes updating in the Linux copy.

![Windows and Ubuntu VS Code sessions with the repository](server_images_cli/Screenshot%20From%202026-11-26%2016-46-20.png)

## 6. Cleaning up the Droplet

I checked the active Droplet and opened **Actions > Destroy** when I was finished testing. DigitalOcean showed a warning that destroying it would permanently erase its data and asked me to type the Droplet name to confirm. This screenshot shows the confirmation screen, not proof that I completed the final destroy action, so I still need to verify the Droplet is gone in my DigitalOcean account to avoid leaving a billable server running.

![Active Droplet and the destroy confirmation screen](server_images_digital_ocean/Screenshot%202026-11-26%20161525.png)

![Droplet destruction confirmation warning](server_images_digital_ocean/Screenshot%202026-11-26%20161617.png)

## What I learned

Creating the server was only one part of the exercise. I also had to think about the size and monthly cost, understand how the public server could be reached, and get my local Ubuntu environment ready to work with the project. Having Windows and Ubuntu open at the same time made the separate-machine idea feel much more real.

> **Notes:** Some screenshots show the Droplet's public IP address and SSH host-key details. Lol this was done on purpose. The machine does not exist again, so good luck trying to hack or connect to it.
