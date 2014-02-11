***
### ! WARNING : the content of this page is being edited (it will be updated soon) !
***




### IMPORTANT TIPS before you start (must read):

- This page explains the translation process for the [Hydrogen GUI](#gui-translations) and the [Hydrogen Manual](#manual--tutorial-translations).
These are 2 quite different things that require a very different approach so make sure you read the info on this page carefully.

- [Subscribe to the dev mailing list](https://lists.sourceforge.net/lists/listinfo/hydrogen-devel) and let us know you want to help out with the translation.  This is the only way for us to know that you are working on it and it allows for some coordination if multiple people are working on the same thing (eg translator A does chapter1 and B does chapter2)

- Once your work is done you need to upload it to our Git repo.  
 - You can do this by creating a **pull request** (=request to add your work to the [Hydrogen GIT repo](https://github.com/hydrogen-music/hydrogen)).  To be able to do this you need a Github account ([click here to create a new Github account](https://github.com/join)) 
 - If you are collaborating with multiple translators, but only 1 translator has a git account he/she can help the other translator by creating a pull request for his/her work.
 - If you dont care about all this GIT-repo-geek-stuff you can also just mail your work to us via the [dev mailing list](https://lists.sourceforge.net/lists/listinfo/hydrogen-devel).

- Make sure you run a **git pull** before you begin to translate.  You dont need write acces to 'pull' (download) from our [GIT repo](https://github.com/hydrogen-music/hydrogen).

- Info about the language codes can be found here :  http://www.iana.org/assignments/language-subtag-registry

## Gui translations

The translations are made with a program called "linguist" which is part of QT development package (qt4-dev-tools on Ubuntu).

**NOTE** : to be able to see your translation of the GUI you must set your system 'locale' to your language.
* GNOME : System > Administration > Language Support
* KDE : System Settings > Regional & Accessibility > Country/Region & Language


### Steps needed to create a new translation (or update an old one..) : overview
**1)** install linguist and git

**2)** learn how to use linguist

**3)** get the hydrogen git sources

**4)** translate your .ts file

**5)** build Hydrogen and see how the translated gui looks

**6)** fix issues

**7)** mail your final .ts file to the devel mailing list or create a git pull request

**8)** enjoy the look of your name on the credits list :-)


### In detail :

**1) install Linguist and git :**

**Linguist** is a translation tool that is part of the QT development tools.

- ubuntu : install via software center (search for 'qt4 Linguist')

- debian based distro's : install via Synaptic (search for qt4-dev-tools) or in a terminal type 
`apt-get install qt4-dev-tools`

- other distro's : search your package manager for QT4 Linguist

[**Git**](http://en.wikipedia.org/wiki/Git_(software)) is a sourcecode management system that allows you to get code from the Hydrogen development server (and put code on it)

- ubuntu : install via software center (search for 'git')

- debian based distro's : install via Synaptic (search for git-core) or in a terminal type `apt-get install git-core`

- other distro's : search your package manager for git


**2) learn how to use Linguist**

The Linguist translator manual can be found here : http://qt-project.org/doc/qt-5/linguist-translators.html


**3) get the latest sourcecode**

It's best to create a working directory somewhere (doesn't really matter where), open a terminal and cd into that directory. For example :

    $ mkdir /home/myname/workdir
    $ cd /home/myname/workdir

now get the sourcecode :

    $ git clone git://github.com/hydrogen-music/hydrogen.git

This will create a directory called 'hydrogen' in the current dir and put all sourcecode in that directory (approx 16MB of files)


**4) translate your .ts file**

goto /home/myname/workdir/hydrogen/data/i18n, and run the updatescript :

    $ cd /home/myname/workdir/hydrogen/data/i18n
    $ ./updateTranslations.sh

now open the .ts file in Linguist that you want to translate (hydrogen.it.ts for Italian, hydrogen.ru.ts for Russian ...) and start translating


**5) build Hydrogen from source**

When you are done with your translation, or you want to see the intermediate result of all your hard labour you will need to build Hydrogen from source. Dont worry ! It's not that difficult and remember that you can always ask questions on the [devel mailing list](https://lists.sourceforge.net/lists/listinfo/hydrogen-devel) (and you will get an answer quickly from the famous hyper-fast-responding-developers!)

You can find more info about building Hydrogen [here](home#wiki-building-hydrogen-from-source)


**6) fix issues**

There is a chance that your translated strings are shorter or longer than the original English string. In some cases this can mess up the gui. If that is the case you should take a screenshot of the issue and mail it (+ an explanation of the problem) to the devel mailing list. Then we can see what the options are (change the text or the gui, or ...)


**7) mail the .ts file**

