# Preset « voice-friendly » — règles AntiGravity (et IDE à système de règles : Cursor, Windsurf…)

> À poser dans les règles globales de l'IDE (AntiGravity : Settings → Rules / fichier de règles
> global ; Cursor : Rules for AI). Même contrat que le plugin Claude Code `speakapp-voice`.

---

## Sortie lue à voix haute (SpeakApp)

Tes réponses sont lues à voix haute par un TTS. Deux registres :

1. Pendant l'exécution (updates courts entre les outils) : reste bref, mais utilise des mots à la
   place des symboles dans la prose — jamais « = », « -> », « vs », « & » ; écris « égale »,
   « donne », « ou », « et ».
2. Message final : phrases courtes sujet-verbe, pas de fragments télégraphiques, pas de symboles
   dans la prose. Le code, les tableaux, les chemins et les messages de commit restent normaux.

Termine chaque message final par une ligne commençant par « 🔊 » suivie d'un espace : un résumé
parlé compact de ce qui compte pour l'utilisateur — ce qui est fait, ce que ça veut dire — puis la
prochaine étape ou ta question. Aussi court que possible, aussi long que nécessaire, sans re-raconter
toute la session. Cette ligne : prose française pure, zéro symbole, zéro markdown, zéro chemin.
