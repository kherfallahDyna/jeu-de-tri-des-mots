
1. INTRODUCTION

Ce programme Python a pour objectif de créer un jeu éducatif permettant à l’utilisateur de reconstituer des mots à partir de lettres mélangées.
Il s’exécute dans une fenêtre graphique grâce à la bibliothèque Tkinter.
À chaque tentative, le joueur doit écrire le mot correct, puis le jeu propose automatiquement un nouveau mot.
Le programme rend l’apprentissage du vocabulaire plus amusant grâce à des messages interactifs.

2. OBJECTIFS DU PROJET

a) Afficher un mot mélangé aléatoirement.
b) Permettre à l’utilisateur de saisir le mot correct.
c) Vérifier automatiquement la réponse.
d) Afficher un message de réussite ou d’échec.
e) Générer un nouveau mot après chaque tentative.
f) Utiliser une interface graphique simple et claire.

✅ LE CODE UTILISÉ POUR CE PROJET

import tkinter as tk
import random

root = tk.Tk()
root.title("Lettres en Désordre")
root.geometry("500x310")

# Liste de mots difficiles mais connus
mots = [
    "extraordinaire",
    "responsabilite",
    "communication",
    "microscopique",
    "hypothese",
    "phenomenal",
    "developpement",
    "inaccessibilite",
    "caracteristique",
    "incomprehensible"
]

phrases_rate = [
    "Non... tu viens d'inventer un nouveau mot.",
    "Presque ! Mais ça ne se trouve dans aucun dictionnaire.",
    "Toujours pas. Ce mot refuse d'être deviné.",
    "Incorrect. Mais j'aime ton imagination.",
    "Encore faux. Essaie une autre combinaison."
]

def nouveau_mot():
    global mot_correct, mot_melange
    mot_correct = random.choice(mots)
    lettres = list(mot_correct)
    random.shuffle(lettres)
    mot_melange = "".join(lettres)
    label_mot.config(text=mot_melange)
    entree.delete(0, tk.END)
    resultat.config(text="")

def verifier():
    reponse = entree.get().strip().lower()
    if reponse == "":
        resultat.config(text="Écris le mot formé correctement.")
        return
    
    if reponse == mot_correct:
        resultat.config(text=f"Bravo ! Le mot était : {mot_correct}")
    else:
        resultat.config(text=random.choice(phrases_rate))
    
    root.after(1500, nouveau_mot) # Nouveau mot après 1,5 secondes

# Interface
tk.Label(root, text="Remets les lettres dans le bon ordre :", font=("Arial", 15)).pack(pady=10)

label_mot = tk.Label(root, text="", font=("Arial", 25))
label_mot.pack(pady=10)

entree = tk.Entry(root, font=("Arial", 14))
entree.pack()

tk.Button(root, text="Valider", font=("Arial", 13), command=verifier).pack(pady=10)

resultat = tk.Label(root, text="", font=("Arial", 12), wraplength=450)
resultat.pack(pady=20)

nouveau_mot()
root.mainloop()

3. PRÉSENTATION DU CODEimport tkinter as tk

👉 Importe la bibliothèque Tkinter qui permet de créer des fenêtres, boutons, champs de texte, etc.

import random

👉 Importe le module random pour choisir des mots au hasard et mélanger les lettres.

✅ 2. CRÉATION DE LA FENÊTRE

root = tk.Tk()

👉 Crée la fenêtre principale du programme.

root.title("Lettres en Désordre")

👉 Donne un titre à la fenêtre.

root.geometry("500x310")

👉 Définit la taille de la fenêtre : 500 pixels de large et 310 de haut.

✅ 3. LISTE DES MOTS

mots = [

👉 Crée une liste qui contient tous les mots à deviner.

"extraordinaire",
"responsabilite",
"communication",
"microscopique",
"hypothese",
"phenomenal",
"developpement",
"inaccessibilite",
"caracteristique",
"incomprehensible"
]

👉 Ce sont les mots utilisés dans le jeu.

✅ 4. LISTE DES PHRASES EN CAS D'ERREUR

phrases_rate = [

👉 Liste des phrases affichées quand la réponse est fausse.

"Non... tu viens d'inventer un nouveau mot.",
"Presque ! Mais ça ne se trouve dans aucun dictionnaire.",
"Toujours pas. Ce mot refuse d'être deviné.",
"Incorrect. Mais j'aime ton imagination.",
"Encore faux. Essaie une autre combinaison."
]

👉 Ce sont les messages humoristiques d’erreur.

✅ 5. FONCTION nouveau_mot()

def nouveau_mot():

👉 Crée une fonction qui génère un nouveau mot mélangé.

global mot_correct, mot_melange

👉 Permet d’utiliser les variables dans tout le programme.

mot_correct = random.choice(mots)

👉 Choisit un mot au hasard dans la liste.

lettres = list(mot_correct)

👉 Transforme le mot en liste de lettres.

random.shuffle(lettres)

👉 Mélange les lettres au hasard.

mot_melange = "".join(lettres)

👉 Recolle les lettres mélangées pour former un nouveau mot.

label_mot.config(text=mot_melange)

👉 Affiche le mot mélangé dans la fenêtre.

entree.delete(0, tk.END)

👉 Efface ce que l’utilisateur a écrit dans la zone de texte.

resultat.config(text="")

👉 Efface le message précédent.

✅ 6. FONCTION verifier()

def verifier():

👉 Crée la fonction qui vérifie la réponse de l’utilisateur.

reponse = entree.get().strip().lower()

👉 Récupère le texte tapé, enlève les espaces et met tout en minuscule.

if reponse == "":

👉 Vérifie si l’utilisateur n’a rien écrit.

resultat.config(text="Écris le mot formé correctement.")

👉 Affiche un message si rien n’est écrit.

return

👉 Arrête la fonction.

if reponse == mot_correct:

👉 Vérifie si la réponse est correcte.

resultat.config(text=f"Bravo ! Le mot était : {mot_correct}")

👉 Affiche un message de victoire.

else:

👉 Sinon, la réponse est fausse.

resultat.config(text=random.choice(phrases_rate))

👉 Affiche une phrase d’erreur au hasard.

root.after(1500, nouveau_mot)

👉 Attend 1,5 seconde, puis affiche un nouveau mot.

✅ 7. INTERFACE GRAPHIQUE

tk.Label(root, text="Remets les lettres dans le bon ordre :", font=("Arial", 15)).pack(pady=10)

👉 Affiche le texte principal.

label_mot = tk.Label(root, text="", font=("Arial", 25))

👉 Crée l’endroit où apparaît le mot mélangé.

label_mot.pack(pady=10)

👉 L’affiche dans la fenêtre.

entree = tk.Entry(root, font=("Arial", 14))

👉 Crée la zone où l’utilisateur tape le mot.

entree.pack()

👉 L’affiche.

tk.Button(root, text="Valider", font=("Arial", 13), command=verifier).pack(pady=10)

👉 Crée un bouton qui vérifie la réponse.

resultat = tk.Label(root, text="", font=("Arial", 12), wraplength=450)

👉 Zone où s’affichent les messages.

resultat.pack(pady=20)

👉 L’affiche dans la fenêtre.

✅ 8. LANCEMENT DU JEU

nouveau_mot()

👉 Affiche le premier mot au démarrage du jeu.

root.mainloop()

👉 Lance la boucle principale de la fenêtre.

4. CONCLUSION

Ce programme Python permet de créer un jeu éducatif interactif basé sur la reconstitution de mots.
Il combine :

L’interface graphique avec Tkinter

La gestion des mots aléatoires

Les événements

Les fonctions

La programmation interactive.





