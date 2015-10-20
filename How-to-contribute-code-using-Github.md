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
* on your pc create a directory that will hold your repo
* open a terminal and cd to the directory you just created
* now enter 'git clone git@github.com:thijz/hydrogen.git'

      **`$ git clone git@github.com:thijz/hydrogen.git`**
      `Cloning into 'hydrogen'...`
      `remote: Counting objects: 28218, done.`
      `remote: Compressing objects: 100% (16/16), done.`
      `remote: Total 28218 (delta 8), reused 0 (delta 0), pack-reused 28202`
      `Receiving objects: 100% (28218/28218), 15.39 MiB | 2.94 MiB/s, done.`
      `Resolving deltas: 100% (19189/19189), done.`

```
      $ git clone git@github.com:thijz/hydrogen.git
      Cloning into 'hydrogen'...
      remote: Counting objects: 28218, done.
      remote: Compressing objects: 100% (16/16), done.
      remote: Total 28218 (delta 8), reused 0 (delta 0), pack-reused 28202
      Receiving objects: 100% (28218/28218), 15.39 MiB | 2.94 MiB/s, done.
      Resolving deltas: 100% (19189/19189), done.
```

```bash
    **$ git clone git@github.com:thijz/hydrogen.git**
    Cloning into 'hydrogen'...
    remote: Counting objects: 28218, done.
    remote: Compressing objects: 100% (16/16), done.
    remote: Total 28218 (delta 8), reused 0 (delta 0), pack-reused 28202
    Receiving objects: 100% (28218/28218), 15.39 MiB | 2.94 MiB/s, done.
    Resolving deltas: 100% (19189/19189), done.
```

```$ git clone git@github.com:thijz/hydrogen.git
Cloning into 'hydrogen'...
remote: Counting objects: 28218, done.
remote: Compressing objects: 100% (16/16), done.
remote: Total 28218 (delta 8), reused 0 (delta 0), pack-reused 28202
Receiving objects: 100% (28218/28218), 15.39 MiB | 2.94 MiB/s, done.
Resolving deltas: 100% (19189/19189), done.```


