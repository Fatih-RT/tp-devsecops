# TP3 — Relevé des scans Trivy

Mesures faites sur la VM `devsecops-tp` du lab Proxmox, le 2 décembre 2026, avec
`./trivy/scan.sh` et Trivy 0.74.0, après reconstruction des deux images sans cache
(`docker build --pull --no-cache`). Les rapports complets sont dans `trivy/rapports/` sur la VM,
dossier non versionné.

## Décompte par sévérité

Les deux périmètres sont séparés, car ils ne se corrigent pas de la même façon. Le périmètre
système regroupe les paquets Alpine, le périmètre bibliothèques les dépendances JavaScript
embarquées dans l'image.

| Image | Périmètre | CRITICAL | HIGH | MEDIUM | LOW | Total |
| --- | --- | --- | --- | --- | --- | --- |
| node-vulnerable | système | 1 | 8 | 14 | 0 | 23 |
| node-vulnerable | bibliothèques | 5 | 37 | 14 | 2 | 58 |
| node-fixed | système | 0 | 0 | 0 | 0 | 0 |
| node-fixed | bibliothèques | 2 | 29 | 15 | 3 | 49 |

Base vulnérable : `node:12-alpine`, Alpine 3.15.4.
Base corrigée : `node:20-alpine` avec `apk upgrade --no-cache`, Alpine 3.23.8.

## Lecture des résultats

La mise à jour de l'image de base supprime la totalité des vulnérabilités système, dont la seule
critique. C'est le résultat attendu par l'énoncé du TP.

Le périmètre des bibliothèques raconte une autre histoire. Le total baisse de 58 à 49, mais deux
vulnérabilités critiques subsistent dans le npm livré avec l'image officielle : `tar`
(CVE-2026-59873) et `cross-spawn` (CVE-2026-137199). Les paquets `minimatch`, `brace-expansion`,
`glob` et `sigstore` complètent la liste.

## Piège rencontré : le cache de build

Un premier scan, le même jour, donnait 10 vulnérabilités HIGH sur le périmètre système de
`node-fixed`. Docker avait réutilisé la couche `RUN apk upgrade --no-cache` construite en
septembre : la commande n'avait pas été rejouée, et les correctifs Alpine publiés depuis
n'étaient pas dans l'image. Une fois l'image reconstruite avec `--pull --no-cache`, le périmètre
système retombe à zéro.

L'option `--no-cache` d'`apk` évite seulement de garder l'index des paquets dans l'image. Elle
n'empêche pas Docker de réutiliser la couche. Pour qu'une image reste à jour, il faut la
reconstruire sans cache, régulièrement et pas seulement quand son Dockerfile change.

## Analyse

- **Ce que la mise à jour de la base corrige** : l'intégralité de la couche Alpine, paquets système
  et bibliothèques C comprises.
- **Ce qui reste, et pourquoi** : les dépendances JavaScript embarquées dans l'image officielle.
  Elles ne dépendent ni de la distribution ni de `apk`, donc aucune commande de mise à jour système
  ne les touche.
- **Décision** : bloquer la chaîne d'intégration sur le périmètre système, qui doit rester à zéro,
  et traiter le périmètre applicatif séparément. Une image applicative réelle embarquerait son
  propre `package-lock.json`, dont les versions sont maîtrisées, contrairement au npm de base.

C'est exactement la raison d'être de l'analyse de composants en complément de l'analyse d'image :
deux outils, deux périmètres, deux façons de corriger.

## Comparaison avec la CI

Le même scan tourne dans GitHub Actions à chaque commit. Les chiffres y sont très proches, à
quelques vulnérabilités près sur les sévérités basses, la base de CVE de Trivy évoluant chaque jour.
