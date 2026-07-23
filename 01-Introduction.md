# 🛠️ Introduction to Git and GitHub

## git: 
Git is a distributed version control system that tracks the history of changes in your code.

### What is Version Control?
Version Control is a system that records every change made to a project over time.

It allows developers to

- track changes
- restore previous versions
- collaborate with others
- avoid losing work

### Problems Without Git
Initially, they try to manage their code by saving files on their computers and sharing via email or USB drives. Here are the problems they face:
Problem 1: Lost Work
Gian creates a file called app.txt with some code. Next day, he makes changes and saves the file again. Now the original version is gone forever. If the new code has bugs, he cannot go back to the working version.

Problem 2: Messy File Names
To avoid losing old versions, they start creating multiple copies:

app.txt
app_v2.txt
app_final.txt
app_final_REALLY_FINAL.txt
app_gian_fixed_v3.txt
This becomes impossible to manage!

Problem 3: Collaboration Chaos
Nobita emails his homepage.txt file to Gian. Suneo also emails his version of homepage.txt. Now Gian has two files with the same name but different content. Which one is correct? How to combine them?

Problem 4: No History
When a bug appears in the code, they cannot see who made what changes and when. Debugging becomes very difficult.

Problem 5: Overwriting Work
Gian and Nobita both edit styles.txt. When they share files, one person's work gets completely overwritten and lost.

Problem 6: No Backup
If Gian's laptop crashes or gets stolen, all the code is lost forever. There is no backup.

### The Solution: Git
Git is a Version Control System that solves all these problems. It is a tool that tracks every change made to your files, who made the change, and when it was made.

How Git Helps:
Snapshots: Git saves complete snapshots of your project at different points in time
Time Travel: You can go back to any previous version instantly
Collaboration: Multiple people can work on the same files without conflicts
History: See exactly who changed what, when, and why
Branching: Work on new features without breaking the main code
Backup: Store code safely in the cloud using GitHub

## GitHub:
Git is used to manage and track the history of code on your local computer. When I collaborate with others on a project, we use GitHub as a central repository to share and synchronize our code.

### What is a Central Directory (Central Repository)?

A central directory (or central repository) is a place on the internet where everyone working on a project stores and shares the project code.

##### GitHub is a website (github.com) where you can upload and store your Git projects online. Think of it like Google Drive but specifically designed for code.