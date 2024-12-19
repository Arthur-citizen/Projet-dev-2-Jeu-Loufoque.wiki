https://github.com/Arthur-citizen/Projet-dev-2-Jeu-Loufoque/blob/main/model.py#L307
```python
    def reponse_random(self):
        '''
        - écrit si la réponse est bonne ou pas dans la fenêtre tkinker
        - rend le boutton innacessible après l'avoir pressé
        - ferme la fenêtre après 2 sec suivant la pression du boutton
        PRE: 
            - La méthode est appelée dans un contexte où `self.reponse_correcte` est défini comme un booléen.
        POST: 
            - Le texte affiché dans `self.result_wav` reflète l'état de `self.reponse_correcte`.
            - Le bouton est désactivé.
            - La fenêtre est détruite après 2 secondes.
        '''
        if self.reponse_correcte:
            self.result_wav.set("Réponse correcte!")
            print("Réponse correcte!")
        else:
            self.result_wav.set("Réponse incorrecte")
            print("Réponse incorrecte!")
        self.bouton_wav.config(state=tk.DISABLED) #désactive le bouton après validation
        self.fenetre_wav.after(2000, self.fenetre_wav.destroy) #ferme la fenêtre après 2 sec
```

[ligne 123](https://github.com/Arthur-citizen/Projet-dev-2-Jeu-Loufoque/blob/main/model.py#L328)
```python
    def lancer(self):
        """
        - lance le mini-jeu
        - vérifie si les fichiers .wav existes
        - joue un fichier .wav choisi au hasard dans la liste wav
        - crée une fenêtre pour donner la réponse la réussite de ce mini-jeu est défini par une fonction random
        PRE:  
            - la bibliothèque playsound est installée
        POST:
            - raise : FileNotFoundError: pas trouvé les fichier .wav
            - si les fichiers ".wav" ne se joue pas un message est affiché dans la console.
            - si la fenêtre de réponse ne s'affiche pas un message est affiché dans la console.
        """

        self.chemin_fichier = random.choice(self.chemin_fichier_wav) #un fichier aléatoire
        print(self.chemin_fichier)
        print(self.chemin_fichier_wav)
        if not os.path.exists(self.chemin_fichier):
            raise FileNotFoundError(f"Fichier WAV introuvable : {self.chemin_fichier}")
        
        self.reponse_correcte = random.choice([True, False])
        #joue le fichier wav
        print("Quelle titre te vient en tête ?")
        try:
            print(f"Lecture du fichier : HAHA tu pensais avoir la réponse comme ça ??!!!")
            playsound(self.chemin_fichier)
        except Exception as e:
            print(f"Erreur lors de la lecture du fichier wav : {e}")
            print("Est-ce que la librairie playsound 1.2.2 est bine installé")
        try:
            self.fenetre_wav = tk.Tk()            
            self.fenetre_wav.title("Mini-jeu de musique")

            #explication
            self.label_wav = tk.Label(self.fenetre_wav, text="Entrez votre réponse:")
            
            #champ de saisie
            self.entry_wav = tk.Entry(self.fenetre_wav)
            
            #variable affiche résultat
            self.result_wav = tk.StringVar(self.fenetre_wav)
            self.result_wav.set("")
            self.result_label_wav = tk.Label(self.fenetre_wav, textvariable=self.result_wav)
            
            #bouton pour valider
            self.bouton_wav = tk.Button(self.fenetre_wav, text="Valider", command=self.reponse_random)
            
            self.label_wav.pack()
            self.entry_wav.pack()
            self.result_label_wav.pack()
            self.bouton_wav.pack()

            self.fenetre_wav.mainloop()
        except:
            print("Erreur pour la création de la fenêtre de réponse")
```
[ligne 235](https://github.com/Arthur-citizen/Projet-dev-2-Jeu-Loufoque/blob/main/gui.py#L65)
```python
    def animate_gif(self):
        """
        - la fonction utiilise le GIF bg.gif, sépare toutes les images composants le GIF dans une liste
        - fais défiler la liste d'image avec un intervalle de 25 millisecondes entre chaque image 
        PRE: 
            - les images du gif présente dans l'ordre dans la liste self.gif_frames.
            - self.current_frame à bien été initialisé dans le init.
        POST: 
            - si la la fonction animate_gif rencontre un problème un message est affiché en console.
        """
        try:
            self.current_frame = (self.current_frame + 1) % len(self.gif_frames)
            self.background_label.configure(image=self.gif_frames[self.current_frame])
            self.fenetre.after(25, self.animate_gif)
        except:
            print("erreur fonction anime_gif")
```
[ligne 423](https://github.com/Arthur-citizen/Projet-dev-2-Jeu-Loufoque/blob/main/model.py#L272)
```python
    def lancer_de(self):
        """
        Cette fonction simule un lancé de dé à 6 côté, ensuite elle met le plateau de jeu à jour en fontion de la case sur où atterit le joueur. 
        Elle renvoie le résultat du lancé de dé dans  le variable 'num'.
        PRE:
            - joueur.pos doit être un int
        POST:
            - le joueur avance de 1 à 6 cases
            - en fonction du type de case sur où le joueur fini un jeu, mini-jeu, rien ou la fin du jeu
            - 60% de chance d'avoir un défi si le joueur tombe sur une case défi
            
            
        """
        num = random.randint(1,6)
        self.joueur.pos += (num if (self.joueur.pos + num) < len(self.cases) else len(self.cases)-1-self.joueur.pos)
        self.afficherPlateau()

        if self.cases[self.joueur.pos].type == "JEU" :
            self.root.update_idletasks()

            random.choice(self.jeu).lancer()

        elif self.cases[self.joueur.pos].type == "EVENT":
            self.fairePlateau()
            self.clear_matrice()
            self.update_pos_in_case()
            self.tailleCase=self.calculateCaseSize()
            self.afficherPlateau()
        elif self.cases[self.joueur.pos].type == "ARRIVE":
            print("win gg")
            self.root.quit()

        else:
            if random.randint(1,10) > 4:
                t=(random.choice(self.defi))
                if type(t)== list:
                    t=random.choice(t)
                print(t)
```
[ligne 491](https://github.com/Arthur-citizen/Projet-dev-2-Jeu-Loufoque/blob/main/gui.py#L167)
```python
    def afficher(self):
        """
        Cette fonction initialise l'affichage du plateau de jeu

        PRE:
            - largeur_Fenetre et hauteur_fenetre doivent être un int  
        POST:
            - crée un canvas pour le plateau de jeu
            - ajoute le bouton de lancé de dé
            - affiche le tableau initial
            - démarre la boucle principal avec mainloop()
        """
        self.root = tk.Tk()
        self.root.title("Plateau Interface")


        self.tailleCase = self.calculateCaseSize()


        self.canvas = tk.Canvas(self.root, width=self.largeur_Fenetre, height=self.hauteur_Fenetre)
        self.canvas.pack()

        bouton_De = tk.Button(self.root, text="Lancer le dé", command=self.lancerDe)
        bouton_De.pack()
        self.afficherPlateau()

        self.root.mainloop()