# Jumeau numérique d'une ligne de tri industrielle

Un automate Siemens S7-1200 commande une ligne de tri de caisses par hauteur dans Factory I/O. J'ai conçu la séquence automate, testé son fonctionnement en co-simulation et dessiné les schémas d'une armoire de commande.

[English](README.md) · [Rapport technique (PDF)](report/rapport.pdf) · [Guide de co-simulation en anglais](docs/en/runbook-co-simulation.md)

![Ligne de tri en fonctionnement dans Factory I/O](screenshots/factory-io/02-factory-io-running.png)

## Fonctionnement

Un rideau lumineux mesure la hauteur de chaque caisse. Un plateau tournant dirige les caisses basses à gauche et les hautes à droite. L'automate émet la caisse suivante dès que la précédente quitte le plateau. Un interverrouillage bloque la caisse entrante jusqu'au retour du plateau en position initiale. Lors d'un arrêt normal, les caisses déjà engagées terminent leur trajet.

| Résultat | Preuve |
| --- | --- |
| **+21 % de cadence en simulation** | De 303 s à 250 s pour 10 caisses, soit une cadence équivalente d'environ 119 à 144 caisses par heure. [Séquence et mesures](docs/en/sorting-sequence.md#performance) |
| **29 résultats d'essais manuels consignés** | Modes Auto et Manuel, arrêts, logique de tri et émission anticipée des caisses. [Journal d'essais](docs/en/plc-test-log.md) |
| **Cinq feuilles de schéma électrique** | Étude théorique de l'armoire avec départs moteurs, alimentation 24 V, circuit d'arrêt d'urgence et câblage de l'automate. [Schémas électriques](electrical/README.md) |

## Fichiers du projet

- [Archive TIA Portal V18](tia-portal/README.md) et [export du programme automate (PDF)](plc/printouts/PLC_Sorting_Ladder_and_KPI.pdf), avec la séquence Ladder et le bloc KPI en SCL.
- [Architecture automate](docs/en/plc-architecture.md) et [table d'affectation des E/S de simulation](docs/en/io-mapping.md).
- [Guide de co-simulation](docs/en/runbook-co-simulation.md) pour TIA Portal V18, S7-PLCSIM V18 SP2 et Factory I/O 2.5.10.
- [Journal de dépannage](TROUBLESHOOTING.md) avec les principaux diagnostics et le détail des investigations.

[Licence MIT](LICENSE)
