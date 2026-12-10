# Section 8 — Traçabilité, propositions éditoriales et statut

## Code availability — proposition v6

Le texte de disponibilité du code, avec la graine maîtresse et les sous-flux issus de `params_run.json` (ou placeholders explicites si ce fichier est absent), est enregistré dans `code_availability_v6.txt`. Le lien de dépôt demeure `[URL/DOI À CRÉER PAR LES AUTEURS]`.

## R1.2 — texte proposé pour §2.5

« SIFDA est un mécanisme de détection, non un mécanisme de récupération. La détection produit un signal de divergence ou de blocage : un délai local dépassé peut signaler une absence de progrès sous l’hypothèse de délai retenue, tandis qu’un rejet authentifié ou une comparaison finale échouée signale une incohérence observée. Ces signaux n’établissent pas à eux seuls une intention malveillante ni une cause racine. La récupération — exclusion, réparation, reconfiguration ou ré-enrôlement — est une action distincte, pilotée par un opérateur ou une politique externe au protocole. Dans le vocabulaire des détecteurs de défaillances de Chandra–Toueg [À VÉRIFIER], on peut décrire ces signaux comme de la suspicion; cela ne signifie pas que SIFDA satisfait une classe de complétude ou d’exactitude dans un réseau asynchrone général. E1 et E2 évaluent des règles d’alerte dans les modèles simulés retenus : elles ne sont pas assimilées à une preuve de complétude ou d’exactitude. »

## Décision éditoriale sur les citations [26] et [37]

Ne pas conserver l’association actuelle de [37] avec Chandra–Toueg sans vérification : les éléments de révision disponibles signalent que [37] correspond à un travail sur l’attaque de Rainbow et la récupération de clé, et non à la théorie des détecteurs de défaillances. Chandra–Toueg doit être cité comme vocabulaire conceptuel avec son entrée bibliographique et son numéro vérifiés; corriger l’indexation de [37] plutôt que de perpétuer une attribution incertaine. L’entrée [26] est décrite dans les éléments de révision comme portant sur la connectivité SDN dans un VANET, et non sur la détection d’intrusion ou la récupération : la retirer de ces affirmations, ou la limiter à un contexte de connectivité pertinent après vérification du titre et des métadonnées. Les deux entrées et leur emplacement exact dans le manuscrit restent **[À VÉRIFIER]** avant soumission.

## Références comparatives à vérifier

- BLS — Boneh–Lynn–Shacham (2004) : source primaire, titre et métadonnées **[À VÉRIFIER]**.
- Schnorr (1991) : source précise et adéquation à la construction citée **[À VÉRIFIER]**.
- Chandra–Toueg : entrée bibliographique et numéro de citation à confirmer **[À VÉRIFIER]**.
- Castro–Liskov : entrée bibliographique et contexte d’utilisation **[À VÉRIFIER]**.
- Schoenmakers (1999), PVSS : source et métadonnées **[À VÉRIFIER]**.

## Comparaison qualitative proposée

`comparison_qualitative_v6.csv` compare SIFDA, signatures individuelles, BLS/Schnorr agrégées, schémas à seuil, PVSS et consensus selon qui vérifie, le profil qualitatif de vérifications/participants, la perte d’une part et la cible publique. Les variantes changent ces propriétés; aucune ligne n’est un benchmark ni un résultat quantitatif.
