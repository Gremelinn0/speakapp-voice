# speakapp-voice — le mode « écrit pour l'oreille »

> Décision Florent 2026-07-10 (session 📖 LGM-CHROME — SHADOW MISTRAL, brainstorm /product-brainstorming).
> Verbatim : *« l'idéal serait que tu sois en mode caveman pour l'exécution et en mode "speak app" pour le
> post-exécution (sans paraphraser toute la session) »* + *« il faut que ce soit un plugin »*.

## Le problème

Les réponses des agents IA sont lues à voix haute par SpeakApp (TTS). Un texte optimisé pour l'écran
(symboles, fragments télégraphiques, style caveman) passe mal à l'oreille : « = », « -> », « vs »
s'entendent comme du bruit ou disparaissent. Le nettoyeur maison convertit beaucoup en aval, mais
convertir un symbole ne recrée pas une phrase. La solution : demander à la SOURCE d'écrire directement
pour l'oreille.

## L'insight fondateur

Caveman et oral ne s'opposent pas sur la longueur — les deux aiment le court. Ils s'opposent sur les
SYMBOLES et la syntaxe télégraphique. Le vrai ennemi commun est le pavé. Donc : phrases courtes
sujet-verbe dans la prose, zéro symbole, et le code, les tableaux, les commits restent intacts
(le nettoyeur les gère déjà en aval).

## Les deux registres (le cœur du mode)

1. **EXÉCUTION** (updates entre les tool calls) : caveman-court, MAIS des mots à la place des symboles
   dans la prose — jamais « = », « -> », « vs », « & » ; écrire « égale », « donne », « ou », « et ».
2. **MESSAGE FINAL** (post-exécution) : phrases courtes parlées, pas de fragments télégraphiques,
   pas de symboles dans la prose ; le corps est structuré pour l'œil (blocs courts, puces, une idée
   par ligne — jamais un pavé).

## LA TRAME — un récap au plus, balisé (v3.3, 2026-07-18)

Trois cas, jamais deux récaps :

1. **Le message final EST déjà le bilan** d'un vrai travail (ce qui a été fait, la cause racine,
   quoi vérifier) → **on le BALISE** : `🔊 ` au tout début de sa première ligne, **zéro texte
   ajouté**. La voix lit de la balise à la fin du message et **saute le bruit d'exécution
   au-dessus** (updates, code). Seule limite : **1500 caractères** après la balise (au-delà,
   revenir au cas 2).
2. Réponse **LONGUE** (une trentaine de lignes de contenu, plusieurs sections) **sans** bilan
   naturel — ou **récap demandé** — → **UNE ligne `🔊 `** en dernière ligne : la charge utile
   seule (verdict, puis action attendue ou question), **1 à 3 phrases, ~15 secondes**. Précise,
   jamais floue : dates, chiffres et montants exacts REQUIS (seuls URL, IP et hash restent hors
   voix). Une phrase qui répète ce que le corps montre déjà dégage.
3. Réponse **courte ou normale** → **NI ligne 🔊 NI résumé** : de la prose propre, point (le
   lecteur la lit en entier ; quand un bloc 🔊 existe, l'app peut ne lire que lui).

> Historique : v1 exigeait une ligne 🔊-résumé à CHAQUE message → doublons à l'écoute (abrogée
> 2026-07-16, « il n'y a qu'une seule trame »). v2 demandait une « prose parlée complète portant
> chaque fait utile » → paraphrase d'une minute, coût tokens, info utile noyée. Abrogée 2026-07-17
> (Florent : *« même une minute ça ne sert à rien — sinon tu ne fais que paraphraser, ça coûte des
> tokens pour rien et on passe à côté des informations utiles »*). v3 (2026-07-17) a durci le
> seuil et la précision mais avait ÉCLIPSÉ le balisage du récap existant — restauré en v3.3
> (2026-07-18, exemple Kimi CLI : « il suffirait de mettre le petit symbole à partir du moment
> où il a dit Kimi CLI »).

## La convention « 🔊 » (contrat avec l'app)

Le bloc oral commence par `🔊 ` en début de ligne (le récap balisé, en fin de message ou en tête
de bilan). **Contrat côté code** (`extract_voice_block()`, banc 2026-07-16, élargi v3.5 2026-07-19) :
le marqueur est reconnu en **début de ligne** — puce `-`/`*`, chevron `>`, **titre `##` ou gras
tolérés DEVANT le marqueur** (dièses et étoiles exclus du bloc lu — `## 🔊 Bilan` est le geste
naturel d'un agent qui titre son bilan, le capteur le capte depuis v3.5). Un bloc de plus de
**1500 caractères est jeté EN SILENCE** (garde anti-🔊-décoratif `VOICE_BLOCK_MAX_LEN`) : l'app
retombe alors sur la lecture complète sans prévenir. Phase 1 : le nettoyeur lit toute
la réponse comme avant — le bloc 🔊 est simplement du texte parlé propre qui arrive en dernier.
**Phase 2 ✅ LIVRÉE côté app (2026-07-10)** : toggle opt-in `lecture_voice_block_only` « ne lire QUE
le bloc 🔊 quand il existe » (défaut OFF ; clé synchronisée cross-PC depuis 2026-07-16) — résumé gratuit, zéro Mistral,
lectures plus courtes, moins d'embouteillage dans la file multi-sessions. Implémentation : brique
unique `extract_voice_block()` (`tools/shadow_cleaner/deterministic_cleaner.py`) consommée au point
unique `on_done_event` (orchestrateur lecture) → couvre LC + LG + toutes plateformes, `event_type=done`
seulement (plans/questions toujours entiers). Fallback permanent : pas de bloc → le nettoyeur lit tout
(aucune dépendance dure). Détails : `memory/features/chat-reader.md § DS-2026-07-10-VOICE-BLOCK-CAPTEUR`.

## Synergie avec le plugin caveman

Conçu pour s'empiler : caveman gouverne la brièveté d'exécution ; speakapp-voice gagne à l'intérieur
des phrases de prose et sur le bloc final. Sans caveman, le mode marche seul (les deux registres tiennent).
Désactivation : dire « stop voice mode ».

## Installation

- **Ce PC (Florent)** : hook SessionStart déjà câblé dans `~/.claude/settings.json` (texte identique
  à celui du `plugin.json`). Pour mettre à jour le texte : éditer `plugin.json` ICI (source canonique),
  puis recopier dans le hook settings.json.
- **Autre PC / associé** : recopier le bloc hook SessionStart de `.claude-plugin/plugin.json` dans
  `~/.claude/settings.json` → `hooks.SessionStart`, ou installer le plugin quand il sera publié en
  marketplace (roadmap V2, `memory/roadmap/roadmap.md §4`).
- **Users SaaS (distribution)** : cadrage phase 1 fait 2026-07-10 — matrice vérifiée par outil +
  page Réglages « La voix de ton IA » + repo public dédié →
  `memory/_strategic/speakapp-voice-distribution-cadrage-2026-07-10.md` (à valider Florent avant dev).
- **Applis à règles** (AntiGravity, Cursor…) : `presets/antigravity-rules.md`.
- **Applis sans règles** (ChatGPT, Gemini, claude.ai web) : `presets/custom-instructions-fr.md`
  à coller dans les instructions personnalisées.

## Ce que ce plugin ne fait PAS

Il ne remplace ni le nettoyeur maison (filet universel, priorité numéro 1 de l'app) ni Mistral résumé
(opt-in, sources non coopératives). Il réduit leur charge à la source. Doctrine lecture :
`CLAUDE.md` racine § priorité 1 + `/shadow-cleaner`.
