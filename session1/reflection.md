a) Q1. Why is a commit history useful?
A commit history is a record of every change, with a message, a date and the person who made it. This helps when maintaining software, because you can see what changed, when it changed and why. For example, if a bug appears, I can use git log to look back through my commits and find the one that caused it. In my scm-lab-evidence repository, if a file broke after my commit \["Update README with lab notes"], I could compare it with the commit before it, \["Initial commit"], and find the exact change. I can then fix it or undo only that commit, without losing my other work.

b) Q2. Difference between Git and GitHub
Git is a version control tool that runs on my own computer and tracks changes to my files. GitHub is a website that stores Git repositories online so they can be shared, backed up and worked on with other people. My scm-lab-evidence repository started as a Git repository on my laptop, where I used git init, git add and git commit. It only appeared on GitHub after I pushed it. The GitHub Skills exercise repository was made directly on GitHub from a template, and I used GitHub's website to create branches and pull requests.

c) Q3. Why use a branch and a pull request?
Working on a branch keeps my changes apart from the main branch until they are ready. This lowers the risk of breaking main, which is the version other people trust and use. A pull request lets me, or a teammate, review the changes before they are merged. In the exercise, I made my changes on \[my-first-branch] and only merged them into main after checking them in the pull request. If something had been wrong, main would still have been safe.

d) Q4. Which commands changed my computer and which changed GitHub?
The commands that changed only my computer were git init, git add, git commit, git status, git log and git branch. They only create or show changes in my local repository. git clone and git pull also changed only my computer, because they download from GitHub but do not change anything there. The command that changed GitHub was git push, because it uploaded my local commits to the scm-lab-evidence repository online. Creating the branch, opening the pull request and merging it on the GitHub website also changed GitHub, not my computer.



Repository: A repository is a project folder that Git tracks, holding all the files and the full history of their changes.



Working tree (working directory): The working tree is the set of files on my computer that I can see and edit right now.



Staging area (index): The staging area is a waiting area where I put the changes I want to include in my next commit.



Commit: A commit is a saved snapshot of my staged changes, with a message that explains what I changed.



Branch: A branch is a separate line of work where I can make changes without touching the main version.



Merge: A merge joins the changes from one branch into another branch, such as joining a feature branch into main.



Remote: A remote is a copy of the repository stored somewhere else, usually on GitHub, that I can send changes to and get changes from.



Push / Pull / Clone: Push sends my local commits up to the remote, pull brings new changes from the remote down to my computer, and clone downloads a full copy of a remote repository to my computer for the first time.

