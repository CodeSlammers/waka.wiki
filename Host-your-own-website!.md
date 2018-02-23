# Get your own website!

### Sign ups for Student Developer pack
Get your student developer pack at [education.github.com/pack](education.github.com/pack). This will be used to give you $50 credit on DigitalOcean, a web hosting company.

Next, sign up at DigitalOcean as well (preferred using your Southeastern email). Note that DigitalOcean will require your credit card information for sign up. Then use the credit from GitHub Student developer pack for DigitalOcean in DigitalOcean's website.

### Generate SSH keys
Passwords suck. You need to remember them. Using the same password in multiple sites is risky, so try to use as few passwords as possible. Well, you're in luck now because we can use SSH keys to treat your laptop itself as an authenticated device, thereby eliminating a necessity for a password (although you can still use password).

More reading on [SSH keys](https://www.ssh.com/ssh/public-key-authentication)

#### How to create a SSH keypair:
* Launch Git Bash/terminal.
* Type `ssh-keygen`
* Hit enter for a couple of times. After that, you'll be shown an output like below:

<img src="https://i.imgur.com/IKzCFNY.png" alt="Screenshot of `ssh-keygen`" width="60%" />

If you get an output like that, you're good to go!

### Create a droplet in DigitalOcean
A droplet is (usually) a Linux machine. To run your website, there needs to be web server running on a certain computer, which needs to be powered on 24/7. So, we'll create a Linux droplet in DigitalOcean with the following configuration: 
  - One-click apps
  - LAMP on 16.04 (Linux, Apache, MySQL, PHP running on Ubuntu Linux 16.04)
  - Choose 1 GB, 1 vCPU, 25GB SSD for **$5/month**

**Note:** Don't forget to add your SSH key! In order to do so, follow these instructions:
* Click on the "New SSH key" on the Droplet creation page. It will ask for your public key.
* Copy your public key for the SSH keypair. This is the entire content of your `$home_directory$/.ssh/id_rsa.pub` file. The easiest way to copy the file contents is by running `clip < ~/.ssh/id_rsa.pub` in Git Bash (or `pbcopy < ~/.ssh/id_rsa.pub` in macOS).
* Then paste your public key in the "SSH key content" textarea. 
* Give it a name, say, `my own laptop`.

Now you might want to give a proper hostname, but this will not matter too much.

Finally, you may press the "CREATE" green button! Your web server will be ready in minutes!

> Note that you're being charged hourly for your droplet. Even if you forget about this site in a year, DigitalOcean won't forget to suck money out of your credit card. You can prevent it from doing so by destroying the droplet anytime.

## SSH'ing into the server
After your droplet is ready, you will need to access it, and run the tools required for our Python web server. 

We'll need to gain "root access" to the server (This is like gaining administrator privileges in Windows). Do do that, you'll need to note the IP address of your newly created droplet. The IP and other server information is visible on [this page](https://cloud.digitalocean.com/droplets).

To gain root access, run the following script in Git Bash.
    ssh root@<ip_address>

If it prompts you with something like "The authenticity of host <ip_address> can not be established", just type `yes` in `bash`. Then your prompt will change to something else like this:

<img src="https://i.imgur.com/LuQsBrG.png" width="60%" />

Notice the pound sign (`#`) at the end of the line. It means you are logged in `root`, aka, God. You can do whatever you want to the server now. 

More reading on [root access](http://www.linfo.org/root.html).

## Taking care of things
First, we'll need to change the password. Run `passwd`, and it will ask you for a new UNIX password (twice). You'll need to remember this password for the next step.

## Creating a MySQL database
We'll now configure MySQL for use in our project. Run the following command:
```bash
mysql_secure_installation
```
>If `mysql_secure_installation` is giving you trouble, you might want to follow [this page](Fixing-%60mysql_secure_installation%60-error).

## Install necessary packages
We'll begin by updating all the package information in the system. Do this by running:
```bash
sudo apt-get update
```

And we'll now install necessary packages:
```bash
sudo apt-get install python3-pip -y
sudo apt-get install libmysqlclient-dev -y
```

## Setup project
1. Now, we're going to clone the project repository. To do so, run the following command:
```bash
git clone <your_respository_url>.git --depth=1 my_project
```
>Note: `git` comes preinstalled on almost all Linux distros. That's because everyone loves `git`. That removes the hassle of downloading git scm or any other stuff in Linux systems.

2. Get inside our newly-cloned repository directory using `cd my_project`.
3. Install the requirements. To do so, run the following:
```bash
python3 -m pip install -r requirements.txt
```
>Note: We're going to be typing `python3` instead of `python`. This is because the default version of Python in Ubuntu is 2.7, but our code only runs on Python versions >3.
