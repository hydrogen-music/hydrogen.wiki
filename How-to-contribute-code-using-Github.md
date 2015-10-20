This page describes how you can contribute code to the Hydrogen project using Github

1) goto github.com 
* [create a Gihub account](http://github.com/join)
* [upload your public key](https://help.github.com/enterprise/11.10.340/admin/articles/adding-an-ssh-key-for-shell-access/) ``for SSH access

2) clone the hydrogen repo : 
* goto https://github.com/hydrogen-music/hydrogen
* click the 'fork' button (upper right) : ![fork repo](images/fork.png)
* wait
* now you have created a clone of the hydrogen repo in your Github repo that can be accessed via https://github.com/yourname/hydrogen

3) clone the code from your Github repo to your PC
* on your github repo page you will see a 'SSH clone URL' box : 
![clone URL](images/cloneUrl.png)

* copy the URL using the clipboard icon next to it
* on your pc create a directory that will hold your local repo
* open a terminal and cd to the directory you just created
* now enter '**git clone git@github.com:thijz/hydrogen.git**' :

```bash
    $ git clone git@github.com:thijz/hydrogen.git
    Cloning into 'hydrogen'...
    remote: Counting objects: 28218, done.
    remote: Compressing objects: 100% (16/16), done.
    remote: Total 28218 (delta 8), reused 0 (delta 0), pack-reused 28202
    Receiving objects: 100% (28218/28218), 15.39 MiB | 2.94 MiB/s, done.
    Resolving deltas: 100% (19189/19189), done.
```

* cd to the new Hydrogen subdir that was created and check the git status with '**git status**' :

```bash
    me@mypc:~/Git/Hydrogen/thijz$ cd hydrogen
    me@mypc:~/Git/Hydrogen/thijz/hydrogen$ git status
    # On branch master
    nothing to commit (working directory clean)
```

4) build hydrogen (see [this wiki page](https://github.com/hydrogen-music/hydrogen/wiki#coding))

5) fix a bug or create your own new Hydrogen feature

6) build hydrogen and test your new feature

7) commit your changes
* using the '**git status**' command you can see what files have been modified : 

```bash
    me@mypc:~/Git/Hydrogen/thijz/hydrogen$ git status
    # On branch master
    # Your branch is behind 'origin/master' by 1 commits, and can be fast-forwarded.
    #
    # Changes not staged for commit:
    #   (use "git add <file>..." to update what will be committed)
    #   (use "git checkout -- <file>..." to discard changes in working directory)
    #
    #	modified:   src/gui/src/SongEditor/SongEditorPanelTagWidget_UI.ui
    #
    no changes added to commit (use "git add" and/or "git commit -a")
```

* first you will have to add these files to your local repo using '**git add**' :

```bash
   me@mypc:~/Git/Hydrogen/thijz/hydrogen$ git add src/gui/src/SongEditor/SongEditorPanelTagWidget_UI.ui
```   

* now lets check the git status again using '**git status**' :

```bash
   me@mypc:~/Git/Hydrogen/thijz/hydrogen$ git status
   # On branch master
   # Changes to be committed:
   #   (use "git reset HEAD <file>..." to unstage)
   #
   #	modified:   src/gui/src/SongEditor/SongEditorPanelTagWidget_UI.ui
   #
```
 as you can see the file has been added to the repo but this addition still needs to be committed with the '**git commit -m "my comment"**' command : 

```
    me@mypc:~/Git/Hydrogen/thijz/hydrogen$ git commit -m "set the tag column header to stretch over the whole window"
    [master 625945a] set the tag column header to stretch over the whole window
     Committer: tvanseve <tvanseve@tvanseve-ThinkPad-W530.(none)>
    Your name and email address were configured automatically based
    on your username and hostname. Please check that they are accurate.
    You can suppress this message by setting them explicitly:

        git config --global user.name "Your Name"
        git config --global user.email you@example.com

    After doing this, you may fix the identity used for this commit with:

        git commit --amend --reset-author
```

8) push the changes from your local repo (on your PC) to your remote github repo (on the Github server) using '**git push**' : 

```bash
    me@mypc:~/Git/Hydrogen/thijz/hydrogen$ git push
    Counting objects: 13, done.
    Delta compression using up to 8 threads.
    Compressing objects: 100% (7/7), done.
    Writing objects: 100% (7/7), 713 bytes, done.
    Total 7 (delta 5), reused 0 (delta 0)
    To git@github.com:thijz/hydrogen.git
       71e9ed5..625945a  master -> master
```

9) verify that your new commit is now available in your github repo:
* goto your github account (https://github.com/yourname/hydrogen)
* on the repositories tab click the Hydrogen repo
* on the commits tab you should now see your commit :

![check your commit](images/checkCommit.png)


10) create a pull request

Your code has now been uploaded to your Github repo, but it has not been merged into the main Hydrogen repo. To do this you need to make a 'pull request'.
A pull request is basically asking the Hydrogen Github repo responsible to have a look at the code you created (or modified) and (if your work looks good) merge it into the Hydrogen repo.

* go to your main github page (https://github.com/yourname/hydrogen)
* click the 'Compare & review' button : ![compare and review](images/compareReview.png)
* you are now presented with the folowing screen :

![compare changes](images/compareChanges.png)


* note that the 'base fork' (the original Hydrogen repo) and 'head fork' (your repo) are automatically filled in (but you can manually change this if needed)
* also note that github has already checked if the 2 branches can be merged
* now click the 'create pull request' button and enter some info about this pull request

![open a pull request](images/pullRequest.png)


Your pull request has now been submitted to the maintainers of the main hydrogen repo.

Your pull request will now be listed on the [pull request pqge](https://github.com/hydrogen-music/hydrogen/pulls) of the Hydrogen repo


