
## Setting Up Git and GitHub

### Configure Git with Your GitHub Credentials
First, introduce your email and username to your GitHub account by running:

```bash
git config --global user.name "YOUR_USERNAME"
git config --global user.email "YOUR_EMAIL"
```

### Create a New Repository on GitHub
1. Create a new repository from the GitHub web page of your account.

### Set Up SSH Keys
To authorize GitHub, it is recommended that you set up SSH keys on your PC and add them to your GitHub account. Please see the SSH keys subtitle below for instructions.

### Initialize a New Repository Locally and Push to GitHub
After setting up your SSH key as explained, follow the steps below to commit the changes and push them to GitHub:

#### To Create a New Repository on the Command Line
```bash
echo "# test3" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:USERNAME/YOURREPONAME.git
git push -u origin main
```
1. **`echo "# test3" >> README.md`**: Creates a `README.md` file with the text "# test3". This is typically done to initialize the repository with a readme file.
2. **`git init`**: Initializes a new Git repository in the current directory. This creates a `.git` folder to track all changes.
3. **`git add README.md`**: Adds the `README.md` file to the staging area.
4. **`git commit -m "first commit"`**: Commits the changes in the staging area with a message "first commit".
5. **`git branch -M main`**: Renames the current branch to `main`.
6. **`git remote add origin git@github.com:USERNAME/YOURREPONAME.git`**: Adds a remote repository called `origin` pointing to your GitHub repository.
7. **`git push -u origin main`**: Pushes the changes to the `main` branch of the remote repository and sets the upstream tracking for the `main` branch.

#### To Push an Existing Repository from the Command Line
```bash
git remote add origin git@github.com:USERNAME/YOURREPONAME.git
git branch -M main
git push -u origin main
```
1. **`git remote add origin git@github.com:USERNAME/YOURREPONAME.git`**: Adds a remote repository called `origin` pointing to your GitHub repository.
2. **`git branch -M main`**: Renames the current branch to `main`.
3. **`git push -u origin main`**: Pushes the changes to the `main` branch of the remote repository and sets the upstream tracking for the `main` branch.

Replace the placeholders written in capital letters:
- Replace `USERNAME` with your GitHub username.
- Replace `YOURREPONAME` with your repository name.

## SSH Keys

1. Generate an SSH key and add it to the SSH client. Refer to the link: [Generate SSH Key and Add to SSH Client](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).

2. Add the generated SSH key to your GitHub account. Refer to the link: [Add SSH Key to GitHub Account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).

3. Test your SSH connection with GitHub by following the link: [Test SSH Connection](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection).

## Essential Git Commands

### Basic Commands

```bash
git init                # Initializes a new Git repository in the current directory.
git clone <url>         # Creates a local copy of a remote repository.
git add <file>          # Adds changes in a file to the staging area.
git add .               # Adds all changes in the current directory to the staging area.
git commit -m "<message>"  # Commits changes from the staging area with a message.
git status              # Shows the current state of the working directory and the staging area.
git diff                # Shows the differences between the working directory and the staging area.
git log                 # Shows the commit history.
```

### Branching and Merging

```bash
git branch <branch_name>    # Creates a new branch.
git checkout <branch_name>  # Switches to an existing branch.
git branch -d <branch_name> # Deletes a local branch.
git merge <branch_name>     # Merges changes from one branch into the current branch.
git rebase <branch_name>    # Rebases the current branch onto another branch.
```

### Remote Repositories

```bash
git remote add <name> <url>  # Adds a remote repository.
git remote remove <name>     # Removes a remote repository.
git remote -v                # Lists all remote repositories.
git fetch <remote>           # Fetches changes from a remote repository.
git pull <remote> <branch>   # Fetches changes and merges them into the current branch.
git push <remote> <branch>   # Pushes changes to a remote repository.
```

### Other Useful Commands

```bash
git reset --hard HEAD   # Unstages all changes and discards all uncommitted changes.
git checkout -- <file>  # Discards changes in a specific file.
git stash               # Saves the working directory's state.
git stash pop           # Restores the most recently stashed changes.
git tag <tag_name>      # Creates a tag at the current commit.
git tag -d <tag_name>   # Deletes a tag.
```

### Additional Tips for Newcomers

- **Use Descriptive Commit Messages**: Write clear and concise commit messages to describe what changes were made and why.
- **Commit Frequently**: Make small, frequent commits. This makes it easier to track changes and revert if needed.
- **Branch Often**: Create branches for new features, bug fixes, or experiments. This keeps the main branch stable.
- **Learn Advanced Features**: Git has powerful features like rebasing, cherry-picking (applying a single commit from one branch to another), and interactive rebase (reordering and editing commits). These can be very useful for maintaining a clean project history.
- **Use `.gitignore`**: Create a `.gitignore` file to specify which files or directories Git should ignore. This keeps unnecessary files out of your repository.
- **Review Pull Requests**: If working in a team, review pull requests to ensure code quality and consistency.

### More Advanced Commands

```bash
git rebase -i HEAD~n          # Interactive rebase, allowing you to edit, reorder, and squash commits.
git cherry-pick <commit>      # Apply changes from a specific commit onto your current branch.
git bisect                    # A binary search to find the commit that introduced a bug.
git blame <file>              # Show who made changes to each line of a file and when.
```
