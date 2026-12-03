# Refonte de l'interface — plan de travail

Branche : `design/refonte-interface`, publiée en production le 03/12/2026.

## Constat (03/12/2026)

- 7 feuilles de style empilées (77 Ko) : `styles.css`, `login.css`, `theme-light.css`, `readability.css`, `final-audit.css`, `product-polish.css`, `compliance.css`.
- Variables en doublon (`--bc-navy`, `--navy`, `--navy-deep`, `--bc-ink`…) et des dizaines de couleurs écrites en dur (`#3d4d63` ×43, `#101d35` ×33…).
- Ombres : une seule grosse ombre par carte (`0 8px 24px rgba(16,29,53,.06)`).
- Pas de mode sombre ; surfaces sombres seulement sur la page de connexion.
- Palette : navy `#101d35` + violet `#a78bfa` / `#8060ce`.

## Approche retenue

1. Nouvelle couche `design-system.css`, chargée en dernier : jetons uniques (gris teintés de bleu, une même teinte pour toutes les nuances du navy et du violet, ombres superposées, échelle typographique, espacements), puis anciennes variables `--bc-*` ramenées sur ces jetons.
2. Corrections ciblées dans `frontend.js` (libellés, états vides, dialogues, tableaux).
3. Tests `npm test`, recette locale `node scripts/qa-server.cjs` (coach + direction), puis déploiement.

## Principes → actions prévues

| Principe | Action dans coach_web |
|---|---|
| Paragraphes alignés à gauche | Supprimer les `text-align:center` sur les textes longs (connexion, états vides, notices) |
| Texte de bouton ≈ moitié de la hauteur | Boutons 40 px (ligne 20 px), CTA 52 px |
| Texte courant en régulier | Retirer le gras des paragraphes et cellules ; gras réservé aux titres et chiffres clés |
| Gris légèrement bleutés | Échelle neutre en teinte 220 |
| Supprimer loin d'Enregistrer | Dialogues : action destructive isolée à gauche ; « Supprimer » séparé de « Voir la fiche » dans la liste des coachs |
| Titres plus serrés | `line-height` 1.2 titres / 1.55 texte |
| Ombres superposées | 3 niveaux (sm/md/lg), 2–3 couches fines chacun |
| Labels en casse de phrase | Retirer les majuscules forcées des en-têtes de tableau et surtitres |
| Texte teinté sur fond coloré | Cartes de cours et badges : texte = nuance foncée de la couleur du cours |
| Alignement sur la ligne de base | Compteurs (« 1 cours sélectionné »), cartes de chiffres : `align-items:baseline` |
| Label au-dessus des champs | Vérifier tous les formulaires (connexion, profil, créneau, motifs) |
| Même teinte pour toutes les nuances | Échelles navy et violet recalculées |
| Plus de padding sur les côtés | Boutons, badges, cartes |
| Libellés explicites | « Confirmer » → « Suspendre le compte » / « Activer le compte », etc. |
| Plus d'espace au-dessus des titres | Marges de section asymétriques |
| Mode sombre : couleurs de marque adoucies | Violet désaturé sur les surfaces navy (connexion, menu) |
| Chiffres alignés à droite | Colonnes durée / nombre de cours / déclarations en `text-align:right` + `tabular-nums` |
| Un appel à l'action par état vide | Fonction `empty()` avec bouton (ex. « Choisir mes cours ») |
| CTA de la page d'accueil plus gros | Bouton « Se connecter » agrandi |
| Pulsation de réussite | Validation définitive, enregistrement de profil, suppression |
| Agrandir plutôt que remplacer | Dialogues qui s'ouvrent depuis le bouton cliqué |
| Icônes enchaînées avec un flou | Coche « Sélectionné », bouton afficher/masquer le mot de passe, menu |
| Effet élastique en bout de course | Balayage des jours sur mobile, semaines au bout |
| Apparition par masque | Dialogues, notifications, états vides |
| Un seul point fort à la fois | Un seul bouton principal par écran ; fond estompé derrière les dialogues |
| Action fréquente = peu animée | Sélection d'un cours instantanée, sans animation |
| Loi de Fitts | Cibles ≥ 44 px ; barre d'action collante en bas sur mobile pour « Valider ma sélection » |
| Loi de Hick | Regrouper les entrées secondaires du menu direction |
| Seuil de Doherty (< 400 ms) | Indicateur sur les boutons `aria-busy` ; interface optimiste conservée |

## Réalisé

- `design-system.css` (chargé en dernier, ajouté à la liste blanche du serveur et du build Vercel).
- `frontend.js` : états vides avec action, libellés explicites des dialogues, colonnes chiffrées alignées à droite, menus allégés (coach 2 groupes, direction Pilotage/Suivi), un seul bouton principal sur le tableau de bord coach, bouton « Valider ma sélection » collant sur mobile, entrée par masque au changement de page, dialogue qui grandit à l'ouverture, rebond élastique en bout de balayage des jours.
- Lisibilité corrigée au passage : badges de discipline (texte blanc sur gris clair, contraste ~1,5:1 → ~4,9:1), cadre de focus parasite autour des titres, chevauchement du bouton d'aide sur mobile.

## Non fait (volontairement)

- Mode sombre complet : l'application est claire ; le principe « adoucir la couleur de marque » est appliqué aux surfaces sombres existantes (connexion, module navy).
- Les 7 anciennes feuilles ne sont pas fusionnées : la nouvelle couche les recouvre ; une fusion serait une étape de nettoyage séparée.
