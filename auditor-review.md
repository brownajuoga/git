# Git Exercises - Quick Command Reference

## Setup & Basics
git init                          # Initialize repository
git add <file>                    # Stage files
git commit -m "message"           # Commit changes
git status                        # Check status

## History & Navigation
git log --oneline                 # Compact history
git log --graph --all             # Visual branch history
git checkout <commit/tag>         # Navigate to commit
git tag <name>                    # Create tag

## Undo Changes
git checkout -- <file>            # Discard unstaged changes
git reset HEAD <file>             # Unstage changes
git revert <commit>               # Create undo commit
git reset --hard <commit>         # Reset to commit

## Branching
git branch                        # List branches
git checkout -b <name>            # Create & switch branch
git merge <branch>                # Merge branches
git rebase <branch>               # Rebase on branch

## Remotes
git clone <url>                   # Clone repository
git remote -v                     # List remotes
git fetch                         # Download from remote
git push/pull                     # Push/pull changes

## Advanced
git mv <file>                     # Move/rename file
git ls-tree HEAD                  # Show tree structure
git cat-file -p <hash>            # Show object content
git diff <branch1>..<branch2>     # Compare branches















# Git Exercises - Auditor Review

## Exercise 1: Setting Up Git

# Configure Git
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"



## Exercise 2: Git Commits

# Initialize repository
mkdir -p work/hello
cd work/hello
echo 'echo "Hello, World"' > hello.sh
git init

# Check status
git status

# Stage and commit initial version
git add hello.sh
git commit -m "Initial commit: Hello World"

# Update hello.sh with parameter
#!/bin/bash
echo "Hello, $1"

# Stage and commit changes
git add hello.sh
git commit -m "Add parameter support"

# Update with comments and default logic

#!/bin/bash

# Default is "World"
name=${1:-"World"}
echo "Hello, $name"


# First commit: only comment
git add -p hello.sh  # Stage only line 3
git commit -m "Add comment explaining default value"

# Second commit: remaining changes
git add hello.sh
git commit -m "Add default parameter logic"



## Exercise 3: History

# Show One-Line History
git log --oneline --all

# Show Graph View
git log --graph --oneline --all

# Show Full History
git log

# Show Last 2 Entries
git log -2

# Show Commits Within Time Range
git log --since="35 minutes ago"

# Personalized Format
git log --pretty=format:"* %h %ad | %s (HEAD -> %d) [%an]" --date=short

## Exercise 4: Check it out

# Restore First Snapshot (initial commit)
git checkout 41e56cf
cat hello.sh

# Restore Second Recent Snapshot
git checkout HEAD~1
cat hello.sh

# Return to Latest Version
git checkout master



## Exercise 5: TAG me

# Tag current version as v1
git tag v1

# Tag previous version as v1-beta
git tag v1-beta HEAD~1

# Navigate between tagged versions
git checkout v1
git checkout v1-beta
git checkout v1

# List all tags
git tag


## Exercise 6: Changed your mind?

# Part 1: Reverting before staging
# Modify file with bad comment

#!/bin/bash

# This is a bad comment. We want to revert it.
name=${1:-"World"}
echo "Hello, $name"


# Revert before staging
git checkout -- hello.sh

# Part 2: Staging and cleaning
# Add unwanted changes and stage

#!/bin/bash

# This is an unwanted but staged comment
name=${1:-"World"}
echo "Hello, $name"

git add hello.sh
git reset HEAD hello.sh
git checkout -- hello.sh

# Part 3: Committing and reverting
# Add unwanted changes, commit, then revert

#!/bin/bash

# This is an unwanted but committed change
name=${1:-"World"}
echo "Hello, $name"

git add hello.sh
git commit -m "Add unwanted comment"
git revert HEAD

# Part 4: Tagging and removing commits
git tag oops
git reset --hard v1

# Part 5: Display logs with deleted commits
git log --oneline --all --graph

# Part 6: Clean unreferenced commits
git gc --prune=now

# Part 7: Add author information

#!/bin/bash

# Default is World
# Author: Jim Weirich
name=${1:-"World"}
echo "Hello, $name"

git add hello.sh
git commit -m "Add author information"

# Part 8: Update author email (am)

#!/bin/bash

# Default is World
# Author: Jim Weirich (jim@example.com)
name=${1:-"World"}
echo "Hello, $name"

git add hello.sh
git commit --am --no-edit


## Exercise 7: Move it

