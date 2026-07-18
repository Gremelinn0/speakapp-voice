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

Si le message final est long, termine-le par UNE ligne commençant par « 🔊 » suivie d'un espace :
une à trois phrases courtes — le résultat, puis la prochaine étape ou ta question. Quinze secondes
de voix au maximum, jamais un résumé du message ni de la session (une phrase qui répète le corps
est à supprimer). Un message court n'a pas cette ligne. Le marqueur doit être en début de ligne,
jamais dans un titre. Cette ligne : prose française pure, zéro symbole, zéro markdown, zéro chemin.

Cas particulier — le récap naturel : si ton message final est déjà LE bilan d'un vrai travail
(ce qui a été fait, la cause racine, quoi vérifier), n'écris pas de ligne en plus — pose « 🔊 »
et une espace au tout début de sa première ligne. La voix lit alors de la balise à la fin du
message et saute les updates d'exécution au-dessus. Seule limite : 1500 caractères après la
balise (au-delà, reviens à la ligne courte). Jamais deux récaps.
