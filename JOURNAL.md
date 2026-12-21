# Journal des modifications

## v1.6 — 21/12/2026

- **La journée de solidarité n'est plus retirée.** Le logiciel de pointage la retire déjà (compteur RTT, demandes de congés).
  - **RTT épargnables à l'écran :** ils valent les RTT générés, c'est-à-dire le plus petit de : jours théoriques, RTT restants, 21. Le plafond de 20 disparaît, le plafond reste 21.
  - **Libellé :** « RTT épargnables (21 jours maxi) ».
  - **Résumé :** la parenthèse sur la solidarité est supprimée. La phrase « Vous pouvez épargner … jour(s) de RTT. » se termine toujours par un point, même sans RTT.
  - **Synthèse, épargne totale possible et couleurs des cases :** elles utilisent la nouvelle valeur.
- **PDF inchangé :** il recevait déjà les RTT générés, arrondis au jour entier inférieur.

## v1.5 — 21/12/2026

- **Jours entiers dans le PDF.** Le CET n'accepte que des journées complètes, selon le guide CET du ministère de l'Intérieur, et le script du PDF refuse un total JE à virgule.
  - **CA et CA HP :** le total des CA épargnables est arrondi au jour entier inférieur, puis réparti : CA reçoit jusqu'à 7 jours, CA HP le reste (2 au plus).
  - **RTT :** les RTT générés sont arrondis au jour entier inférieur. La journée de solidarité n'est toujours pas retirée.
  - **RC :** les CRN-1 épargnables sont arrondis au jour entier inférieur.
  - **CETH et CETP :** ils sont arrondis aussi au jour entier inférieur.
  - **Méthode d'arrondi :** on gomme d'abord les erreurs de calcul des nombres à virgule, à un millionième près, puis on prend la partie entière. Ainsi, 19,0 donne bien 19 et jamais 18, et 6,96 donne 6.
  - **Cases calculées :** elles sont recalculées à partir de ces valeurs entières, avec les mêmes formules. JE est toujours entier.
  - **Contrôle « CET pérenne / formulaire » :** il porte sur la valeur entière écrite dans le PDF.
- **Phrase discrète sous le bouton « Préremplir le PDF CET »**, qui explique l'arrondi.
- **Aucun changement à l'écran,** qui garde les décimales pour information.

## v1.4 — 20/12/2026

- **Une couleur de fond par colonne :**
  - Données de l'agent en bleu clair ;
  - Résultats en beige clair ;
  - Épargne en vert très clair, avec des traits de séparation assortis.

  Les cases de résultat gardent leurs couleurs.
- **Espaces insécables avant « : » et avant « h »** (« 1607 h », « +293 h sup »), partout : libellés, synthèse, messages, fenêtre de résumé et alertes. Le « : » ne se retrouve plus seul en début de ligne.
- **Virgules dans les messages sous l'épargne et dans la fenêtre « Résumé de votre situation CET »** (« 9,0 jour(s) »). Les heures avec décimales de la barre et des messages passent aussi à la virgule (« 1970,50 h »).
- **Aucun changement des calculs** ni de la disposition en 3 colonnes.

## v1.3 — 20/12/2026

- **Cases CET cochées automatiquement.** Taper un nombre supérieur à 0 dans « CET "historique" » ou « CET "pérenne" » coche la case correspondante. Effacer le nombre ou mettre 0 la décoche. Elles restent modifiables à la main.
- **Icône de l'application.** Elle s'affiche sur l'écran d'accueil de l'iPad et dans l'onglet du navigateur.
  - Fichiers : icone.svg, apple-touch-icon 180 px, icônes 192 et 512 px, favicon 32 px.
  - manifest.json simple, avec le nom « CET » et la couleur #C0571B.
  - Pas de service worker.
