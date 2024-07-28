First introduce your e-mail and username to your Github account by:
* git config --global user.name "YOUR_USERNAME"
* git config --global user.email "YOUR_EMAIL"

Then create a new repository from the GitHub web-page of your account. 

In order to authorize GitHub it is recommended that you set up SSH Keys to your PC and add it your GitHub account. Please see SSH KEYs subtitle below.

After setting up your SSH key as explained, follow the steps below (which will be shown you once you created a repo on GitHub) to commit the changes and to push them:

To create a new repository on the command line
* echo "# test3" >> README.md
* git init
* git add README.md
* git commit -m "first commit"
* git branch -M main
* git remote add origin git@github.com:USERNAME/YOURREPONAME.git
* git push -u origin main

or to push an existing repository from the command line
* git remote add origin git@github.com:USERNAME/YOURREPONAME.git
* git branch -M main
* git push -u origin main

Please change the places written with capital letters, USERNAME with your github name and YOURREPONAME with your repository name.


**SSH KEYS**
- One should generate SSH Key and add it the ssh client. Useful link for this is [GenerateSSHKeyAndAddSSHClient](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#adding-your-ssh-key-to-the-ssh-agent)

- Then add it to your GitHub account as explained here : [AddSSHKeyToGitHubAccount](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

- Now, test your ssh connection with GitHub [TestSSHConnection](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection) 