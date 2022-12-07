Pour lancer le launcher et Minecraft, vous aurez besoin de Java, alors voici un petit guide de sa mise en place.

# Télécharger Java 17
Téléchargez la version de Java 17 compatible avec votre machine, il est conseillé de le télécharger sur le site officiel [d'Oracle](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html) (propriétaire de Java).
N'importe quelle version de Java fonctionnera tant que c'est la 17.

# Mise en place sous Windows
## Gestion des fichiers
### Installateur .exe ou .msi
Lancez l'installateur et suivez les étapes.
### Archive compressée (.zip)
Extrayez le contenu du zip dans votre dossier Program Files\Java ('C:\Program Files\Java' pour Windows 64bits ou 'C:\Program Files(x86)\Java' pour Windows 32bits)
Vérifiez si dans le dossier '..\Java\jdk-17.x.x', vous trouvez bien directement les dossiers bin\, lib\ ect.
![Exemple de jdk installé corectement](https://user-images.githubusercontent.com/97166376/206008124-f5551c88-92c6-4b4f-b6e8-0dccad64a82a.png)
Si ce n'est pas le cas, faites en sortes que si.

## Variables d'environnement système
Allez dans les variables d'environnement système (vous pouvez les trouver dans la barre de recherche Windows), vous tombez sur la fenêtre ci-dessous.
![1ere fenêtre variables d'env](https://media.discordapp.net/attachments/1046825570488565780/1046827726155284591/image.png)
<br> <br>
Cliquez sur 'Variables d'environnement', vous arrivez sur la fenêtre ci-dessous.
<br>
![Variables](https://user-images.githubusercontent.com/97166376/206314911-d0d4732c-bedb-484c-94a4-8994b835f829.png)
<br> <br>
Trouvez la variable 'JAVA_HOME', si vous ne la trouvez pas, créez-la avec comme valeur le dossier de destination de Java que vous venez d'installer (comme sur l'image au dessus).
Ajoutez ensuite la valeur '%JAVA_HOME%\bin à la variable 'Path' (comme sur l'image également).
<br> <br>
**Votre Java 17 est normalement bien installé !**