- **Tout tient sur un seul écran** (PC 1920×1080 et iPad à l'horizontale) :
  - en haut, le titre et la synthèse ;
  - en dessous, 3 colonnes : Données de l'agent, Résultats, et Épargne avec les messages et le PDF ;
  - les cases mesurent 40 px de haut, pour être faciles à toucher sur iPad ;
  - en iPad vertical, la page passe sur une seule colonne.
- **Synthèse en haut et résultats avec virgule** : « 9,0 CA ».
- **Point ou virgule acceptés dans tous les champs saisis** : « 68,5 » et « 68.5 » donnent le même résultat, sur PC comme sur iPad, où le clavier numérique décimal s'affiche.
  - Une saisie invalide (lettres, deux séparateurs…) est colorée en rouge.
  - Au moment du calcul ou du PDF, un message liste les champs à corriger et rien n'est calculé : une saisie invalide n'est jamais comptée comme 0.
- **Textes de la barre des heures** : « X / Y h » est centré au-dessus de la partie verte et « +X h sup » au-dessus de la partie rouge. Les deux ne se chevauchent jamais et ne sortent pas de la barre.
- **Aucun changement des calculs**, ni à l'écran ni dans le PDF. La fenêtre de résumé ne change pas.

## v1.2 — 20/12/2026

- **Nouvelle année par défaut** dans les deux listes déroulantes (heures effectuées et heures dues) :
  - de juillet à décembre, c'est l'année en cours ;
  - de janvier à juin, c'est l'année précédente ;
  - si cette année n'est pas dans la liste (2023 à 2032), la liste est élargie pour l'inclure.
- **PDF : « Nombre de jours à maintenir en congés » (maintien) est rempli.**
  - Il vaut Max, sans dépasser « > seuil options ».
  - Il vaut 0 si Max est vide ou si « > seuil options » vaut 0.
  - La règle vaut pour les deux formulaires.
- **PDF : « Nombre de jours à indemniser » (I2) est rempli** avec le reste, soit « > seuil options » − maintien, sans jamais descendre sous 0.
- **Recalcul de RAR et Solde.** RAR vaut donc 0, et Solde vaut STOCKA + maintien − « > seuil options ».
- **Cases toujours laissées vides :** RAFP2, ainsi que I1 et RAFP1 (CET historique).
- **Aucun changement des calculs affichés à l'écran.**

## v1.1 — 20/12/2026

- **Toutes les cases calculées du PDF sont maintenant remplies.**
  - Les cases concernées sont CETH1, Text1, STOCKH, CETP1, JE, STOCKA (les deux cases), Text19, « > seuil options », Max, RAR et Solde.
  - Avant, elles restaient à 0 : leurs calculs sont des scripts Acrobat, qui ne s'exécutent pas sur iPad, dans Edge ou dans Chrome.
- **L'application reconnaît le formulaire choisi.** Elle distingue le formulaire 60 jours (régime de droit commun) du formulaire 61 à 80 jours (régime dérogatoire), et applique la formule de « Max » propre à chacun. Un PDF non reconnu n'est pas rempli et un message l'explique.
- **Le CET pérenne doit correspondre au formulaire choisi.** Cette règle ne s'applique que si la case CET pérenne est cochée.
  - Le formulaire 1 « 60 jours » accepte 60 jours au plus.
  - Le formulaire 2 « 61 à 80 jours » demande de 61 à 80 jours.
  - Si le nombre de jours ne correspond pas, un message indique le formulaire à utiliser et le PDF n'est pas rempli.
  - Au-delà de 80 jours, le message indique qu'aucun des deux formulaires ne convient.
- **Text1 et « > seuil options » ne descendent jamais sous 0.**
- **Les champs remplis à la main restent vides.** Il s'agit de I1, RAFP1, I2, RAFP2, du maintien, de l'identité, de la date et du lieu. Ils valent 0 dans les calculs.
- **Affichage des nombres dans le PDF :**
  - ils sont écrits avec 1 décimale et une virgule (« 20,0 ») et arrondis au dixième, ce qui supprime les décimales parasites comme 1.3000000000000007 ;
  - leur apparence est générée, pour qu'ils soient visibles dans tous les lecteurs ;
  - les scripts du PDF sont conservés.
- **Rien ne change pour les RTT.** Le PDF reçoit toujours les RTT générés sans retrait de la journée de solidarité, et l'écran affiche toujours RTT − 1.
- **Message en cas d'erreur.** Si le remplissage du PDF échoue, un message l'indique. Avant, il ne se passait rien.
- **Version de la bibliothèque PDF fixée.** La bibliothèque pdf-lib est maintenant fixée à la version 1.17.1, celle qui a servi aux tests.
- **Numéro de version affiché** en bas de la page.
- **Aucun changement des calculs affichés à l'écran.**
