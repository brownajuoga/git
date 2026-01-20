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
