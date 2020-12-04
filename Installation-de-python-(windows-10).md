### Modules nécessaires

* pandas 
* xlrd

### Erreurs

Si sous windows une erreur de ce type apparait

`** On entry to DGEBAL parameter number  3 had an illegal value                                     ** On entry to DGEHRD  parameter number  2 had an illegal value                                    ** On entry to DORGHR DORGQR parameter number  2 had an illegal value                              ** On entry to DHSEQR parameter number  4 had an illegal value                                    Traceback (most recent call last):                                                                   File "C:\Users\cartm\Downloads\bdd.py", line 3, in <module>                                          import pandas as pd                                                                              File "C:\Users\cartm\AppData\Local\Programs\Python\Python39\lib\site-packages\pandas\__init__.py", line 11, in <module>                                                                                 __import__(dependency)                                                                           File "C:\Users\cartm\AppData\Local\Programs\Python\Python39\lib\site-packages\numpy\__init__.py", line 305, in <module>                                                                                 _win_os_check()                                                                                  File "C:\Users\cartm\AppData\Local\Programs\Python\Python39\lib\site-packages\numpy\__init__.py", line 302, in _win_os_check                                                                            raise RuntimeError(msg.format(__file__)) from None                                             RuntimeError: The current Numpy installation ('C:\\Users\\cartm\\AppData\\Local\\Programs\\Python\\Python39\\lib\\site-packages\\numpy\\__init__.py') fails to pass a sanity check due to a bug in the windows runtime. See this issue for more information: https://tinyurl.com/y3dm3h86   `

Bug connu avec numpy, il faut installer une ancienne version :

`pip install numpy==1.19.3`

### Installation de python et des modules necessaires

#### Désinstallation d´anciennes versions de Python 

Dans _Paramètres_ aller dans _Applications_ et désinstaller toute version de python pré-existante

![](https://raw.githubusercontent.com/namtruc/catalogue_lfds/main/fichiers_test/003.png)

#### Installation complète

Télécharger l´application Python depuis le site officiel. Choisir _Latest Python 3 Release - Python 3.x.x_

https://www.python.org/downloads/windows/

Lors de l´installation bien penser à cocher la case _Add Python to path_ **Très important**

Faire une installation classique en cliquant ensuite sur _install now_

![](https://raw.githubusercontent.com/namtruc/catalogue_lfds/main/fichiers_test/external-content.duckduckgo.com.png)

#### Installation des modules

Dans la barre de recherche en bas a droite du bureau taper _cmd_ et lancer l´application _invite de commande_ qui apparait

![](https://raw.githubusercontent.com/namtruc/catalogue_lfds/main/fichiers_test/002.png)

Taper 

`pip install pandas xlrd̈́`    

Puis

`pip install numpy==1.19.3`

La dernière ligne affichée dans l´invite de commande doit être `successfully installed xxxx`

![](https://raw.githubusercontent.com/namtruc/catalogue_lfds/main/fichiers_test/005.png)

#### Lancer le script

Un double-clique sur le script suffit à le lancer dans des conditions normales.

_A noter_ : En cas d´erreur dans l´execution du script, la fenêtre ouverte se fermera immédiatement.

Pour lancer le script à partir de la console (préférable) 

* Avec l´explorateur de fichiers se placer dans le dossier contenant le script.
* Cliquer sur _Ouvrir Windows Power Shell_
* Taper `python nom_du_script`, dans notre cas `python bdd.py`

![](https://raw.githubusercontent.com/namtruc/catalogue_lfds/main/fichiers_test/001.png)

![](https://raw.githubusercontent.com/namtruc/catalogue_lfds/main/fichiers_test/004.png)