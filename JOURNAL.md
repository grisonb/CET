# Journal des modifications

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
