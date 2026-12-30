Git Clone, Fetch and Pull
1. Understand the four important Git commands
git clone
Download a repository for the first time.
git clone https://github.com/YOUR_USERNAME/git-practice.git
git status
Expected:
On branch main
Your branch is up to date with 'origin/main'.
nothing to commit, working tree clean
Git automatically configures the remote named origin when you clone a repository.
You don't need to run git remote add origin again.

git fetch
Retrieve remote updates without integrating them into your current branch.
git fetch origin
How to see changes after git fetch
After fetching, execute:
git log --oneline main..origin/main
This displays commits that are available on origin/main but not yet on your local main.
You can also compare:
git diff main origin/main
This shows differences between your local branch and the fetched remote-tracking branch.
git pull
Retrieve remote updates and integrate them into your current branch.
What happens if your local changes conflict with GitHub changes?
Imagine:
Developer A changes this line on GitHub:
print("Hello DevOps")
Developer B changes the same line locally:
print("Hello Cloud")
Developer B then runs:
git pull origin main
Git may report:
CONFLICT (content): Merge conflict in app.py
Automatic merge failed
This is called a merge conflict.
It means Git cannot automatically decide which version should be kept.
We'll cover conflict resolution in detail in a dedicated lab.
Other useful clone commands
Command	Purpose
git clone URL	Clone repository
git clone URL project-name	Clone into a custom folder
git clone -b main URL	Clone and check out a particular branch
git clone --depth 1 URL	Shallow clone with limited history
git fetch origin	Fetch updates from origin
git fetch --all	Fetch from all configured remotes
git pull	Pull from configured upstream
git pull origin main	Pull remote main branch
git pull origin main --allow-unrelated-histories	Initialized both repos separately

Git interview questions
Q1. What is git clone?
It creates a local copy of a remote repository, including its Git history.
Q2. What is git fetch?
It downloads remote changes and updates remote-tracking references without integrating them into the current local branch.
Q3. What is git pull?
It fetches remote changes and integrates them into the current branch.
Q4. Difference between git clone and git pull?
•	Clone: Used to get a repository for the first time.
•	Pull: Used to synchronize an existing local repository.
Q5. What is origin/main?
It is the remote-tracking reference for the main branch on the remote named origin.
Q6. Does git fetch modify local files?
No. It updates Git's remote-tracking information, not your working files or current branch.
Q7. What happens if two developers modify the same line?
Git may report a merge conflict that requires manual resolution.
Q8. Can we use git pull without specifying origin main?
Yes, if upstream tracking is configured:
git pull
