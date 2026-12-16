TP5 

3.
Entre les crochets on va poucoir voir le nom origin qui désigne la branche enregistrée par -u

$ git remote -v
origin  git@github.com:NoeMilaret/demo-git-noe-milaret.git (fetch)
origin  git@github.com:NoeMilaret/demo-git-noe-milaret.git (push)

$ git branch -vv
* main 41c5b01 [origin/main] Ajout du README

4.
$ git remote -v
https-origin    https://github.com/NoeMilaret/demo-git-noe-milaret.git (fetch)
https-origin    https://github.com/NoeMilaret/demo-git-noe-milaret.git (push)
origin  git@github.com:NoeMilaret/demo-git-noe-milaret.git (fetch)
origin  git@github.com:NoeMilaret/demo-git-noe-milaret.git (push)
ssh-origin      https://github.com/NoeMilaret/demo-git-noe-milaret.git (fetch)
ssh-origin      https://github.com/NoeMilaret/demo-git-noe-milaret.git (push)

7.
18:10 il va y avoir un conflit

$ git pull
Updating 41c5b01..536e7ce
Fast-forward
 README.md | 2 ++
 1 file changed, 2 insertions(+)

un conflit aurait demandé 2 commits différents (local et sur Github) 

8.
git fetch va telecharger et mettre a jour les commits