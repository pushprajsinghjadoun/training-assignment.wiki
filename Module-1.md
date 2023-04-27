# Git Command:



# Git config:

- git config:
<br>


The git config command is a convenience function that is used to set Git configuration values on a global or local project level. These configuration levels correspond to .gitconfig text files. Executing git config will modify a configuration text file.

- git config levels:
1. `--local`

git config will write to a local level if no configuration option is passed. Local level configuration is applied to the context repository git config gets invoked in.
<br> <br>
2. `--global`
<br> <br> 
Global level configuration is user-specific, meaning it is applied to an operating system user.
<br> <br>
3. `--system`
<br>

System-level configuration is applied across an entire machine. This covers all users on an operating system and all repository.
<br> <br>

### To setup username and email
<br>

`git config --global user.name "YOUR USERNAME"`
<br>
`git config --global user.email "YOUR EMAIL"`


# Repository

* What is Repository

Repositories in git contain a collection of files of various different versions of a Project. These files are imported from the repository into the local server of the user for further updations and modifications in the content of the file. Version Control System is used to create these versions and store them in a specific place termed a repository

* how to create repository

To create a repository, first visit github and login with your account then on home page you can see the `new` button , this button create a new repository as you can see in below image 
<br>
<br>
![Screenshot 2023-02-15 153710](https://user-images.githubusercontent.com/58342922/218997888-ee16e688-9c31-4268-a11b-55c91d547f6d.png)

* How to setup repository in command line

we can locally setup repository on our system and easily maintain repository, this can we achieved with the help of following command

```
echo "# test" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/pushprajsinghjadoun/test.git
git push -u origin main
```

# Commit

* What is Commit 

The git commit command captures a snapshot of the project's currently staged changes. Committed snapshots can be thought of as “safe” versions of a project—Git will never change them unless you explicitly ask it to. Prior to the execution of git commit, The git add command is used to promote or 'stage' changes to the project that will be stored in a commit. These two commands git commit and git add are two of the most frequently used.


* Command to commit

`git commit -m "YOUR COMMIT HERE"`

<br>

![image](https://user-images.githubusercontent.com/58342922/219003503-d5bf90eb-a419-4e1e-b232-dca0ac125588.png)


# Stages of a file - Untracked, Staged, Tracked & Modified/Dirty

* Untracked file

any files in your working directory that were not in your last snapshot and are not in your staging area When you first clone a repository, all of your files will be tracked and unmodified because Git just checked them out and you haven't edited anything

* Staged file


Staged files are files that are ready to be committed to the repository you are working on


* Tracked file

Tracked files are files that were in the last snapshot, as well as any newly staged files; they can be unmodified, modified, or staged. In short, tracked files are files that Git knows about


* Modified file

As you edit files, Git sees them as modified, because you've changed them since your last commit. As you work, you selectively stage these modified files and then commit all those staged changes, and the cycle repeats


# .gitignore


The . gitignore file tells Git which files to ignore when committing your project to the GitHub repository. gitignore is located in the root directory of your repo.

Here are some examples of patterns you can use in a `.gitignore` file:

1. Ignore a specific file: `filename.txt`
2. Ignore all files with a certain extension: `*.log`
3. Ignore all files in a directory: `dirname/`
4. Ignore all files in a directory and its subdirectories: `dirname/**`
5. `!` is used to negate a pattern in a .gitignore file.

# Diffing

Diffing is a function that takes two input data sets and outputs the changes between them. git diff is a multi-use Git command that when executed runs a diff function on Git data sources. These data sources can be commits, branches, files and more

* Command for diffing
<br>

for untracked file

`git diff "FILENAME"`

for staged file

`git diff --staged "FILENAME"`

* Screenshot attached for this command

![image](https://user-images.githubusercontent.com/58342922/219008050-31a32172-2d7e-408b-aa25-5f3bf7c9baad.png)

# Branching
 
In Git, branches are a part of your everyday development process. Git branches are effectively a pointer to a snapshot of your changes. When you want to add a new feature or fix a bug—no matter how big or how small—you spawn a new branch to encapsulate your changes

* To create a new Branch 

`
git branch mybranchname
`

* To delete the branch

`git branch -d "BRANCH NAME"`

* To list all the branch 
`
git branch
`

![image](https://user-images.githubusercontent.com/58342922/219010273-7385124c-1d45-43e6-8691-92b7e09306e3.png)

* To Switch from one branch to another branch

`
git branch checkout "BRANCH NAME"
`

![image](https://user-images.githubusercontent.com/58342922/219010765-f8278cac-a3bc-4c96-8a79-5113e902f706.png)


# Log command


The git log command is used to view the history of committed changes within a Git repository. Each set of changes made by a developer is recorded as a commit in Git

* Log command

`
git log
`

* Screenshot

![image](https://user-images.githubusercontent.com/58342922/219012073-31fd0c51-4e0d-4bac-b897-d6b44b37a6c8.png)

* To show the commit history in a short form

```
git log --oneline
```

![image](https://user-images.githubusercontent.com/58342922/219022817-b3eeff28-a9fb-4945-8e63-fc11bffd0771.png)




* To view the commit history for a specific branch

```
git log <branch-name>

```

* To view the commit history for a specific file

```
git log <file-name>

```

* To view the commit history for a specific date range

```
git log --since=<start-date> --until=<end-date>

```


# Reset and Revert

* Reset


git reset is a powerful command that is used to undo local changes to the state of a Git repo. Git reset operates on "The Three Trees of Git". These trees are the Commit History ( HEAD ), the Staging Index, and the Working Directory. There are three command line options that correspond to the three trees

* Command to Reset

`git reset "FILENAME"`

* Command to Reset all the staging file

`git reset --mixed OR git reset`

* Revert


The git revert command is a forward-moving undo operation that offers a safe method of undoing changes. Instead of deleting or orphaning commits in the commit history, a revert will create a new commit that inverses the changes specified. Git revert is a safer alternative to git reset in regards to losing work.

* Revert Command

`
git revert "comment SHA"
`

<br>
now press ECS key and write :wq and press enter

![image](https://user-images.githubusercontent.com/58342922/219022800-ae14b99b-0d57-415f-928e-b29e3a683b68.png)

<br>





# Cherry Pick

* Cherry Pick


git cherry-pick is a powerful command that enables arbitrary Git commits to be picked by reference and appended to the current working HEAD. Cherry picking is the act of picking a commit from a branch and applying it to another. git cherry-pick can be useful for undoing changes

* Command 

`
git cherry-pick "Comment SHA"
`

![image](https://user-images.githubusercontent.com/58342922/219025386-0f2ddad0-a7b5-49bd-9565-3b4ab99ea3aa.png)

# Merge conflicts


Git can handle most merges on its own with automatic merging features. A conflict arises when two separate branches have made edits to the same line in a file, or when a file has been deleted in one branch but edited in the other. Conflicts will most likely happen when working in a team environment.

<br>

When we work with more than 1 branch and when we try to merge this changes to main branch and their is difference in content then their is problem occurred merge conflict because their is difference in content of both the branch


# Stashing

* Stashing


git stash temporarily shelves (or stashes) changes you've made to your working copy so you can work on something else, and then come back and re-apply them later on. Stashing is handy if you need to quickly switch context and work on something else, but you're mid-way through a code change and aren't quite ready to commit.


* Command

`git stash`


![image](https://user-images.githubusercontent.com/58342922/219029960-7a92aadc-1982-42d8-aa45-3d9f1d5994db.png)




* To apply git stash 

`git stash apply `



![image](https://user-images.githubusercontent.com/58342922/219030486-0c02237b-1999-4002-abbc-aefd74a39f8f.png)

* To list the stash

`
git stash list
`

* To apply particular stash

` git stash apply "stash list index"`


* To add comment on stash 

`git stash push -m "COMMENT" `

* To drop stash

`git stash drop "list index"`


# Remote

Remote repositories are versions of your project that are hosted on the Internet or network somewhere. You can have several of them, each of which generally is either read-only or read/write for you.

* This command authorizes you to create, view, and delete connections to other repositories present in the system

* Listing remote repositories

```
git remote
```
* Adding a remote repository

```
git remote add <name> <url>
```

* Renaming a remote repository

```
* git remote rename <old-name> <new-name>

```

Removing a remote repository

```
git remote remove <name>
```

Showing details of a remote repository

```
git remote show <name>
```

# Pull & Push

* Pull

The git pull command is used to fetch and download content from a remote repository and immediately update the local repository to match that content. Merging remote upstream changes into your local repository is a common task in Git-based collaboration work flows. The git pull command is actually a combination of two other commands, git fetch followed by git merge. In the first stage of operation git pull will execute a git fetch scoped to the local branch that HEAD is pointed at. Once the content is downloaded, git pull will enter a merge workflow. A new merge commit will be-created and HEAD updated to point at the new commit.


* Command

`git pull <remote>`


Fetch the specified remote’s copy of the current branch and immediately merge it into the local copy. This is the same as git fetch ＜remote＞ followed by git merge origin/＜current-branch＞.



* Push

The git push command is used to upload local repository content to a remote repository. Pushing is how you transfer commits from your local repository to a remote repo. It's the counterpart to git fetch, but whereas fetching imports commits to local branches, pushing exports commits to remote branches. Remote branches are configured using the git remote command. Pushing has the potential to overwrite changes, caution should be taken when pushing

* Command

`git push <remote> <branch>`

`git push <remote> --force`

`git push <remote> --all`


# GitHub 

GitHub is a for-profit company that offers a cloud-based Git repository hosting service. Essentially, it makes it a lot easier for individuals and teams to use Git for version control and collaboration.  GitHub’s interface is user-friendly enough so even novice coders can take advantage of Git. Without GitHub, using Git generally requires a bit more technical savvy and use of the command line.  GitHub is so user-friendly, though, that some people even use GitHub to manage other types of projects – like writing books.  Additionally, anyone can sign up and host a public code repository for free, which makes GitHub especially popular with open-source projects.  As a company, GitHub makes money by selling hosted private code repositories, as well as other business-focused plans that make it easier for organizations to manage team members and security. We utilize Github extensively at Kinsta to manage and develop internal projects.


# GitLab

The main benefit of using GitLab is that it allows all the team members to collaborate in every phase of the project. GitLab offers tracking from planning to creation to help developers automate the entire DevOps lifecycle and achieve the best possible results. More and more developers have started to use GitLab because of its wide assortment of features and brick blocks of code availability.


# Difference between GitHub and GitLab


| Parameters      | GitLab | GitHub     |
| :---        |    :----:   |          ---: |
| Developed by     |  GitLab was developed by Dmitriy Zaporozhets and Valery Sizov.      | GitHub was developed by Chris Wanstrath, Tom Preston-Werner, P. J. Hyett, and Scott Chacon.   |
|  Open-sourced  |   GitLab is open-source for community edition.    | GitHub is not open source.     | 
| Public Repository      |   It allows users to make public repository.     | It allows users to have unlimited free repository.   |
|Private Repository   | GitLab also provides free private repository.        | GitHub allows users to have free private repository but with a maximum of three collaborators.      |
| Navigation      | GitLab provides the feature of navigation into the repository.       | GitHub allows users to navigate usability.  |
| Project Analysis  | GitLab provides user to see project development charts.       | GitHub doesn’t have this feature yet but they can check the commit history.      |


# Merge Request

A merge request is simply a request from a user to merge their code from one branch to another, typically to the master branch. Like the Git pull request, the Git merge request allows the team members to discuss the suggested changes and merges, offering feedback and possibly adding new commits to make the process smoother.

Git merge requests (MR) are the foundation of the GitLab version control platform. They are called merge requests because their final action is merging the branch with the main feature branch.

Git merge combines changes into one consistent tree, just one part of what Git pull does. Remember, Git pull requests entail combining the changes into one tree and downloading the source code as well.

* The Difference Between a Pull Request vs. Merge Request

A Git pull request is essentially the same as a Git merge request. Both requests achieve the same result: merging a developer’s branch with the project’s master or main branch. Their difference lies in which site they are used; GitHub uses the Git pull request, and GitLab uses the Git merge request.

Both requests encourage collaboration among team members. Git pull and Git merge both ask the receivers to check out the suggested branch merge, and prompt them for feedback and possible commits


# Pull Request

Pull requests are a GitHub and Bitbucket-specific feature that offers an easy, web-based way to submit your work, alternately called “patches,” to the project. The name “pull request” comes from the idea that you’re requesting the project to “pull” changes from your fork.  You initiate a pull request when you’re ready to begin merging new changes in the code to the project’s main repository. You’re informing the rest of the project team about your intentions. This request allows the team to discuss and review the suggested changes, perhaps even adding follow-up commits, before the changes are merged with the base branch.

# Forking

The Forking Workflow is fundamentally different than other popular Git workflows. Instead of using a single server-side repository to act as the “central” codebase, it gives every developer their own server-side repository. This means that each contributor has not one, but two Git repositories: a private local one and a public server-side one. The Forking Workflow is most often seen in public open source projects.

The main advantage of the Forking Workflow is that contributions can be integrated without the need for everybody to push to a single central repository. Developers push to their own server-side repositories, and only the project maintainer can push to the official repository. This allows the maintainer to accept commits from any developer without giving them write access to the official codebase.
