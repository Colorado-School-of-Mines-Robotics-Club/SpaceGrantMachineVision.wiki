### Intro
This small tutorial highlights the basics of git.  

### Initial setup
Git can be downloaded from [here](https://git-scm.com/downloads).  
The default installation settings work for our purposes. You may need to restart for git to register in the system terminals.  

1. Open a terminal session (Git Bash is installed with Git).  
2. Set the name that will be linked to any commits: `git config --global user.name  "John Doe"`.  
3. Set the email that will be linked to any commits: `git config --global user.email "johndoe@example.com"`.  

### Cheatsheet
For the sake of simplicity, I suggest using the GUI implemented into VSCode for most operations, but you should still be somewhat familiar with these commands and what they do.  
  
 - `git clone <repo url>` - Clone a repo into the pwd (present working directory).  
 - `git status` - Shows the status of the local repository. Red files have not been staged for a commit, green files have.  
 - `git add <files>` - Stages files to be committed. Use `.` to stage all changed files. Specifying a directory will stage all contained files.  
 - `git commit -m "<message>"` - Commits the staged files with the provided message. By convention commit messages should be in present tense ("Change file to..." instead of "Changed file to..."). Committing like this does NOT push your changes to the remote repository (GitHub, in this case). **NOTE:** Omitting the `-m ""` will open the default text editor, which is likely VIM. To exit VIM (without saving), press **ESC**, then type **:q!**.  
 - `git push` - Pushes any local changes to the remote repository. If the remote repository is ahead of the local repository, you will have to fetch the remote changes before pushing.  
 - `git fetch` - Downloads any changes made to the remote repository and inserts them into the local repository.  
 - `git log` - Shows the history of the repository. If you want a nicely formatted log (including branches), I suggest this command: `git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit`.  
 - `git diff` - By default, shows the difference between the last commit and the files currently being tracked.  
 - `git checkout <branch>` - Switches the local repository to the specified branch. Adding a `-b` before the `<branch>` will create the branch if doesn't exist already.  

### Cloning this repository
This GitHub repository is now public, so you may not be prompted to sign-in.  

1. Navigate your terminal session to the folder that you want the repo to be cloned into.  
2. Use `git clone <repo url>` to clone a repo. This repo can be cloned with `git clone https://github.com/Colorado-School-of-Mines-Robotics-Club/SpaceGrantMachineVision`. Adding `-b <branch> to the clone command will clone a specific branch.  
3. Code!  
  
Our coding strategy on the [Home page](<./Home>).  