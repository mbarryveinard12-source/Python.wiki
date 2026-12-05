<html>
<body>
<!--StartFragment--><p><span><span><strong>ichier :</strong></span></span> <code><span>Jlog01.py</span></code></p><p><span><span><strong>Objectif :</strong></span></span><span> Créer un petit système de connexion qui demande le nom d'utilisateur, enregistre ce nom dans un fichier journal (</span><code><span>log.txt</span></code><span>) et propose de recommencer.</span></p><h3><span><strong>Code Python</strong></span></h3><div><div><pre dir="ltr"><code># Crée et initialise la variable (reponse)reponse = "oui"# Crée une boucle conditionnellewhile reponse == "oui":    # Demander la saisie du nom d'utilisateur    id = input("Saisir votre nom d'utilisateur ? ")    # Enregistrer le nom dans le fichier log.txt    fi = open("log.txt", "w", encoding="utf8")    fi.write(id)    print("Bienvenue", id)    print("fin de connexion")    reponse = input("Voulez-vous vous reconnecter [oui/non] ?")    reponse = reponse.strip()    reponse = reponse.lower()</code></pre></div><div></div></div><h3><span><strong>Explication de chaque commande</strong></span></h3><div><div>
Commande | Utilité
-- | --
# | Permet d'ajouter un commentaire dans le code. Il n'est pas exécuté par Python.
reponse = "oui" | Initialise la variable pour démarrer la boucle.
while | Répète les instructions tant que la condition est vraie.
== | Vérifie si deux valeurs sont égales.
input() | Demande à l'utilisateur de saisir son nom.
id | Variable qui stocke le nom d'utilisateur saisi.
open() | Ouvre un fichier ou le crée s'il n'existe pas.
"log.txt" | Nom du fichier journal dans lequel les informations sont enregistrées.
"w" | Ouvre le fichier en mode écriture et remplace son ancien contenu.
encoding="utf8" | Définit l'encodage du fichier pour gérer correctement les caractères accentués.
fi | Variable qui représente le fichier ouvert.
write() | Écrit le nom d'utilisateur dans le fichier.
print() | Affiche un message dans la console.
strip() | Supprime les espaces au début et à la fin de la réponse.
lower() | Convertit la réponse en minuscules.

</div></div><h3><span><strong>Exemple d'exécution</strong></span></h3><div><div><pre dir="ltr"><code data-language="plaintext">Saisir votre nom d'utilisateur ? Alex
Bienvenue Alex
fin de connexion
Voulez-vous vous reconnecter [oui/non] ? oui
Saisir votre nom d'utilisateur ?</code></pre></div></div><h3><span><strong>Résultat dans le fichier log.txt</strong></span></h3><p><span>Après la saisie du nom Alex, le fichier </span><code><span>log.txt</span></code><span> contient :</span></p><div><div><pre dir="ltr"><code data-language="plaintext">Alex</code></pre></div></div><h3><span><strong>Explication du fonctionnement</strong></span></h3><ol><li><div><div><p><span>Le programme initialise la variable </span><code><span>reponse</span></code><span> avec la valeur </span><code><span>oui</span></code><span>.</span></p></div></div></li><li><div><div><p><span>La boucle </span><code><span>while</span></code><span> démarre puisque la condition est vraie.</span></p></div></div></li><li><div><div><p><span>La commande </span><code><span>input()</span></code><span> demande le nom d'utilisateur.</span></p></div></div></li><li><div><div><p><span>La commande </span><code><span>open()</span></code><span> ouvre le fichier </span><code><span>log.txt</span></code><span> en mode écriture.</span></p></div></div></li><li><div><div><p><span>La commande </span><code><span>write()</span></code><span> enregistre le nom dans le fichier.</span></p></div></div></li><li><div><div><p><span>La commande </span><code><span>print()</span></code><span> affiche un message de bienvenue.</span></p></div></div></li><li><div><div><p><span>Le programme demande si l'utilisateur souhaite recommencer.</span></p></div></div></li><li><div><div><p><span>Les commandes </span><code><span>strip()</span></code><span> et </span><code><span>lower()</span></code><span> nettoient et uniformisent la réponse.</span></p></div></div></li><li><div><div><p><span>Si la réponse est différente de </span><code><span>oui</span></code><span>, la boucle s'arrête.</span></p></div></div></li></ol><h3><span><strong>Conclusion</strong></span></h3><p><span>Ce programme permet de découvrir la gestion des fichiers en Python. Il introduit notamment les commandes </span><code><span>open()</span></code><span> et </span><code><span>write()</span></code><span>, qui permettent respectivement d'ouvrir un fichier et d'y enregistrer des informations.</span></p><p><span><span><strong>Remarque technique :</strong></span></span><span> le programme fourni utilise le mode </span><code><span>"w"</span></code><span>. Cela signifie que chaque nouvelle connexion remplace le contenu précédent de </span><code><span>log.txt</span></code><span>. De plus, le fichier n'est pas explicitement fermé dans le code d'origine. Ce programme enregistre uniquement le nom d'utilisateur, pas la date et l'heure, malgré le commentaire présent dans le fichier source.</span></p><!--EndFragment-->
</body>
</html>