# ALCIDE Bureau 1.5.0

**Consultez gratuitement vos DWG sur Windows.** Pour dessiner, modifier et enregistrer, connectez-vous avec votre compte ALCIDE Web.

[**Télécharger ALCIDE Bureau 1.5.0 pour Windows 64 bits**](https://github.com/Alcide-cad/ALCIDE-Bureau/releases/download/v1.5.0/Installer-ALCIDE-Bureau-1.5.0-Compte.exe) · [**Ouvrir ALCIDE Web**](https://alcide.scherer-be.fr/alcide-beta/) · [Demander un accès](https://alcide.scherer-be.fr/alcide-beta/demande)

## Nouveautés de la 1.5.0

Dans **Coffrage → Annoter un étage**, la numérotation des poteaux passe à la dizaine suivante à chaque changement de niveau. Avec huit poteaux au vide sanitaire et huit au rez-de-chaussée, vous obtenez **P1 à P8**, puis **P10 à P17**. Le R+1 commence à **P20**. Les numéros déjà attribués restent réservés.

Au **R+1** et en **charpente**, décochez **Linteaux** pour retirer immédiatement les repères de l’aperçu, même si c’était la dernière famille cochée. Vous pouvez les réafficher en recochant la case. Les annotations déjà validées restent dans le dessin.

### Autres nouveautés

- La palette **Propriétés** regroupe les réglages de la sélection.
- Les attentes au droit d’un linteau se distinguent des attentes en plein mur dans le générateur et le contrôle de coffrage.
- Les carnets A3 au 1/25 présentent les coupes types de coffrage avant les détails d’armatures. Les fondations et le sous-sol disposent d’une liste de fers. À partir du RDC, les détails sont dessinés en 2D.
- Les modèles d’armatures portent des numéros. Vous pouvez reprendre un modèle ou partir d’une saisie libre. Vérifiez les valeurs avec l’étude de structure du projet avant de les valider.

## Repérage des BS et FA et contrôle du coffrage

- **Générer les BS.** Dans le ruban **Coffrage**, vérifiez les propositions aux tableaux des ouvertures, aux angles, aux jonctions en T et au droit des poutres. Les BS intermédiaires se répartissent entre les appuis. Le générateur évite de doubler un angle proche et tient compte des abouts contre poteau.
- **Générer les FA.** Les attentes se repèrent au niveau inférieur. Par exemple, les attentes des BS du R+1 figurent sur le RDC. Le générateur tient compte des BS, CV et poteaux déjà présents pour éviter les doublons.
- **Contrôler les reports sur poteaux.** Quand le BS reste entièrement dans l’emprise du poteau, il garde sa position à l’angle, sans attente supplémentaire. Le contrôleur indique les décalages et distingue les cas en bord de poteau. Cliquez sur un signalement pour retrouver la zone dans le dessin.

Ces propositions de dessin sont à vérifier au regard de l’étude de structure du projet.

### Déplacer avec Tab

Sélectionnez **Déplacer**, puis un ou plusieurs objets. **Tab** ouvre directement **ΔX**, puis **Tab** passe à **ΔY**. Laissez vide l’axe qui doit rester fixe. Pour monter la sélection de 50 cm, appuyez deux fois sur **Tab**, tapez **50** puis **Entrée**. Aucun clic de départ supplémentaire n’est nécessaire. Vous pouvez aussi choisir un point de base à la souris.

## Impacts associatifs

- **Mettre les impacts au premier plan.** Sélectionnez les impacts, ouvrez **Propriétés → Ordre de priorité d’affichage** et faites glisser **Position** vers **Devant**. Les contours, les hachures associées et les reports de BS restent ensemble, même si les remplissages sont réglés à l’arrière-plan.
- **Superposer les niveaux.** Déplacez les impacts sur le plan du niveau inférieur. Ils gardent le décalage choisi et restent liés aux éléments d’origine. Modifiez un mur, puis appuyez sur **F8** pour actualiser le dessin.
- **Reprendre le travail après enregistrement.** Le DWG conserve la position et l’ordre des impacts après **Ctrl+S** et réouverture. Si vous modifiez de nouveau le mur, son impact et ses hachures suivent.

## Ruban et commande Exploser

- **Exploser sur place.** Ouvrez **Dessin → Blocs → Exploser**. Sélectionnez les blocs, groupes ou polylignes simples sans remplissage, puis validez avec **Entrée** ou un clic droit. Si les objets sont déjà sélectionnés, la commande agit immédiatement dans le dessin ouvert. **Échap** annule la sélection en cours et **Ctrl+Z** annule la décomposition.
- **Retrouver un outil.** Avec **Ctrl+K**, chaque commande apparaît une seule fois. Le bouton **+** suivi d’un nombre affiche les outils masqués. Cliquez sur le titre du groupe pour voir la liste complète. Vous conservez vos favoris et vos raccourcis.
- **Déplacer ou copier à une distance précise.** Retrouvez les deux commandes dans **Modification → Distances précises**.

## Dessin 2D et sauvegarde DWG

- **Reprendre un remplissage.** Faites un clic droit dans la zone, choisissez **Reprendre cet outil et ses paramètres**, puis cliquez dans le nouveau contour. Le calque, la couleur et la transparence sont repris. Un aplat à 35 % reste affiché à 35 % après enregistrement et réouverture du DWG.
- **Corriger une hachure.** Sélectionnez la hachure puis utilisez **Ajouter une zone** ou **Soustraire une zone** dans la palette. Vous pouvez retirer une bande d’isolant sans effacer le motif du mur. Si plusieurs objets se superposent, le clic droit conserve le choix effectué dans la liste.
- **Lire les impacts.** Les hachures des murs et leurs impacts associés conservent leurs motifs et leurs orientations après réouverture. Les traits restent opaques.
- **Retrouver un axe.** En sélectionnant un axe depuis la palette Calques, vous gardez son arborescence ouverte.

## Palette Calques

Sur un plan chargé, dépliez le calque **Axes** pour sélectionner uniquement l’axe B. Vous pouvez aussi rechercher un repère ou filtrer les objets par type.

![Palette Calques avec le calque Murs épinglé sur un plan de démonstration](images/calques-140.png)

- **Retrouver un calque** — recherchez son nom ou filtrez la liste pour voir les calques visibles, masqués, verrouillés ou utilisés.
- **Garder vos calques à portée de main** — faites un clic droit sur un calque et choisissez **Épingler ce calque**. Cliquez sur l’étoile pour retrouver vos calques épinglés.
- **Isoler un calque** — maintenez **Alt** et cliquez sur son œil. Répétez le geste sur le même œil pour rétablir l’affichage précédent.
- **Sélectionner plusieurs calques** — cochez le premier, puis maintenez **Maj** et cliquez sur la case du dernier pour cocher toute la plage visible.

- **Ajuster la largeur** — faites glisser la bordure de la palette. Un double-clic rétablit les 280 px par défaut sur ordinateur.

## Quel mode choisir au démarrage ?

| Votre besoin | Bouton | Conditions |
| --- | --- | --- |
| Consulter un DWG | **Visionneuse DWG** | Gratuit, sans compte ni abonnement. Cadrez, zoomez, déplacez la vue et affichez ou masquez les calques et les hachures. Aucune modification ni sauvegarde. |
| Essayer les outils de dessin | **Se connecter** | 14 jours d’essai sans carte bancaire, avec un seul compte pour Windows et le Web. |
| Continuer à modifier vos plans après l’essai | **Se connecter** | Un abonnement actif est nécessaire. [Gérer mon abonnement](https://alcide.scherer-be.fr/alcide-beta/compte) |

**Les 14 jours commencent à la première ouverture en édition.** Si vous avez déjà utilisé 10 jours sur le Web, il vous reste 4 jours sur Windows. Installer ou réinstaller le logiciel ne relance pas l’essai. À son terme, la visionneuse reste gratuite. L’édition nécessite une connexion Internet pour vérifier les droits du compte.

Vous préférez travailler sans installation ? [Utilisez ALCIDE Web](https://alcide.scherer-be.fr/alcide-beta/) dans le navigateur de votre ordinateur ou de votre tablette.

![ALCIDE Bureau avec un exemple de fondation en plan, en coupe et en isométrie.](images/alcide-bureau.png)

## Installer ou mettre à jour ALCIDE Bureau

1. Enregistrez vos dessins et fermez ALCIDE Bureau. Téléchargez puis exécutez **Installer-ALCIDE-Bureau-1.5.0-Compte.exe** (274 Mo). L’installeur n’est pas signé numériquement.
2. Ouvrez **ALCIDE Bureau 1.5.0 Compte** depuis le menu Démarrer. Cette version met à jour les éditions Compte 1.2.0, 1.3.0 et 1.4.0.
3. Choisissez **Visionneuse DWG** pour consulter un plan ou **Se connecter** pour l’éditer. Pour votre premier essai, travaillez sur une copie de votre DWG.

[Notes de version](https://github.com/Alcide-cad/ALCIDE-Bureau/releases/tag/v1.5.0) · [Empreinte SHA-256 de l’installeur](https://github.com/Alcide-cad/ALCIDE-Bureau/releases/download/v1.5.0/Installer-ALCIDE-Bureau-1.5.0-Compte.exe.sha256)

## Autres outils à découvrir

- **Alignement des BS en 2D** — ouvrez **Coffrage → Maçonnerie → Générer BS** pour aligner les chaînages verticaux entre étages et contrôler leurs impacts sur le niveau inférieur.
- **Sauvegarde DWG** — retrouvez vos fichiers récents et enregistrez avec **Ctrl+S**. ALCIDE vérifie la copie de la version précédente avant de remplacer le DWG. Si le dossier le permet, le fichier `.bak` se trouve à côté du dessin.
- **Carnets de plans** — combinez plusieurs vues à différentes échelles sur une feuille A3, puis exportez une feuille ou le carnet en PDF.
- **Assistant AL** — activez-le dans les paramètres. Les réponses locales de Muse et Qwen nécessitent Ollama et les modèles correspondants, fournis séparément.

## Aperçu du coffrage 3D

![Semelle S01 et dé dans la vue 3D d’ALCIDE](images/coffrage-3d.png)

Dans cet exemple, la coupe, les étiquettes et l’isométrie suivent les dimensions de la semelle et du dé. Les outils de coffrage sont disponibles en mode édition.

Pour [signaler un problème](https://github.com/Alcide-cad/ALCIDE-Bureau/issues), précisez la version, les étapes et le message affiché. Les signalements sont publics. Ne joignez aucun plan client ni renseignement confidentiel.