# Move hello.sh to lib/
mkdir lib
git mv hello.sh lib/
git commit -m "Move hello.sh to lib directory"

# Create Makefile
git add Makefile
git commit -m "Add Makefile"


## Exercise 8: blobs, trees and commits

# Explore .git/ directory
ls -la .git/

# Latest object hash
git rev-parse HEAD

# Show object type and content
git cat-file -p $(git rev-parse HEAD)
 
# Dump directory tree
git ls-tree HEAD

# Dump lib/ directory
git ls-tree HEAD lib/



## Exercise 9: Branching

# Create and switch to greet branch
git checkout -b greet

# Create greeter.sh
cat > lib/greeter.sh << 'END'
#!/bin/bash
Greeter() {
    who="$1"
    echo "Hello, $who"
}
END
git add lib/greeter.sh
git commit -m "Add greeter.sh"

# Update hello.sh
cat > lib/hello.sh << 'END'
#!/bin/bash
source lib/greeter.sh
name="$1"
if [ -z "$name" ]; then
    name="World"
fi
Greeter "$name"
END
git add lib/hello.sh
git commit -m "Update hello.sh to use greeter"

# Update Makefile
cat >> Makefile << 'END'

# Ensure it runs the updated lib/hello.sh file

git add Makefile
git commit -m "Add comment to Makefile"

# Switch to main
git checkout main

# Compare branches
git diff main..greet -- Makefile
git diff main..greet -- lib/hello.sh
git diff main..greet -- lib/greeter.sh

# Create README.md
echo "This is the Hello World example from the git project." > README.md
git add README.md
git commit -m "Add README.md"

# Commit Tree Diagram
a1b2c3d (HEAD -> main) Add README.md
| * x4y5z6 (greet) Add comment to Makefile
| * p7q8r9 Update hello.sh to use greeter
| * s0t1u2 Add greeter.sh
|/

v3w4x5 Add Makefile

y6z7a8 Move hello.sh to lib directory

b9c0d1 Update docs for Exercise 8

e2f3g4 Update docs for Exercise 7

h5i6j7 Add author information (jim@example.com)

k8l9m0 Add author information

n1o2p3 Tag v1

## Exercise 10: Conflicts, merging and rebasing (Actual)

# Merge Main into Greet Branch (no conflict first time)
git checkout greet
git merge main

# Switch to main and make changes
git checkout main
cat > lib/hello.sh << 'END'
#!/bin/bash
# MAIN BRANCH VERSION - Asking for name differently
echo "Welcome! Please type your name: "
read user_name
echo "Hello there, $user_name! Nice to meet you."
END
git add lib/hello.sh
git commit -m "Update main branch with welcome message"

# Merging Main into Greet Branch (Conflict)
git checkout greet
git merge main  # CONFLICT!

# Resolve conflict (keep main's version)
git checkout --theirs lib/hello.sh
git add lib/hello.sh
git commit -m "Resolve merge conflict, accept main's version"

# Rebasing Greet Branch
git reset --hard HEAD~2
git rebase main  # Successfully rebased

# Merging Greet into Main
git checkout main
git merge greet  # Already up to date (fast-forwarded during rebase)

## Exercise 11: Local and remote repositories

# Clone repository
cd ~/gogo/work
git clone hello cloned_hello

# Show logs for cloned repository
cd cloned_hello
git log --oneline

# Display remote information
git remote -v
git remote show origin

# List all branches
git branch -a

# Make changes in original
cd ../hello
echo "This is the Hello World example from the git project.\n(changed in the original)" > README.md
git add README.md
git commit -m "Update README in original"

# Fetch changes in clone
cd ../cloned_hello
git fetch origin
git log --oneline --all

# Merge changes
git merge origin/main

# Add local greet branch tracking remote
git checkout -b greet origin/greet

# Add remote and push (from original)
cd ../hello
git remote add shared ../cloned_hello
git push shared main
git push shared greet

## Exercise 12: Bare repositories

# Create bare repository
cd ~/gogo/work
git clone --bare hello hello.git

# Add bare repo as remote
cd hello
git remote add bare ../hello.git

# Change README.md and push
echo "This is the Hello World example from the git project.\n(Changed in the original and pushed to shared)" > README.md
git add README.md
git commit -m "Update README and push to bare repo"
git push bare main

# Pull changes in cloned_hello
cd ../cloned_hello
git remote add bare ../hello.git
git pull bare main
