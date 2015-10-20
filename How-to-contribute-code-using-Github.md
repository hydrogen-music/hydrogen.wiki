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

* build hydrogen (see [this wiki page](https://github.com/hydrogen-music/hydrogen/wiki#coding))
* fix a bug or create your own new Hydrogen feature
* build hydrogen and test your new feature
* commit your changes





