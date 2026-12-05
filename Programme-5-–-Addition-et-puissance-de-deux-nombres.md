<html>
<body>
<!--StartFragment--><p><span><strong>Fichier :</strong></span> <code>Addition.py</code></p><p><span><strong>Objectif :</strong></span> Demander deux nombres à l'utilisateur, calculer leur addition et leur puissance, puis proposer de recommencer.</p><h3><strong>Code Python</strong></h3><div><div><pre dir="ltr"><code>reponse = "oui"while reponse == "oui":    valeur1 = float(input("Quel est le 1ère valeur ? "))    valeur2 = float(input("Quel est le 2ème valeur ? "))    print("le valeur de", valeur1, "+", valeur2, "=", valeur1 + valeur2)    print("le valeur de", valeur1, "^", valeur2, "=", valeur1 ** valeur2)    reponse = input("Voulez-vous continuer ? ")    reponse = reponse.lower()    print(reponse)    reponse = reponse.strip()    print(reponse)print("fin du programme")</code></pre></div><div></div></div><h3><strong>Explication des commandes</strong></h3><div><div>
Commande | Utilité
-- | --
reponse = "oui" | Initialise la réponse pour démarrer la boucle.
while | Répète les calculs tant que la réponse est « oui ».
input() | Demande à l'utilisateur de saisir un nombre.
float() | Convertit une saisie en nombre décimal.
valeur1 et valeur2 | Variables contenant les deux nombres saisis.
+ | Effectue une addition.
** | Effectue une élévation à la puissance.
lower() | Convertit la réponse en minuscules.
strip() | Supprime les espaces inutiles au début et à la fin.
print() | Affiche les résultats des calculs.

</div></div><p><span><strong>Exemple d'exécution :</strong></span></p><div><div><pre dir="ltr"><code data-language="plaintext">Quel est le 1ère valeur ? 5
Quel est le 2ème valeur ? 2

le valeur de 5.0 + 2.0 = 7.0
le valeur de 5.0 ^ 2.0 = 25.0

Voulez-vous continuer ? non
fin du programme</code></pre></div></div><p><span><strong>Conclusion :</strong></span> Ce programme permet de découvrir les opérations mathématiques en Python, la conversion des données avec <code>float()</code> et l'utilisation d'une boucle pour répéter les calculs.</p><!--EndFragment-->
</body>
</html>