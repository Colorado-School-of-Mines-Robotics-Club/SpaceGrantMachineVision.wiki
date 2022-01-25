### Intro
This small tutorial highlights the basics of the command-line/terminal.  
  
A command-line (CLI) shell is based on the original interface that was used to interact with personal computers before the GUI. Basically, GUIs are hard to make but command-lines are comparatively easy.  
  
There are multiple different shells that can be used depending on the platform. On Linux and MacOS, BASH is the most popular. On Windows, PowerShell and Command Prompt are avaliable by default. PowerShell is more powerfull than Command Prompt and behaves more like BASH, so I recommend using that.  
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/ed/Konsole_icon_breeze.svg/96px-Konsole_icon_breeze.svg.png" width="100"> <img src="https://media.idownloadblog.com/wp-content/uploads/2015/01/Terminal-icon-Yosemite.png" width="100"> <img src="https://img.search.brave.com/ifAMd8uqrAjq9jO2QqgBedS8RGR39WGs5AQva1yTYB4/rs:fit:630:630:1/g:ce/aHR0cDovL2lzMy5t/enN0YXRpYy5jb20v/aW1hZ2UvdGh1bWIv/TXVzaWMxMTgvdjQv/NDEvYWMvZmIvNDFh/Y2ZiMjMtOTJkMS00/NDQ5LTIxZWMtYTgw/MTI3MzhiNmZiL3Nv/dXJjZS8xMjAweDYz/MGJiLmpwZw" width="100">  

### Directory Structure
 - `~/` - Represents a path relative to the home directory of the current user.  
 - `./` - Represents a path relative to the present working directory (pwd).  
 - `/` - Represents a path relative to the root (or base) directory of the system drive.  

When typing a path spaces in the path will cause the path to be interpreted as two separate arguments. On Windows you **must** surround the path in quotes; On Unix based systems (Linux and MacOS) quotes may be used or a backslash may be put before the space.  

### Common Commands
Pressing the *tab* key usually attempts to autocomplete the current command and/or show you the possible commands starting with what you've typed.  
 - `ls` - List directory contents.  
 - `pwd` - Prints the pwd (present working directory).  
 - `cd <target directory>` - Change directory to provided path.  
 - `mkdir <new directory>` - Creates the new directory. This command can only create a single directory at a time in BASH.  
 - `rm` - Removes the specified file or directory. The `-r` flag must be used to (recursively) remove a directory in BASH. **NEVER** type `rm -rf /`. This will attempt to remove *everything*, including your OS.  