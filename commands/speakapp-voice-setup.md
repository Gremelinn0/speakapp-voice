---
description: Vérifie que le mode voix tire vraiment dans cette session, explique ce qu'il change concrètement dans les réponses, et répond au « pourquoi je ne vois aucune différence ».
argument-hint: "[--uninstall]"
---

# Setup — speakapp-voice

Tu exécutes le setup de ce pack. Trois fonctions, **dans cet ordre** : VÉRIFIER, INSTALLER, EXPLIQUER.

> 🎙️ **Ce pack est particulier : il n'a AUCUNE compétence.** Il est fait de **hooks** — du texte
> injecté automatiquement au démarrage de session et à chaque message. Il n'y a donc rien à invoquer,
> et **aucune autre surface** pour répondre aux questions de l'utilisateur : **cette commande est la
> seule**. Traite-la comme la documentation vivante du pack, pas comme une formalité d'installation.

> ⚠️ **Le verdict se CALCULE.** **« Non vérifiable » est une réponse autorisée** ; une case cochée
> sans mesure derrière est pire qu'une case absente.

## Si l'argument est `--uninstall`

Le pack **n'écrit aucun fichier**. Deux cas selon la façon dont il est arrivé :

- **Installé en plugin** → `/plugin uninstall speakapp-voice` suffit, les hooks partent avec.
- **Recopié à la main** dans `~/.claude/settings.json` → les blocs `hooks.SessionStart` et
  `hooks.UserPromptSubmit` y sont **encore**, et le plugin ne les connaît pas. **Vérifie-le** et
  montre-lui les blocs concernés. **Ne les retire pas toi-même** : `settings.json` peut contenir les
  hooks d'autres outils, et une édition à l'aveugle casserait davantage que ça ne nettoie.

Pour couper le mode sans rien désinstaller, il suffit de dire **« stop voice mode »**.

## 1 — VÉRIFIER

**a) Le hook tire-t-il dans CETTE session ?** C'est la seule vérification qui compte, et tu as la
réponse sous les yeux : **regarde ton propre contexte de session**. Si le texte du mode voix y est
présent (il commence par « SPEAKAPP VOICE MODE ACTIVE »), le hook a tiré.

- **Présent** → ✅ le mode est actif, ici, maintenant. Preuve directe.
- **Absent** → ⚠️ **c'est normal si le plugin vient d'être installé** : les hooks `SessionStart` ne
  s'appliquent qu'**au démarrage** d'une session. Il faut en ouvrir une nouvelle. **Dis-le
  explicitement** — c'est de très loin la première cause de « ça ne marche pas ».

**b) Comment est-il arrivé ?** Regarde si `~/.claude/settings.json` contient déjà des hooks au texte
similaire. Si **oui ET** que le plugin est installé, il y a **doublon** : le texte est injecté deux
fois, ce qui gonfle le contexte sans rien améliorer. Signale-le, propose de garder **une seule** des
deux voies (le plugin, de préférence — il se met à jour).

**c) Les presets.** Liste `presets/`. Ils servent aux **autres** outils (assistants à règles, ou
interfaces web sans hooks) — ce sont des textes à coller, pas des fichiers que le pack installe.

## 2 — INSTALLER

**Rien à installer.** Les hooks sont déclarés dans `.claude-plugin/plugin.json` et s'activent seuls.

Le seul geste utile, si (a) est absent : **ouvrir une nouvelle session**. Si l'utilisateur veut le
mode sur un autre outil (un assistant à règles, une interface web), oriente-le vers le preset qui
correspond, dans `presets/`.

## 3 — EXPLIQUER

**Ce que ça change, concrètement.** Les réponses sont écrites pour être **entendues** autant que lues :
phrases courtes en sujet-verbe plutôt que fragments télégraphiques, mots au lieu de symboles dans la
prose (« égale » plutôt que le signe), et un corps **structuré pour l'œil** — blocs courts, une idée
par ligne. Le code, les tableaux et les chemins ne changent pas : ils ne se lisent pas à voix haute.

**La ligne parlée.** Sur une réponse **vraiment longue**, ou si l'utilisateur demande un récap, une
seule ligne courte porte l'essentiel : le verdict, puis ce qu'on attend de lui. Elle est **précise**
(dates, montants, chiffres — la voix les lit très bien) et ne répète jamais ce que le corps montre
déjà. Sur une réponse courte, **il n'y a pas de ligne** : le message entier s'écoute déjà.

**Pourquoi tu ne vois aucune différence.**
1. **Tu n'as pas ouvert de nouvelle session** depuis l'installation — cause n°1, de loin.
2. **Tes réponses sont courtes** : c'est le fonctionnement voulu, pas une panne. Le mode ne se
   manifeste pleinement que sur une vraie session de travail.
3. **Quelqu'un a dit « stop voice mode »** dans cette session.
4. Tu attends une lecture à voix haute : le pack **écrit pour être lu à voix haute**, il ne
   **produit** pas le son. La synthèse vocale, c'est l'application qui s'en charge.

## Le rapport final

```
Hook actif ici     : ✅ oui (texte présent en session) | ⚠️ non — ouvre une nouvelle session
Voie d'installation: plugin | manuelle (settings.json) | les deux → doublon à trancher
Presets fournis    : <n> — <noms>
Écrit sur la machine : rien
```

Puis **une** phrase : ce qu'il verra changer, ou le seul geste qui manque.
