https://github.com/Arthur-citizen/Projet-dev-2-Jeu-Loufoque/blob/main/main.py

```python     
       def update_pos_in_case(self):
        """
        La méthode va mettre a jour la position de chaque case

        PRE : -L'attribut Cases doit être non vide et être une liste d'objet Case
              -L'attribut Plateau doit être une liste de liste d'objet Case
        POST : Met a jour la postition de chaque case dans l'attribut Cases
        """
        previous=None
        act = self.trouveDepart()
        self.cases[0].position = act
        for i in range(1,len(self.cases)):

            voisins = [(act[0] + 1, act[1]), (act[0] - 1, act[1]), (act[0], act[1] + 1), (act[0], act[1] - 1)]
            for v in voisins:
                if 0 <= v[0] < len(self.plateau) and 0 <= v[1] < len(self.plateau[0]) and self.plateau[v[0]][v[1]].type != "VIDE" and v != previous:
                    self.cases[i].position = v
                    previous=act
                    act=v
                    break
```


```python     
        def create_cases(self):
        """
        On fait en sorte d'avoir un certain nbCase de différent avec un type choisis aléatoirement, on commence toujours avec une case
        départ et fini par une case arrivé

        PRE : nbCase : int >= 0
        POST : - Creer l'attribut cases qui contient une liste d'object Case
        """
        self.cases = [Case("DEPART")]
        eventProb = 0.025
        miniProb = 0.05
        possiblilite = ["NEUTRE", "JEU", "EVENT"]
        probabilites = [1 - miniProb - eventProb, miniProb, eventProb]  #probabilité associé au différente possibilié, il faudrait en faire un dictionnaire

        for i in range(self.nbCases+2):
            type = random.choices(possiblilite, weights=probabilites, k=1)[0]  # choisis un type de cases alléatoirement en fonction des probabilité
            self.cases.append(Case(type))
            if type == "JEU":
                probabilites[0], probabilites[1], probabilites[2] = 1 - miniProb - (                # Ca caluc les prob, si un type est choisis ça met ses prob
                            probabilites[2] + eventProb), miniProb, probabilites[2] + eventProb            #par default sinon àa rajoute ses prob par defaut a sa prob actuel
            elif type == "EVENT":
                probabilites[0], probabilites[1], probabilites[2] = 1 - eventProb - (probabilites[1] + miniProb), \
                                                                    probabilites[1] + miniProb, eventProb
            else:
                probabilites[0] -= (miniProb + eventProb)
                probabilites[1] += miniProb
                probabilites[2] += eventProb


        self.cases.append(Case("ARRIVE"))
```




```python     
        def faire_plateau(self):
        """
        On essaye de faire placer toute les cases de self.cases l'une a la suite de l'autre de facon aléatoire, une case peut
        toucher une seul autre case et elle doivent rester dans un carré de taille self.size
        PRE : - self.size doit être un int >=0
              - self.cases doit être une liste d'objet Case non vide

        POST : Place dans self.plateau une liste de liste d'Objet case formant un chemin de forme aléatoire
        RAISE : Si aucun placement n'est possible car un nombre trop élévé de case à placé, un erreur est déclanché
        """
        temp = 0 # mettre un .time() pour avoir 220 sec de charge ou moins, on essaye {tentative} fois avec une taille de plateau et apres on augmente la taille

        while temp < 100000:
            tentative = 0
            while tentative < 100:
                try:
                    pos = (random.randint(0, self.size - 1), random.randint(0, self.size - 1))   #position de la case depart
                    plat = [[Case("VIDE") for i in range(self.size)] for j in range(self.size)]      #on remplit le plateau de cases vide
                    ban = {pos}    #stok les positions utilisé
                    for cas in self.cases:
                        plat[pos[0]][pos[1]] = cas

                        nextPos = [(pos[0] + 1, pos[1]), (pos[0] - 1, pos[1]), (pos[0], pos[1] + 1), (pos[0], pos[1] - 1)] # postions des cases dans les 4 directions
                        random.shuffle(nextPos) #change ordre
                        find = False   # nouvelle position trouvé ?
                        while not find and len(nextPos):
                            tryy = nextPos.pop() #on prend une pose pour essayer

                            if tryy not in ban and len(plat) > tryy[0] >= 0 and len(plat) > tryy[1] >= 0 :   # on regarde si la case est déja utilisé ou si elle n'est pas dans les limites
                                voisins = [(tryy[0] + 1, tryy[1]), (tryy[0] - 1, tryy[1]), (tryy[0], tryy[1] + 1),
                                           (tryy[0], tryy[1] - 1)]  # voisin de la case a essayer
                                ok = True   # est ce que tout les voisins sont vides ? (sauf celle de la case précédente car il doit y avoir un poitn d'accrochen entre 2 cases
                                for v in voisins:
                                    if 0 <= v[0] < len(plat) and 0 <= v[1] < len(plat[0]):
                                        if not (plat[v[0]][v[1]] == cas or plat[v[0]][v[1]].type == "VIDE"): # si un des voisins n'est pas vide
                                            ok = False
                                            break

                                if ok:
                                    pos = tryy
                                    ban.add(pos)
                                    find = True
                        if not find:
                            raise PlacementError("Pas de place")
                    self.plateau = plat
                    return
                except PlacementError:
                    tentative += 1
            temp +=1
            self.size +=5
```









```python     
        def afficher_plateau(self):
        """
        Cette méthode affiche avec un interface graphique le plateau de jeu et le joueur

        PRE :  -self.plateau doit être une liste de liste d'objet Case
               -self.cases doit être une liste d'objet Case
               -self.joueur doit être un Objet Joueur

        POST : Le plateau est afficher sur le canevas

        """

        self.canvas.delete('all')
        for i in range(len(self.plateau)):
            for j in range(len(self.plateau[i])):
                couleur = self.__couleurs[self.plateau[i][j].type]
                x0, y0 = j * self.tailleCase, i * self.tailleCase  # coins haut gauche
                x1, y1 = x0 + self.tailleCase, y0 + self.tailleCase # coins bat droite
                self.canvas.create_rectangle(x0, y0, x1, y1, fill=couleur, outline=("black" if couleur != "white" else ""))

        joueurY = self.cases[self.joueur.pos].position[0] * self.tailleCase + self.tailleCase // 2
        joueurX = self.cases[self.joueur.pos].position[1] * self.tailleCase + self.tailleCase // 2
        self.canvas.create_oval(joueurX - self.tailleCase // 4, joueurY - self.tailleCase // 4, joueurX + self.tailleCase // 4, joueurY + self.tailleCase // 4, fill=self.__couleurs["JOUEUR"])

```