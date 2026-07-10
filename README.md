# speakapp-voice — ton IA écrit pour l'oreille 🔊

Plugin **Claude Code** qui fait écrire l'agent **pour l'écoute** : ses réponses sont pensées pour
être lues à voix haute (par [SpeakApp](https://speakapp.work) ou tout autre lecteur vocal).

Ce que ça change, concrètement :

1. **Pendant l'exécution** : updates courts, mais des **mots à la place des symboles** dans la
   prose — jamais « = », « -> », « vs », « & » ; l'agent écrit « égale », « donne », « ou », « et ».
2. **Message final** : phrases courtes sujet-verbe, pas de fragments télégraphiques, pas de
   symboles dans la prose. Le code, les tableaux, les chemins et les commits restent intacts.
3. **La ligne 🔊** : chaque réponse finale se termine par une ligne commençant par « 🔊 » —
   un résumé parlé compact (ce qui est fait, ce que ça veut dire, la prochaine étape ou la
   question). Texte pur, zéro symbole, zéro markdown : idéal à lire à voix haute.

Conçu pour s'empiler avec le plugin `caveman` (lui gouverne la brièveté, speakapp-voice gagne à
l'intérieur des phrases) — et fonctionne aussi très bien seul.

## Installation

Dans un terminal :

```
claude plugin marketplace add Gremelinn0/speakapp-voice
claude plugin install speakapp-voice@speakapp
```

Ou depuis une session Claude Code : `/plugin marketplace add Gremelinn0/speakapp-voice`
puis `/plugin install speakapp-voice@speakapp`.

Désactiver ponctuellement : dire « stop voice mode » dans la session.
Désinstaller : `claude plugin uninstall speakapp-voice@speakapp`.

## Les autres applis IA (sans plugin)

Le même contrat existe en texte à coller dans les instructions personnalisées :

- [`presets/custom-instructions-fr.md`](presets/custom-instructions-fr.md) — ChatGPT
  (Réglages → Personnalisation), Gemini (Contexte personnel), claude.ai (Instructions for Claude).
- [`presets/antigravity-rules.md`](presets/antigravity-rules.md) — IDE à règles :
  AntiGravity (`~/.gemini/AGENTS.md`), Cursor (Rules), Windsurf…

L'app desktop [SpeakApp](https://speakapp.work) guide cette installation appli par appli
(page Réglages « La voix de ton IA ») et lit tes IA à voix haute.

---

## English (quick)

Claude Code plugin that makes the agent **write for the ear**: words instead of symbols in prose,
short speakable sentences in the final message, and every final answer ends with a compact spoken
summary line starting with 🔊. Built for [SpeakApp](https://speakapp.work) TTS reading — works with
any voice reader, stacks with the `caveman` plugin or runs standalone.

Install: `claude plugin marketplace add Gremelinn0/speakapp-voice` then
`claude plugin install speakapp-voice@speakapp`. Turn off in a session: say "stop voice mode".
Paste-in presets for ChatGPT, Gemini, claude.ai and rule-based IDEs live in [`presets/`](presets/).
