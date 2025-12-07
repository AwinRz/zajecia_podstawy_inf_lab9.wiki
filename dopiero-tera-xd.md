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
student@lab169x1:~/git$ git add .
error: 'zajecia_podstawy_inf_lab9/' does not have a commit checked out
fatal: adding files failed
student@lab169x1:~/git$ git commit -m initial commit
error: pathspec 'commit' did not match any file(s) known to git
student@lab169x1:~/git$ git commit -m lab9
[main (root-commit) 64d3abb] lab9
 1 file changed, 1 insertion(+)
 create mode 100644 README.txt
student@lab169x1:~/git$ git push lab9 main
Username for 'https://github.com': AwinRz
Password for 'https://AwinRz@github.com': 
remote: Invalid username or token. Password authentication is not supported for Git operations.
fatal: Authentication failed for 'https://github.com/AwinRz/zajecia_podstawy_inf_lab9.git/'
student@lab169x1:~/git$ git push lab9 main
Username for 'https://github.com': AwinRz
Password for 'https://AwinRz@github.com': 
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Writing objects: 100% (3/3), 239 bytes | 239.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/AwinRz/zajecia_podstawy_inf_lab9.git
 * [new branch]      main -> main
student@lab169x1:~/git$ touch plik_testowy1.txt
student@lab169x1:~/git$ echo "cos tam cos tam" >> plik_testowy.txt
student@lab169x1:~/git$ git add plik_testowy1.txt
student@lab169x1:~/git$ git commit plik_testowy1.txt
Aborting commit due to empty commit message.
student@lab169x1:~/git$ git commit plik_testowy1.txt
[main c8f4639] 11 T
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 plik_testowy1.txt
student@lab169x1:~/git$ git push
fatal: No configured push destination.
Either specify the URL from the command-line or configure a remote repository using

    git remote add <name> <url>

and then push using the remote name

    git push <name>

student@lab169x1:~/git$ git push plik_testowy1.txt
fatal: invalid gitfile format: plik_testowy1.txt
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
student@lab169x1:~/git$ git push lab9 plik_testowy1.txt
error: src refspec plik_testowy1.txt does not match any
error: failed to push some refs to 'https://github.com/AwinRz/zajecia_podstawy_inf_lab9.git'
student@lab169x1:~/git$ git push lab9 main
Username for 'https://github.com': AwinRz
Password for 'https://AwinRz@github.com': 
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 4 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 284 bytes | 284.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/AwinRz/zajecia_podstawy_inf_lab9.git
   64d3abb..c8f4639  main -> main
student@lab169x1:~/git$ git commit plik_testowy.txt
error: pathspec 'plik_testowy.txt' did not match any file(s) known to git
student@lab169x1:~/git$ echo "cos tam cos tam" >> plik_testowy1.txt
student@lab169x1:~/git$ git commit plik_testowy1.txt
Aborting commit due to empty commit message.
student@lab169x1:~/git$ git commit plik_testowy1.txt
[main 1e50b00] w
 1 file changed, 1 insertion(+)
student@lab169x1:~/git$ git push lab9 main
Username for 'https://github.com': AwinRz
Password for 'https://AwinRz@github.com': 
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 4 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 294 bytes | 294.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/AwinRz/zajecia_podstawy_inf_lab9.git
   c8f4639..1e50b00  main -> main
student@lab169x1:~/git$ 

