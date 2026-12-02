# Mes révisions

Site de révision : fiches imprimables, cours, quiz (avec examen blanc noté sur 20), flashcards avec répétition espacée, séance du jour, suivi de progression. Il s'installe comme une appli sur le téléphone.

## Mettre le site en ligne (gratuit, 10 min)

1. Crée un compte sur https://github.com
2. Bouton **+** en haut à droite → **New repository** → nom : `revisions` → **Public** → **Create repository**.
3. Clique sur **uploading an existing file**, glisse **tout le contenu** de ce dossier (pas le dossier lui-même) ; le site se trouve dans `docs/`, puis **Commit changes**.
4. **Settings** → **Pages** → Source : *Deploy from a branch* → Branch : `main` / `/docs` → **Save**.
5. Au bout d'une à deux minutes, le site est en ligne sur `https://<ton-pseudo>.github.io/revisions/`

Sur le téléphone : ouvre le lien puis *Partager → Sur l'écran d'accueil* (iPhone) ou *⋮ → Installer l'application* (Android).

## Ajouter un cours

1. Sur le site, va dans **+ Ajouter** et copie le prompt.
2. Envoie-le à Claude avec les photos de ton cours (en remplaçant la matière).
3. Sur GitHub, dans le dossier `docs/cours/` : **Add file → Create new file**, nomme le fichier `<id>.json` (le même id que dans la réponse) et colle le JSON.
4. Ouvre `docs/data/matieres.json` (crayon pour modifier) et ajoute l'id dans la liste `"cours"` de la matière.

## Ajouter ou modifier une matière

Dans `docs/data/matieres.json` :

```json
{ "id": "droit", "nom": "Droit", "semestre": 2, "couleur": "#b4532a", "cours": ["droit-contrats"] }
```

- `id` : court, en minuscules, sans accents
- `semestre` : sert au filtre de la page d'accueil
- `couleur` : code couleur hexadécimal

## Structure

| Fichier | Rôle |
|---|---|
| `docs/index.html` | Tout le site (HTML, CSS et JavaScript, sans bibliothèque) |
| `docs/data/matieres.json` | Liste des matières et de leurs cours |
| `docs/cours/*.json` | Un fichier par cours : fiche, chapitres, quiz, cartes |
| `docs/manifest.webmanifest`, `docs/sw.js`, `docs/icon.svg` | Installation sur téléphone et fonctionnement hors ligne |

La progression est enregistrée dans le navigateur. Pour la passer d'un appareil à l'autre : **Suivi → Exporter**, puis **Importer** sur l'autre appareil.

## Tester sur ton ordi

Si tu ouvres `index.html` en double-cliquant dessus, le navigateur bloque la lecture des fichiers JSON. Lance plutôt un petit serveur dans le dossier :

```
python3 -m http.server
```

puis ouvre http://localhost:8000
