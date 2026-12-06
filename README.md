# Veille IA : les actualités les plus importantes, chaque matin

## Le problème
Suivre l'actualité de l'IA (nouveaux modèles, produits, régulation, sécurité, investissements) demande de parcourir de nombreux sites. Le temps manque et les informations importantes se perdent dans le bruit.

## Ce que fait le workflow
Chaque matin à 8h (heure de Paris) :
1. **Lit plusieurs flux RSS** : OpenAI, Google DeepMind, Google AI, Hugging Face, TechCrunch, The Verge, MIT Technology Review, VentureBeat, NVIDIA, et d'autres sources ajoutables.
2. **Filtre** les articles des dernières 72 heures et **supprime les doublons** (même lien ou même titre).
3. **Classe par importance** avec un modèle d'IA : note de 1 à 5, catégorie (Modèles, Produits, Recherche, Régulation, Business, Sécurité, Open source), résumé en français et une phrase sur l'intérêt de l'actualité.
4. **Écrit le résultat dans un Google Sheet**, sans doublon : si le même lien existe déjà, la ligne est mise à jour au lieu d'être recréée.

## Résultat
Un Google Sheet avec les colonnes : `Date`, `Source`, `Titre`, `Catégorie`, `Importance`, `Résumé`, `Pourquoi important`, `Lien`. Il se filtre par source, par catégorie ou par note d'importance (par exemple 4 et 5 pour une lecture rapide).

## Fichiers
- `Workflow_Veille_IA_Gemini.json` : version avec Gemini (Google). Une offre gratuite peut exister : à vérifier dans Google AI Studio.
- `Workflow_Veille_IA_Claude_payant.json` : même logique avec l'API Claude (payante à l'usage).

## Mise en place
1. Créer un Google Sheet avec un onglet nommé `Veille IA` et, en ligne 1, les 8 en-têtes ci-dessus.
2. Importer le workflow dans n8n (*⋯ → Import from file*).
3. Bloc d'IA : créer un identifiant *Header Auth* (nom `x-goog-api-key` pour Gemini, ou `x-api-key` pour Claude) avec votre clé API.
4. Bloc Google Sheets : connecter votre compte Google, indiquer l'identifiant du fichier et l'onglet `Veille IA`, puis choisir `Lien` comme colonne de correspondance.
5. Tester bloc par bloc avec *Execute step*, puis publier le workflow.
6. Conseil : dans le bloc d'IA, activer *Retry On Fail* (3 essais, 5 000 ms) pour absorber les surcharges ponctuelles.

## Réglages (en haut des blocs de code)
- `HEURES` : fenêtre de recherche (72 h par défaut).
- `TOP_N` : nombre d'actualités retenues (20 par défaut).
- `MAX_CANDIDATS` : nombre d'articles analysés par l'IA (100 par défaut).
- Liste des sources : ajouter ou retirer une adresse de flux RSS.

## Limites
- Le classement repose sur les titres et extraits des flux : l'IA ne lit pas les articles en entier.
- Certaines sources peuvent ne pas fournir de flux RSS ou le bloquer ; le workflow les ignore et continue avec les autres.
- La note d'importance est un jugement du modèle : à relire, surtout pour les décisions importantes.
- Les résumés ne doivent contenir que des informations présentes dans les titres et extraits ; en cas de doute, ouvrir le lien.
