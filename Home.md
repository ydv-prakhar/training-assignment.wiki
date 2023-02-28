# Introduction to Git and GitHub
Git is a distributed version control system that allows developers to manage and track changes made to their code over time. 

GitHub is a web-based platform that provides hosting for Git repositories, as well as a range of collaboration tools for developers.

It is used for:

* Tracking code changes
* Tracking who made changes
* Coding collaboration

![GitHub logo.png](https://static.javatpoint.com/tutorial/github/images/github-tutorial.png)
## Why use GitHub?

* You can attract the recruiter by showing off your work. If you have a profile on GitHub, you will have a higher chance of being recruited.
* You can work remotely from anywhere in the world.
* You can see the full history of your project.
* You can revert to earlier versions of a project.


## Getting Started with Git and GitHub
### 1. Configuration - Git config

Before you can start using Git, you need to configure it with your name and email address. This can be done using the **'git config'** command. 

For example, to set your name and email, run the following commands:

> `git config --global user.name "Prakhar Yadav"`

 > `git config --global user.email "yadavprakhar1809.com"`

![Git Config username](https://user-images.githubusercontent.com/94234354/221547430-f1525d96-2fbb-4393-bdad-798002145f46.png)


![git config user-email](https://user-images.githubusercontent.com/94234354/221548108-07b051f6-4ed6-4ee3-8f0a-12e5751ca452.png)

### 2. Repository
A Git repository is a collection of files and folders that are tracked by Git. To create a new repository, use the 'git init' command.

 For example:

> `git init my-repo`


![Git Init](https://user-images.githubusercontent.com/94234354/221548330-ecbaf238-9953-46a6-9860-827755ce65c6.png)


This creates a new repository called **'my-repo'**.
### 3. Commit
A commit is a snapshot of your repository at a specific point in time. To make a commit, you need to first stage your changes using the **'git add'** command, and then run the **'git commit'** command. 

For example:

> `git add myfile.txt`

![Git Add](https://user-images.githubusercontent.com/94234354/221548487-014459a2-05d6-450c-8b52-f8cb6f594058.png)


> `git commit -m "Added a new file"`

![Git Commit](https://user-images.githubusercontent.com/94234354/221548527-64b6efd1-a6b9-4228-a3b1-80d5432dbbb9.png)


### 4. Stages of a file
Files in a Git repository can have one of four stages: untracked, staged, tracked, or modified/dirty.

* Untracked: a file that has been added to the repository, but not yet staged.

* Staged: a file that has been added to the staging area, ready to be committed.

* Tracked: a file that has been committed to the repository.

* Modified/Dirty: a file that has been changed since the last commit.
### 5. .gitignore
The **'.gitignore'** file is used to tell Git which files and directories to ignore when committing changes. 

This is useful for excluding files like log files or build artifacts. 

To create a **'.gitignore'** file, simply create a new file in the root directory of your repository with the name **'.gitignore'**.

### 6. Diffing
The **'git diff**' command is used to view the changes made to a file between two commits. 

For example, to see the changes made to **'myfile.txt'** since the last commit, run the following command:

> `git diff HEAD myfile.txt`
### 7. Branching
Branching is the process of creating a new line of development in a Git repository. This allows you to work on new features or bug fixes without affecting the main branch. 

To create a new branch, use the **'git branch'** command.

 For example:

> `git branch feature-branch`
### 8. Log Command
The **'git log'** command is used to view the commit history of a repository. 

![Git branch](https://user-images.githubusercontent.com/94234354/221551299-f55b4a17-6314-4f74-8b74-88e48e6257e0.png)


For example, to view the commit history of the current branch, run the following command:

> `git log
`

![Git log](https://user-images.githubusercontent.com/94234354/221549426-c2c0ec7d-a0fb-4bd4-9d27-222ff8a348d2.png)


### 9. Reset and Revert
The '**git reset'** command is used to undo changes made to a repository. This can be done by resetting the repository to a previous commit. 

The **'git revert'** command, on the other hand, creates a new commit that undoes the changes made in a previous commit.

### 10. Chery Pick
The **'git cherry-pick'** command is used to apply a single commit from one branch to another.

 For example, to apply the changes from commit **'abc123'** to the current branch, run the following command:

> `git cherry-pick abc123
`
### 11. Merge Conflicts
Merge conflicts occur when two different branches have made changes to the same file. Git will highlight the conflicts and allow you to resolve them manually.
### 12. Stashing
Stashing allows you to save changes that are not yet ready to be committed. 

You can use the **'git stash'** command to stash your changes and then retrieve them later using the **'git stash apply'** command.
### 13. Remote
A remote is a reference to a Git repository that is hosted on a remote server. 

You can add a remote using the following command:

> `git remote add origin <remote-url>`
### 14. Pull & Push
Pulling and pushing are two essential Git commands that allow you to update your local repository with changes made by others, as well as to share your own changes with others.
#### Pull
To pull changes from a remote repository, use the following command:


> `git pull`

This will download and merge any changes made to the repository since the last time you pulled or cloned it.
#### Push
To push changes to a remote repository, use the following command:

> `git push`

This will upload any changes you've made to the repository since the last time you pulled or cloned it.
### 15. GitHub & GitLab
GitHub and GitLab are both web-based Git repositories that offer various features for managing and collaborating on code.

#### GitHub
GitHub is a popular web-based Git repository that offers a wide range of features for managing and collaborating on code. You can create repositories, manage issues and pull requests, and even host static websites.

#### GitLab
GitLab is another web-based Git repository that offers a range of features similar to GitHub. It is known for its powerful continuous integration and deployment tools, as well as its built-in project management tools.
### 16. Merge Request
A merge request is a request to merge changes made in a branch into another branch. It is commonly used when working in a team, to review and approve changes made by other team members before they are merged into the main branch.


To create a merge request, go to the repository's website and create a new branch. Make your changes to the code, then create a new merge request from the branch you made the changes on to the branch you want to merge the changes into.
### 17. Pull Request
Pull requests let you tell others about changes you've pushed to a branch in a repository on GitHub. 

Once a pull request is opened, you can discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch.
### 18. Forking
Forking a repository is a way to create a personal copy of someone else's repository on GitHub. It allows you to experiment with the code without affecting the original repository. 
#### Here's how to fork a repository:

* Go to the repository you want to fork on GitHub.
* Click the "Fork" button in the upper right corner of the page.
*Wait for the forking process to complete.

You now have a personal copy of the repository on your GitHub account. You can clone it to your local machine and make changes just like any other repository. If you want to contribute your changes back to the original repository, you can create a pull request as described in the previous section.
#### How to get this cloned repository to your local machine:
* Go to your forked repository on GitHub and click the "Clone or download" button.
* Copy the URL of the repository.
* Open Git Bash (for Windows users) or the terminal (for MacOS or Linux users) and navigate to the directory where you want to clone the repository.
* Type the following command:

> `git clone <the-forked-repository-url-you-copied>`

You now have a local copy of the forked repository that you can make changes to and push back to your fork on GitHub.
