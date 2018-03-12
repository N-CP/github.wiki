
## **Working with GitHub**


**Prerequisites:**
1.	GitHub Account 
2.	GitBash

**Creating a repository on GitHub :**
	
After you create your repository on GitHub, you can customize its settings and content.

**About Repository:**

A repository is like a folder for your project. Your project's repository contains all of your project's files and stores each file's revision history.

You can create a new repository on your personal account or any organization where you have sufficient permissions.

1.	In the upper-right corner of any page, click +, and then click New repository.

<kbd>![git1](https://github.com/N-CP/github/blob/master/git1.png)</kbd>

2.	In the Owner drop-down, select the account you wish to create the repository on. Also type a name for your repository, and an optional description.

<kbd>![git2](https://github.com/N-CP/github/blob/master/git2.jpg)</kbd>

3.	You can choose to make the repository either public or private. Public repositories are visible to the public, while private repositories are only accessible to you, and people you share them with. Your account must be on a paid plan to create a private repository.
   	

**Cloning a Repository in GitHub**

When you create a repository on GitHub, it exists as a remote repository. You can clone your repository to create a local copy on your computer and sync between the two locations.

This procedure assumes you have already created a repository on GitHub, or have an existing repository owned by someone else you'd like to contribute to.

1.	On GitHub, navigate to the main page of the repository.

2.	Under the repository name, click Clone or download.

<kbd>![git3](https://github.com/N-CP/github/blob/master/git3.jpg)</kbd>

3.	In the Clone with HTTPs section, click to copy the clone URL for the repository.

<kbd>![git4](https://github.com/N-CP/github/blob/master/git4.jpg)</kbd>


4.	Open Git Bash.

5.	Change the current working directory to the location where you want the cloned directory to be made.

6.	Type git clone, and then paste the URL you copied in Step 2.

<kbd>![git5](https://github.com/N-CP/github/blob/master/git5.jpg)</kbd>

7.	Press Enter. Your local clone will be created.


<kbd>![git6](https://github.com/N-CP/github/blob/master/git6.jpg)</kbd>

8.	Copy your Files or Directories into clone directory to upload on github. Then go  inside your clone directory using cd command and add files or directories which you want to upload on github using below command. 

<kbd>![git7](https://github.com/N-CP/github/blob/master/git7.jpg)</kbd>

9.	git status is always useful:


<kbd>![git7](https://github.com/N-CP/github/blob/master/git8.jpg)</kbd>

10.You can commit whatever changes you have made in the file using following command. When you’re happy with your files, and have added the changes you want to commit to the staging area:

<kbd>![git9](https://github.com/N-CP/github/blob/master/git9.jpg)</kbd>

The -m flag is for the message (“added my github name”) on the commit – every
commit needs a commit message.

11.When you made a change on GitHub, it not only saved the change and committed the file at the same time, it also showed up right away in your GitHub repository. Here there is an extra step: we need to push the files to GitHub using following command.

<kbd>![git10](https://github.com/N-CP/github/blob/master/git10.jpg)</kbd>

**Check your GitHub Repository**

•	go to https://github.com/<your GitHub user name>/<your repository name>

•	check that your File or directory is uploaded or not.

12. Create new branch using following command

     $git checkout -b "branch name"

<kbd>![craetebranch](https://github.com/N-CP/github/blob/master/Capture.JPG)</kbd>

13. Change the current branch using following command

    $git checkout "branch name"

<kbd>![change](https://github.com/N-CP/github/blob/master/Capture1.JPG)</kbd>

14. List all branches present in your account use following command

    $git branch -a

<kbd>![list branch](https://github.com/N-CP/github/blob/master/Capture2.JPG)</kbd>

15. List remote branches using following command

    $ git branch -r

<kbd>![remotebranch](https://github.com/N-CP/github/blob/master/Capture3.JPG)</kbd>




