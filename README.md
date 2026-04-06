# 🎬 video-to-claude

**Claude peut pas lire les vidéos. Cet outil règle le problème.**

Gemini analyse ta vidéo → tu copies le résultat → tu colles dans Claude → Claude répond comme s'il avait vu la vidéo.

## Pourquoi ?

Claude est meilleur que Gemini pour répondre à des questions, argumenter, résumer, analyser. Mais il peut pas regarder de vidéos. Gemini peut. Cet outil combine les deux.

## Comment ça marche

1. 📹 Dépose ta vidéo
2. ✍️ Écris ta question pour Claude
3. 🔍 Gemini analyse la vidéo en détail (paroles, scènes, texte à l'écran…)
4. 📋 Clique "Copier pour Claude"
5. 💬 Colle dans [claude.ai](https://claude.ai) → Claude répond

## Démo

Ouvre `index.html` dans un navigateur. C'est tout — un seul fichier, zéro dépendance.

> ⚠️ **Important** : ne pas ouvrir en `file://`. Utilise un serveur web local ou GitHub Pages.

**En local :**
```bash
cd video-to-claude
python3 -m http.server 8000
# → http://localhost:8000
```

**Sur GitHub Pages :**
1. Crée un repo, push ces fichiers
2. Settings → Pages → Source: `main` / `root`
3. C'est en ligne

## Prérequis

| | Quoi | Coût |
|---|---|---|
| 🔑 | [Clé API Gemini](https://aistudio.google.com/apikey) | Gratuit (billing Google Cloud requis) |
| 💬 | [Compte Claude](https://claude.ai) | Gratuit ou abonnement |

**Pas besoin de clé API Claude** — tu utilises directement claude.ai.

## Limites

- Max 20 Mo par vidéo (limite inline base64 de Gemini)
- La qualité dépend de ce que Gemini arrive à extraire
- Les vidéos très longues peuvent être partiellement analysées

## Stack

Un fichier HTML. C'est tout. Pas de React, pas de Node, pas de build.

## Licence

MIT
