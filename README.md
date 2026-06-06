# Analyse de securite mobile - UnCrackable Level 2

Ce README presente l'analyse de l'APK **UnCrackable-Level2.apk** avec deux outils de securite mobile :

- **BeVigil 3.2.0**
- **Yaazhini 2.0.2**

L'objectif est de documenter les etapes du scan, les resultats visibles dans les captures, puis de comparer les informations fournies par les deux outils.

## Contexte du lab

- **Application analysee :** UnCrackable Level 2
- **Fichier :** `UnCrackable-Level2.apk`
- **Package Android :** `owasp.mstg.uncrackable2`
- **Version :** `1.0`
- **Provenance :** `mas.owasp.org`
- **Environnement :** Windows

![Contexte de l'analyse](images/1.png)

**Commentaire :** Cette premiere capture fixe le perimetre de l'analyse. Elle indique le nom de l'analyste, la cible `uncrackable-level2.apk`, la provenance OWASP, ainsi que les versions des outils utilises. Cette etape est importante pour rendre le rapport reproductible.

## Analyse avec BeVigil

BeVigil est utilise ici pour effectuer une analyse statique automatisee de l'APK. L'outil permet d'uploader une application Android puis de generer un rapport de securite avec une note globale, des vulnerabilites, des permissions, des assets, des trackers et des bibliotheques tierces.

![Accueil BeVigil](images/2.png)

**Commentaire :** La capture montre la page d'accueil de BeVigil. L'outil propose une recherche par nom de package, URL Play Store ou fichier APK. Dans ce lab, l'analyse se fait par upload direct du fichier APK.

![Upload de l'APK dans BeVigil](images/3.png)

**Commentaire :** Le fichier `UnCrackable-Level2.apk` est selectionne et pret a etre envoye. Cette etape confirme que l'analyse porte bien sur l'APK cible et non sur une application recherchee dans une base externe.

![Upload termine](images/4.png)

**Commentaire :** BeVigil confirme que l'upload est termine avec succes. Le rapport n'est pas encore affiche immediatement : l'outil doit d'abord traiter l'APK pour produire la note de risque et les resultats detailles.

![Application scannee dans BeVigil](images/5.png)

**Commentaire :** La page des applications scannees indique que le rapport de securite est pret. On voit l'application `UnCrackable-Level2.apk`, la date de mise a jour et le bouton permettant d'ouvrir le rapport.

![Rapport BeVigil - resume](images/6.png)

**Commentaire :** Le rapport BeVigil donne une note de securite **9.2 / 10**, classee **Excellent**. Malgre cette bonne note, BeVigil detecte **1 probleme total**, de severite faible. L'alerte visible concerne la possibilite que des privileges super utilisateur soient demandes. L'outil indique aussi qu'en corrigeant ce point, la note pourrait monter a **10.0**.

![Rapport BeVigil - details](images/7.png)

**Commentaire :** Cette partie du rapport precise plusieurs resultats importants : aucun malware detecte, aucun tracker detecte, aucun probleme de strings signale, et **4 bibliotheques tierces** identifiees. Le resume des permissions affiche `0` permission sure, risquee ou dangereuse, ce qui indique que l'APK ne presente pas de surface de permissions Android notable dans ce scan.

### Resultats BeVigil observes

- Note globale : **9.2 / 10 - Excellent**
- Probleme detecte : **1**
- Severite : **faible**
- Probleme principal : demande ou verification potentielle de privileges super utilisateur
- Malware : **0**
- Trackers : **0**
- Bibliotheques tierces : **4**
- Permissions dangereuses : **0**

## Analyse avec Yaazhini

Yaazhini est utilise comme second outil afin de comparer les informations obtenues avec BeVigil. Il fournit une analyse statique de l'APK et genere un resume technique de l'application.

![Organisation du dossier de travail](images/8.png)

**Commentaire :** Cette capture montre l'organisation du dossier du lab : `00-scope`, `01-bevigil`, `02-yaazhini`, `03-triage`, `04-report` et le fichier `analyse_info.txt`. Cette structure separe clairement la preparation, les resultats BeVigil, les resultats Yaazhini, le triage et le rapport final.

![Interface Yaazhini](images/9.png)

**Commentaire :** L'interface Yaazhini permet de lancer un scan APK en renseignant le nom du projet et en choisissant le fichier `UnCrackable-Level2.apk`. La partie droite montre aussi un module API Scanner avec une adresse IP et un port, mais l'analyse visible ici concerne principalement le scan APK.

![Resume Yaazhini](images/10.png)

**Commentaire :** Le rapport Yaazhini affiche le resume de l'application analysee. Il confirme le nom `UnCrackable_Level2`, le package `owasp.mstg.uncrackable2`, la version `1.0`, la taille `0.9 MB`, le SDK minimum `19` et le SDK cible `28`. Ces informations correspondent au contexte initial et confirment que Yaazhini analyse le meme APK que BeVigil.

### Resultats Yaazhini observes

- Nom de l'application : **UnCrackable_Level2**
- Package Android : **owasp.mstg.uncrackable2**
- Version : **1.0**
- Taille : **0.9 MB**
- Android Min SDK : **19**
- Android Target SDK : **28**
- Date du scan : **12-MAY-2026, 6:08 PM**

## Comparaison BeVigil et Yaazhini

| Critere | BeVigil | Yaazhini |
|---|---|---|
| Type d'analyse visible | Analyse de securite automatisee avec score de risque | Analyse APK avec resume technique |
| Fichier analyse | `UnCrackable-Level2.apk` | `UnCrackable-Level2.apk` |
| Package confirme | `owasp.mstg.uncrackable2` | `owasp.mstg.uncrackable2` |
| Score de securite | `9.2 / 10` | Non visible dans les captures |
| Vulnerabilites / problemes | 1 probleme faible | Details non visibles dans les captures |
| Malware | 0 | Non visible dans les captures |
| Trackers | 0 | Non visible dans les captures |
| Donnees techniques APK | Partielles | Plus detaillees dans le resume |

## Conclusion

Les deux outils confirment que l'APK analyse est bien **UnCrackable Level 2** avec le package `owasp.mstg.uncrackable2`.

BeVigil donne une vue securite plus directe avec une note **9.2 Excellent**, aucun malware, aucun tracker, aucune permission dangereuse et un seul probleme faible lie aux privileges super utilisateur. Yaazhini complete l'analyse en confirmant les metadonnees techniques de l'application : version, taille, SDK minimum et SDK cible.

Dans le cadre de ce lab, l'application ne montre pas de risque critique dans les captures fournies. Le point principal a retenir est que BeVigil detecte un comportement lie au root ou aux privileges super utilisateur, ce qui est coherent avec une application OWASP UnCrackable concue pour tester des protections et des controles de securite mobile.
