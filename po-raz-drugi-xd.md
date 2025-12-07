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
