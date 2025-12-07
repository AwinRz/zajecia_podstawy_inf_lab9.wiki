Welcome to the zajecia_podstawy_inf_lab9 wiki!



student@lab169x1:~$ rm -rf git
student@lab169x1:~$ git remote add origin https://github.com/AwinRz/zajecia_podstawy_inf_lab9.git
git branch -M main
git push -u origin main
fatal: not a git repository (or any of the parent directories): .git
fatal: not a git repository (or any of the parent directories): .git
fatal: not a git repository (or any of the parent directories): .git
student@lab169x1:~$ git remote add origin https://github.com/AwinRz/zajecia_podstawy_inf_lab9.git
fatal: not a git repository (or any of the parent directories): .git
student@lab169x1:~$ git remote remove origin
fatal: not a git repository (or any of the parent directories): .git
student@lab169x1:~$ git remote add origin https://github.com/AwinRz/zajecia_podstawy_inf_lab9.git
fatal: not a git repository (or any of the parent directories): .git
student@lab169x1:~$ git init
hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint: 
hint: 	git config --global init.defaultBranch <name>
hint: 
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint: 
hint: 	git branch -m <name>
Initialized empty Git repository in /home/student/.git/
student@lab169x1:~$ mkdir git
student@lab169x1:~$ cd git
student@lab169x1:~/git$ 
student@lab169x1:~/git$ git init
hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint: 
hint: 	git config --global init.defaultBranch <name>
hint: 
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint: 
hint: 	git branch -m <name>
Initialized empty Git repository in /home/student/git/.git/
student@lab169x1:~/git$ git config --user.email AwinRz
error: unknown option `user.email'
usage: git config [<options>]

Config file location
    --global              use global config file
    --system              use system config file
    --local               use repository config file
    --worktree            use per-worktree config file
    -f, --file <file>     use given config file
    --blob <blob-id>      read config from given blob object

Action
    --get                 get value: name [value-pattern]
    --get-all             get all values: key [value-pattern]
    --get-regexp          get values for regexp: name-regex [value-pattern]
    --get-urlmatch        get value specific for the URL: section[.var] URL
    --replace-all         replace all matching variables: name value [value-pattern]
    --add                 add a new variable: name value
    --unset               remove a variable: name [value-pattern]
    --unset-all           remove all matches: name [value-pattern]
    --rename-section      rename section: old-name new-name
    --remove-section      remove a section: name
    -l, --list            list all
    --fixed-value         use string equality when comparing values to 'value-pattern'
    -e, --edit            open an editor
    --get-color           find the color configured: slot [default]
    --get-colorbool       find the color setting: slot [stdout-is-tty]

Type
    -t, --type <>         value is given this type
    --bool                value is "true" or "false"
    --int                 value is decimal number
    --bool-or-int         value is --bool or --int
    --bool-or-str         value is --bool or string
    --path                value is a path (file or directory name)
    --expiry-date         value is an expiry date

Other
    -z, --null            terminate values with NUL byte
    --name-only           show variable names only
    --includes            respect include directives on lookup
    --show-origin         show origin of config (file, standard input, blob, command line)
    --show-scope          show scope of config (worktree, local, global, system, command)
    --default <value>     with --get, use default value when missing entry

student@lab169x1:~/git$ git config --global user.email AwinRz
student@lab169x1:~/git$ git config --global user.email awiniarski.roboczy@gmail.com
student@lab169x1:~/git$ git config --global user.name AwinRz
student@lab169x1:~/git$ git clone link-repo
\fatal: repository 'link-repo' does not exist
student@lab169x1:~/git$ git add.
git: 'add.' is not a git command. See 'git --help'.

The most similar command is
	add
student@lab169x1:~/git$ git add .
student@lab169x1:~/git$ git commit -m test
On branch master

Initial commit

nothing to commit (create/copy files and use "git add" to track)
student@lab169x1:~/git$ git clone https://github.com/AwinRz/zajecia_podstawy_inf_lab9.git
Cloning into 'zajecia_podstawy_inf_lab9'...
warning: You appear to have cloned an empty repository.
student@lab169x1:~/git$ touch README.txt
student@lab169x1:~/git$ echo to jest pokazowe repo >> README.txt
student@lab169x1:~/git$ git commit
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	README.txt
	zajecia_podstawy_inf_lab9/

nothing added to commit but untracked files present (use "git add" to track)
student@lab169x1:~/git$ git add README.txt
student@lab169x1:~/git$ git commit
Aborting commit due to empty commit message.
student@lab169x1:~/git$ git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   README.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	zajecia_podstawy_inf_lab9/

student@lab169x1:~/git$ git push
fatal: No configured push destination.
Either specify the URL from the command-line or configure a remote repository using

    git remote add <name> <url>

and then push using the remote name

    git push <name>

student@lab169x1:~/git$ git remote add lab9 https://github.com/AwinRz/zajecia_podstawy_inf_lab9.git
student@lab169x1:~/git$ git push lab9
error: src refspec refs/heads/master does not match any
error: failed to push some refs to 'https://github.com/AwinRz/zajecia_podstawy_inf_lab9.git'
student@lab169x1:~/git$ git push README.txt
error: src refspec refs/heads/master does not match any
error: failed to push some refs to 'README.txt'
student@lab169x1:~/git$ git push lab9 main
error: src refspec main does not match any
error: failed to push some refs to 'https://github.com/AwinRz/zajecia_podstawy_inf_lab9.git'
student@lab169x1:~/git$ git branch -M main
student@lab169x1:~/git$ git push lab9 main
error: src refspec main does not match any
error: failed to push some refs to 'https://github.com/AwinRz/zajecia_podstawy_inf_lab9.git'
student@lab169x1:~/git$ 
