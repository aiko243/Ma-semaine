# daily journal

mon petit planner perso (to-do, routines, rdv, humeur). installé sur l'écran d'accueil de l'ipad et du tel.

https://aiko243.github.io/Ma-semaine/

notes pour moi :
- penser à changer le ?v= dans index.html quand je modifie le css ou le js, sinon l'ipad garde l'ancienne version
- synchro avec firebase (users/{uid}), sauvegarde auto tous les jours dans users/{uid}/backups
- règles firestore : read/write seulement si request.auth.uid == uid (sur users/{uid}/{document=**})
- tests : `python tests/run_tests.py` (il faut playwright)
