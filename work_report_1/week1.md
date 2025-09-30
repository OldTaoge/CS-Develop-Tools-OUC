```shell
> git config --global user.name "Your Name"
> git config --global user.email "email@example.com"
```

```shell
> mkdir learngit
> cd learngit
> git init
```

```shell
> git add readme.txt
```

```shell
> git commit -m "wrote a readme file"
[master (root-commit) 7aa2fed] wrote a readme file
 1 file changed, 2 insertions(+)
 create mode 100644 readme.txt
```

```shell
> git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)
  
	modified:   readme.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

```shell
> git diff readme.txt 
diff --git a/readme.txt b/readme.txt
index 46d49bf..9247db6 100644
--- a/readme.txt
+++ b/readme.txt
@@ -1,2 +1,2 @@
-Git is a version control system.
+Git is a distributed version control system.
 Git is free software.
```
```shell
> git log
commit 1094adb7b9b3807259d8cb349e7df1d4d6477073 (HEAD -> master)
Author: Michael Liao <askxuefeng@gmail.com>
Date:   Fri May 18 21:06:15 2018 +0800

    append GPL

commit e475afc93c209a690c39c13a46716e8fa000c366
Author: Michael Liao <askxuefeng@gmail.com>
Date:   Fri May 18 21:03:36 2018 +0800

    add distributed

commit eaadf4e385e865d25c48e7ca9c8395c3f7dfaef0
Author: Michael Liao <askxuefeng@gmail.com>
Date:   Fri May 18 20:59:18 2018 +0800

    wrote a readme file
```

```shell
> git remote add origin git@github.com:michaelliao/learngit.git
```

```shell
> git clone git@github.com:michaelliao/gitskills.git
Cloning into 'gitskills'...
remote: Counting objects: 3, done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 3
Receiving objects: 100% (3/3), done.
```

```shell
> git push -u origin master
Counting objects: 20, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (15/15), done.
Writing objects: 100% (20/20), 1.64 KiB | 560.00 KiB/s, done.
Total 20 (delta 5), reused 0 (delta 0)
remote: Resolving deltas: 100% (5/5), done.
To github.com:michaelliao/learngit.git
 * [new branch]      master -> master
Branch 'master' set up to track remote branch 'master' from 'origin'.
```

```shell
> git reset --hard HEAD^
HEAD is now at e475afc add distributed
```

```shell
> git reflog
e475afc HEAD@{1}: reset: moving to HEAD^
1094adb (HEAD -> master) HEAD@{2}: commit: append GPL
e475afc HEAD@{3}: commit: add distributed
eaadf4e HEAD@{4}: commit (initial): wrote a readme file
```

```shell
> git checkout -- readme.txt
```

```shell
> git rm test.txt
rm 'test.txt'

> git commit -m "remove test.txt"
[master d46f35e] remove test.txt
 1 file changed, 1 deletion(-)
 delete mode 100644 test.txt
```

```shell

> git tag v1.0


> git tag
v1.0
```

```tex
\documentclass{ctexart}
\begin{document} 
在\LaTeX{}中排版中文。 汉字和English单词混排，通常不需要在中英文之间添加额外的空格。 当然，为了代码的可读性，加上汉字和 English 之间的空格也无妨。
汉字换行时不会引入多余的空格。
\end{document}
```

```tex
\begin{tabular}[⟨align⟩]{⟨column-spec⟩}
⟨item1⟩ & ⟨item2⟩ & … \\
 \hline 
 ⟨item1⟩ & ⟨item2⟩ & … \\ \end{tabular}
```