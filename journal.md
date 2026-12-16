// predication

je n'attends pas de commit de fusion, car la branche main n'a pas bouge depuis la creation de feature-a.

// explication

Dans un commit de fusion, Git s'est contente de deplacer le pointeur de la branche main directement sur le dernier commit de feature-a car le chemin etait direct.


// graphe de branche creer

Adrien@Adrien MINGW64 ~/documents/esaip/cours ING IR4/programmation back end/tp-04-fusions/merge-lab (main)
$ git lg
*   5c7a38c (HEAD -> main) Merge branch 'feature-b'
|\
| * bb2f770 (feature-b) feat: Modification sur feature-b
* | c19cc42 feat: commit sur le fichier other
|/
* 13ae70a (feature-a) feat: ajout d'une ligne sur feature-a
* cf27ab8 Init: fichier.txt trois lignes

// message d'erreur

Adrien@Adrien MINGW64 ~/documents/esaip/cours ING IR4/programmation back end/tp-04-fusions/merge-lab (main)
$ git merge feature-c
Auto-merging fichier.txt
CONFLICT (content): Merge conflict in fichier.txt
Automatic merge failed; fix conflicts and then commit the result.

// contenu du fichier.txt en conflit

Adrien@Adrien MINGW64 ~/documents/esaip/cours ING IR4/programmation back end/tp-04-fusions/merge-lab (main|MERGING)
$ cat fichier.txt
<<<<<<< HEAD
Modification concurrente de la ligne 1 par main
=======
Modification de la ligne 1 par feature-c
>>>>>>> feature-c



========================================
TP 05 - ETAPE 3
========================================

Prediction :
Je prevois que git branch -vv affichera [origin/main].
Cela designe la branche distante suivie par ma branche locale main.

Sortie git remote -v :
origin  https://github.com/GillesFokou/demo-git-fokou.git (fetch)
origin  https://github.com/GillesFokou/demo-git-fokou.git (push)

Sortie git branch -vv :
  feature-a 13ae70a feat: ajout d'une ligne sur feature-a
  feature-b bb2f770 feat: Modification sur feature-b
  feature-c 1f436f1 feat: Modification ligne 1 sur feature-c
* main      b504305 [origin/main] Merge branch 'feature-c'

Conclusion :
Ma prediction est confirmee. La branche locale main suit origin/main.

========================================
TP 05 - ETAPE 7
========================================

Date et heure : 16/12/2026
Prediction :
Je prevois une avance rapide (Fast-forward), car GitHub possede un nouveau commit et ma branche locale n'a pas de modification concurrente.


========================================
TP 05 - ETAPE 8
========================================

Date et heure : 16/12/2026
Prediction :
Le nouveau commit sera reference par origin/main.
La branche locale main restera sur son commit actuel, car git fetch ne fusionne pas les modifications.


Résultat :
La commande git fetch a récupéré le nouveau commit b583135.
La référence origin/main pointe maintenant vers ce commit.
La branche locale main reste sur 068f442.
Ma prédiction est donc correcte : git fetch récupère les modifications distantes sans les fusionner dans la branche locale.

