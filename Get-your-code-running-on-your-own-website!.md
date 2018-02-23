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