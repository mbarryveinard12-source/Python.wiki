<html><body>
<!--StartFragment--><p><span><strong>Fichier :</strong></span> <code>HelloMan-inf.py</code></p><p><span><strong>Objectif :</strong></span> Demander le nom de l'utilisateur et répéter le programme tant que celui-ci répond « oui ».</p><h3><strong>Code Python</strong></h3><div><div><pre dir="ltr"><code>reponse = "oui"while reponse == "oui":    nom = input("Quel est votre nom ? ")    print("Bienvenue", nom)    reponse = input("Voulez-vous continuer ? ")    reponse = reponse.lower()    print(reponse)    reponse = reponse.strip()    print(reponse)print("fin du programme")</code></pre></div><div></div></div><h3><strong>Explication des commandes</strong></h3><div><div>
Commande | Utilité
-- | --
reponse = "oui" | Initialise la variable pour démarrer la boucle.
while | Répète les instructions tant qu'une condition est vraie.
== | Vérifie si deux valeurs sont égales.
: | Délimite le début du bloc de la boucle.
input() | Récupère une réponse saisie par l'utilisateur.
lower() | Convertit les lettres en minuscules.
print() | Affiche une information dans la console.
strip() | Supprime les espaces au début et à la fin d'une chaîne de caractères.

</div></div><p><span><strong>Exemple d'exécution :</strong></span></p><div><div><pre dir="ltr"><code data-language="plaintext">Quel est votre nom ? Alex
Bienvenue Alex
Voulez-vous continuer ? OUI
oui
oui
Quel est votre nom ?</code></pre></div></div><p>Si l'utilisateur répond autre chose que « oui », la boucle s'arrête et le programme affiche :</p><div><div><pre dir="ltr"><code data-language="plaintext">fin du programme</code></pre></div></div><p><span><strong>Conclusion :</strong></span> Ce programme permet d'apprendre à utiliser une boucle <code>while</code>, à vérifier une condition et à manipuler les chaînes de caractères avec <code>lower()</code> et <code>strip()</code>.</p><!--EndFragment-->
</body>
</html>