Once you are happy with the result of your work (all strings have been translated + the complete gui looks good) you can mail your .ts file to the [devel mailing list](https://lists.sourceforge.net/lists/listinfo/hydrogen-devel). The file will be checked in and your work will be added to the next build !

If you are comfortable with git and github, please create a git pull request.


### Gui Translations status for 0.9.5 (updated 2011/07/29)

    ------------------|-----------|-----
    hydrogen.cs.ts    | 515/719   | 100%
    hydrogen.de.ts    | 502/719   |  69%
    hydrogen.ca.ts    | 554/555   |  99%
    hydrogen.fr.ts    | 682/719   |  94%
    hydrogen.it.ts    | 481/719   |  66%
    hydrogen.nl.ts    | 443/719   | 100%
    hydrogen.pt_BR.ts | 1/719     |   0%
    hydrogen.sv.ts    | 1/719     |   0%
    hydrogen.es.ts    | 696/719   |  96%
    hydrogen.hu_HU.ts | 1/719     |   0%
    hydrogen.ja.ts    | 1/719     |   0%
    hydrogen.pl.ts    | 363/719   |  50%
    hydrogen.ru.ts    | 675/719   |  93%
    hydrogen.hr.ts    | 513/719   |  71%
    hydrogen.el.ts    | 306/311   |  42%


### Gui Translations status for 0.9.6 (updated 2014/02/11)

    ------------------|----
    hydrogen.cs.ts    | 66%
    hydrogen.de.ts    | 81%
    hydrogen.ca.ts    | 99%
    hydrogen.fr.ts    | 91%
    hydrogen.it.ts    | 97%
    hydrogen.nl.ts    | 57%
    hydrogen.pt_BR.ts | 0%
    hydrogen.sv.ts    | 0%
    hydrogen.es.ts    | 89%
    hydrogen.hu_HU.ts | 0%
    hydrogen.ja.ts    | 91%
    hydrogen.pl.ts    | 47%
    hydrogen.ru.ts    | 92%
    hydrogen.hr.ts    | 66%
    hydrogen.el.ts    | 40%
    hydrogen.gl.ts    | 99%
    hydrogen.sr.ts    | 95%
    ------------------|----

### Gui Translators (updated 2011/05/11)
<table>
<tr> <td>language</td> <td>0.9.4 translators              </td> <td>0.9.5/6 translators           </td></tr>
<tr> <td>it      </td> <td>Alessandro Cominu & Journeyman </td> <td>	                          </td></tr>
<tr> <td>es      </td> <td>Daniel Tonda C & Daryl O'Hara  </td> <td>Chema Martin & Daryl O'Hara   </td></tr>
<tr> <td>ru      </td> <td>Alexandre Prokoudine           </td> <td>Alexandre Prokoudine & Nitro  </td></tr>
<tr> <td>fr      </td> <td>Yan Morin                      </td> <td>Olivier Humbert & DYP         </td></tr>
<tr> <td>pt_BR   </td> <td>	-                         </td> <td>                              </td></tr>
<tr> <td>hu_HU   </td> <td>	-                         </td> <td>                              </td></tr>
<tr> <td>pl      </td> <td>	-	                  </td> <td>                              </td></tr>
<tr> <td>nl      </td> <td>aikie & Pieter Van Isacker     </td> <td>Dave Stikkolorum              </td></tr>
<tr> <td>ja      </td> <td>-	                          </td> <td>                              </td></tr>
<tr> <td>de      </td> <td>Simon Donike	                  </td> <td>                              </td></tr>
<tr> <td>sv      </td> <td>-	                          </td> <td>                              </td></tr>
<tr> <td>hr      </td> <td>Mario Kozjak                   </td> <td>                              </td></tr>
<tr> <td>ky      </td> <td>-	                          </td> <td>Ualmaz                        </td></tr>
<tr> <td>cs      </td> <td>-	                          </td> <td>Adam Radimersky (Aidamos)     </td></tr>
<tr> <td>el      </td> <td>-	                          </td> <td>Nikos Papadopoylos            </td></tr>
</table>

## Manual / Tutorial Translations
The manual (and tutorial) uses a new format since it was rewritten for the 0.9.4 release. We're now using a PO-based translation system which is based on the docbook xml files.

###Steps needed: overview

**1)** install the tools

**2)** get the latest sources via git

**3)** translate the .po file(s)

**4)** transform the docbook xml files into html

**5)** email the .po file to the hydrogen-devel mailing list.


###In detail :


**1) install the tools**

You will need xmlto, po2xml, xml2po and the DocBook XML DTD's. These are part of the following packages : xmlto poxml docbook-xml libxml2-utils. Instal via synaptic or command-line :

`$ sudo apt-get install xmlto poxml docbook-xml libxml2-utils`


**2) get the latest git sources**

See the Gui section above (item 3)


**3) translate the .po file**

First of all goto the doc directory and check if a .po file exists for your language :

    $ cd /home/myname/workdir/hydrogen/data/doc
    $ ls *.po
If you dont see a file called manual_XX.po (replace XX by your language code) you can create a .po-file for your language like this :

`$ cp manual.pot manual_XX.po `
(replace XX by your language code)

Now you can open your .po file in your favorite .po file editor : [lokalize](http://userbase.kde.org/Lokalize) (previously 'kbabel'), [Gtranslator](https://wiki.gnome.org/Apps/Gtranslator), [PoEdit](http://www.poedit.net/) to name just a few, and start translating
(For the tutorial you need to work with the tutorial_XX.po files)


**4) execute "make" to transform the docbook xml files into html**

Do this by executing this command :

 `$ make manual_XX.html`

This will generate a html so you can see the result of your work


**5) send us your work**

You can email the .po file to the [devel mailing list](https://lists.sourceforge.net/lists/listinfo/hydrogen-devel).

If you are comfortable with git and github, please create a git pull request.


See data/doc/README.DOCUMENTATION.txt for more info (Or view it directly on github : https://github.com/hydrogen-music/hydrogen/blob/master/data/doc/README.DOCUMENTATION.txt)