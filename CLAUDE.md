# Mes Jeux — consignes pour Claude

Plateforme de mini-jeux dans le navigateur, publiée sur GitHub Pages depuis `main`
(https://ligi68.github.io/app-test/). Le propriétaire parle français : réponds en français.

## Workflow Git : pousser et merger en autonomie

Le propriétaire autorise Claude à **pousser et merger lui-même** dès qu'il le juge nécessaire,
sans redemander la permission. Pour chaque modification :

1. **Tester avant** : ouvrir le jeu dans un navigateur (Playwright) et vérifier qu'il fonctionne
   sans erreur console. Ne rien merger qui casse.
2. **Passer par une PR** vers `main`, avec une description claire (quoi, pourquoi, tests faits).
3. **Merger seulement si la PR est sans conflit** (`mergeable_state: clean`). Sinon, régler le
   conflit d'abord ou le signaler.
4. **Prévenir le propriétaire** de ce qui est passé en ligne, avec le lien de la PR.

Demander l'avis du propriétaire **avant** de merger dans deux cas :
- une modification qu'il n'a pas demandée ;
- une décision qui lui revient (supprimer un jeu, toucher à la base Firebase ou à ses règles…).

## Structure du projet

- Chaque jeu est **un seul fichier HTML** autonome (HTML + CSS + JS), sans build ni framework :
  `bataille-navale.html`, `snake.html`, `putting-golf.html`, `bombes.html`.
- `index.html` : l'accueil, avec une carte par jeu. Ajouter une carte pour tout nouveau jeu.
- `leaderboard.js` : progression partagée par tous les jeux (XP, niveaux, badges, classement
  mondial). Chaque jeu appelle `LB.record("<jeu>", {...})` en fin de partie et
  `LB.openProfile("classement")` pour le bouton Classement. Un nouveau jeu demande une règle
  d'XP, son suivi dans le profil et, si possible, quelques badges.
- Backend : Firebase Realtime Database en REST (URL dans `LB.config.dbUrl`), avec repli
  automatique en `localStorage`. Les règles de sécurité sont dans `database.rules.json` et
  doivent être recopiées **à la main** dans la console Firebase (elles ne s'appliquent pas
  depuis le dépôt).
- `vendor/three.min.js` : Three.js r160 embarqué localement (le CDN est bloqué dans
  l'environnement de Claude), utilisé par le golf.

## Conventions

- Thème sombre uniquement, couleurs en variables CSS dans `:root`. Pas de thème clair.
- Doit marcher sur téléphone (tactile, mise en page étroite) comme sur PC.
- Code dans une IIFE `"use strict"`, sons via WebAudio, sauvegardes locales en `localStorage`
  dans des `try/catch`.
