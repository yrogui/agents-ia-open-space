# Une organisation d'agents IA, supervisée par un humain

Démonstrateur interactif en 3D conçu par [expertiaX](https://expertiax.com), conseil en relation client et centres de contact. Vous souhaitez transposer ce modèle à votre centre de contact : [prenez contact](https://expertiax.com/fr/contact).

**[Voir la démo](https://yrogui.github.io/agents-ia-open-space/)**

## Le problème

Un consultant indépendant passe une part importante de son temps sur des tâches répétitives : veille, préparation des rendez-vous, suivi administratif, tri des demandes. Ce sont les mêmes tâches qui pèsent sur les équipes d'un centre de contact.

## L'organisation

Douze agents IA, répartis en six pôles. Chacun a un rôle précis et un créneau fixe.

| Pôle | Agents | En pratique en relation client |
|---|---|---|
| Veille | Alexia (Veille IA), Lucia (Veille CX) | Benchmark, veille outils et fournisseurs |
| Développement | Rania (Opportunités), Dalia (Préparation RDV), Talia (Réseau) | Détection de signaux, brief avant appel, qualification de leads |
| Administration | Valeria (Règlements), Emilia (Échéances), Olympia (Clôture) | Contrôle de cohérence avant traitement, échéances contractuelles, reporting hebdomadaire relu par un humain |
| Exploitation | Cecilia (Surveillance technique) | Supervision de plateforme et des flux |
| Demandes entrantes | Tria (Qualification), Samia (Synthèse) | Routage et qualification, résumé après appel, réponse assistée |
| Pilotage | Victoria (Coordination) | Pilotage des priorités et de la performance |

## Le principe

```
planification  →  agent IA  →  accès minimaux  →  proposition  →  validation humaine (puis contrôle par échantillon)  →  journal
```

## Les garde-fous

- **Lecture d'abord** : la plupart des agents lisent et préparent ; aucun ne paie, et aucun ne supprime de contenu, hormis les suppressions prévues par les règles de conservation des données, elles-mêmes journalisées.
- **Un humain valide, puis contrôle** : les agents proposent. Pendant l'essai, chaque proposition est validée à la main ; une fois un seuil de fiabilité atteint, l'application devient automatique et l'humain contrôle par échantillon.
- **Liste fermée** : un agent de classement ne peut choisir qu'entre des catégories prévues à l'avance.
- **Cas sensibles écartés avant l'IA** : ils restent traités à la main.
- **Protection des données dès la conception** : accès minimaux, journal de chaque passage.

## Les limites

Un agent se trompe : c'est pourquoi il commence en mode « propose sans appliquer » et pourquoi chaque passage est journalisé. Les gains se mesurent agent par agent, après la période d'essai. Premier indicateur suivi : le taux d'accord entre les catégories proposées par l'agent de qualification et la validation humaine, avant tout passage en automatique.

## La démo

Une journée type fictive : faites tourner la maquette, choisissez un jour et une heure, cliquez sur un agent pour voir sa fiche, ou « Se promener » pour visiter les pièces. Toutes les données affichées sont des données de démonstration. Sans 3D (navigateur ou appareil qui la bloque), les pôles, les fiches et le journal restent lisibles.

---

### In English

An interactive 3D demo of twelve AI agents organised in six areas, each with a narrow role and a fixed schedule, mostly read-only, under human supervision: a human validates every proposal during the trial period, then spot-checks once a measured reliability threshold is reached. Each agent card shows its contact-centre equivalent (routing and qualification, after-call summary, pre-call brief, platform monitoring). All data shown is demo data. Built by [expertiaX](https://expertiax.com), CX and contact-centre consulting.

---

© expertiaX, tous droits réservés. La bibliothèque 3D [three.js](https://threejs.org) (r147) est distribuée sous licence MIT (`vendor/LICENSE-three.txt`) ; la police Schibsted Grotesk sous licence SIL OFL 1.1 (`vendor/fonts/LICENSE-OFL.txt`).
