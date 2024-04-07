## Problem

Hydrogen fails to open songs with non-ASCII characters in file name or path on **Windows**.

## What's going wrong?

When starting Hydrogen by double-clicking a song file or when using the `-s` or `-p` command line options the path of the particular file is handed to Hydrogen using the system's encoding. If the encoding is e.g. `windows-2151` and the file name or path contains e.g. Cyrillic or Japanese characters, all non-Latin-1 characters are lost and Hydrogen has no way to determine the correct path of the song and won't be able to open it.

## Solution

You have to enforce UTF-8 encoding on your system. (Which is most probably a very good idea anyway since you are using non-ASCII filesnames).

Open **Preferences** and enter `Time & Language` settings

![utf8-1](https://github.com/hydrogen-music/hydrogen/assets/14164547/4362dbce-0ab4-46e7-9992-801b080494b7)

Select `Language`

![utf8-2](https://github.com/hydrogen-music/hydrogen/assets/14164547/49b61271-c57f-462e-900a-7c8ad011763c)

Select `Administrative language settings`

![utf8-3](https://github.com/hydrogen-music/hydrogen/assets/14164547/24f946f1-3d20-4cdc-81a7-cc93d91350cd)

Select `Change system locale...`

![utf8-4](https://github.com/hydrogen-music/hydrogen/assets/14164547/5f175ecb-6912-4740-b611-f324921492a1)

Activate `Use Unicode UTF-8 for worldwide language support`

![utf8-5](https://github.com/hydrogen-music/hydrogen/assets/14164547/827b5244-da9d-4160-b7a3-8525c04cbd42)
