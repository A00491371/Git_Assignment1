# Git Assignment 1 - MCDA 5512

This repository contains the completed tasks for Assignment #1 of the MCDA 5512 course. The project demonstrates proficiency in Git fundamentals, focusing on commands used on a daily basis in professional software development.

## Project Overview
The assignment builds familiarity with Git fundamentals, including repository management, branching strategies, and manual conflict resolution.

## Set Up
* **Git Installation**: Installed via [git-scm.com/downloads](https://git-scm.com/downloads).
* **Local Environment**: All tasks were performed in the macOS terminal.

## Key Features Demonstrated
* **Repository Initialization**: Setting up local tracking and branch status checks.
* **File Versioning**: Managing staged changes and commit history logs.
* **Branching Strategy**: Managing multiple feature branches (user1, user2, user3, LearnAnalytics, bugfix).
* **Conflict Resolution**: Manually resolving differences in `countries.txt` by merging branches.
* **Stash Management**: Temporarily storing work-in-progress to handle urgent master branch updates.
* **Advanced Workflow**: Selective commit application using `cherry-pick`.

---

## Assignment Requirements

### (1) Repository Initialization and Status Check
* Created directory: `Git_Assignment1_<A_number>`
* Initialized Git repository and verified status.

### (2) File Creation and Version Control
* Created `countries.txt` and `shapes.txt`.
* Staged and committed files with message: "Adding Countries and Shapes".
* Created and committed `numbers.txt`.
* Printed commit history using `git log --oneline`.

### (3) Branch Creation and Commit
* Created and switched to branch `LearnAnalytics`.
* Added and committed `languages.txt` (R, Python, NumPy).
* Verified branch list using `git branch`.

### (4) Merging Conflicting Changes
* Created branches `user1` and `user2` from master.
* **user1**: Replaced content with Germany, France, Italy.
* **user2**: Appended Japan, China, India.
* Created `combine_countries` and merged `user1` into it.
* Resolved conflicts by keeping all changes from both branches.

### (5) Stashing and Applying Changes
* Created branch `user3` and modified `countries.txt`.
* Stashed changes to handle an emergency "UK" update on master.
* Returned to `user3` and successfully applied/committed stashed changes.

### (6) Advanced Git Workflow
* Created `bugfix` branch with `bugfix.txt` and `random.txt`.
* Switched to master and cherry-picked only the `bugfix.txt` commit.
* Verified final master status.

---

## Branch Summary
* **master**: Primary branch.
* **LearnAnalytics**: Educational file branch.
* **user1 / user2**: Conflict simulation branches.
* **combine_countries**: Resolved merge branch.
* **user3**: Stash workflow branch.
* **bugfix**: Cherry-pick source branch.
