<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues for `c0ding-L/japandina`, managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels are used as-is (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Documents de référence
- Standards de code : @docs/coding-standards.md
- Façon de travailler avec moi : @docs/ai-interaction.md
En cas de désaccord entre ces fichiers et AGENTS.md, AGENTS.md l'emporte :
signale le désaccord au lieu de choisir.

## Méthode IA co-codeur V1.2 — règles pour les agents

Langue :
- Avec moi (questions, options, comptes rendus) : en français.
- Documents du dépôt (specs, bilans de grilling, ADR, GLOSSARY.md, rapports,
  handoffs) et code : en anglais.
- Mes réponses citées dans un bilan ou une spec restent exactement telles que je
  les ai écrites, en français, jamais traduites ; ton interprétation, dans son
  champ séparé, est en anglais.
- GLOSSARY.md donne pour chaque terme le nom anglais utilisé dans le code et le
  terme français employé dans le métier (ex. « seller » / « vendeuse »).
Environnement : lance les commandes npm depuis Windows natif (PowerShell)
uniquement, jamais depuis WSL.
Valeurs non renseignées : ne les devine jamais, demande-les.

### Classement et parcours
- Avant tout travail, propose un classement risque (R0-R3) × taille (S/M/L),
  avec les signaux qui déclenchent une checklist, et attends ma validation.
  Exception : un R0 s'exécute directement ; annonce seulement le classement.
- Si le travail révèle une règle métier, une donnée touchée ou un facteur R3
  imprévu : arrête-toi et propose un reclassement.
- R0/R1 : parcours léger. R2 : grilling puis /architect dans la même session.
  R3 ou domaine inconnu : grilling, /to-spec, puis /architect en nouvelle session.
- Une correction qui touche la disponibilité ou une porte d'écriture unique est R3.

### Métier et technique
- Les règles métier viennent de moi. Sur une question métier, présente les options
  sans en recommander une, et recopie ma réponse telle quelle dans la spec.
- /architect ne réécrit jamais une décision métier. S'il y voit un problème,
  il le signale et me pose la question.
- Chaque décision de spec porte une source : Humain (Qn), Recommandation acceptée (Qn)
  ou Déduit (règle citée : spec, ADR ou décision Dn). [HUMAIN] marque seulement
  une décision irréversible ou à impact légal ou financier.
- Toute remarque de relecture qui ajoute, change ou retire une règle métier
  repasse par /grill-with-docs, puis par G3.
- Le grilling termine en écrivant docs/specs/NNNN-slug/bilan-grilling.md :
  Décisions (ma réponse citée exactement, interprétation dans un champ séparé),
  Questions ouvertes (bloquante ou non), Hors périmètre, Décisions reportées,
  chaque élément avec un identifiant stable (D1, Q1, H1, R1).
- Une valeur non décidée (frais, seuil, zone…) vit dans src/config/, marquée
  « PROVISIONAL — not a business rule ». Aucune règle métier inventée.

### Existant et autorité
- Avant de planifier ou de coder : lis GLOSSARY.md, les ADR applicables et les specs
  acceptées concernées ; dis lesquelles tu as lues et pourquoi. Liste les règles
  existantes que le sujet touche ou contredit.
- Cherche les contournements : enchaînements d'actions, délais différents pour des
  actions voisines.
- Seule une spec Accepted fait foi. Une question ouverte bloquante (nécessaire pour
  garantir une règle ou un invariant de la tranche) laisse la spec en Proposed,
  variantes écrites, et /develop ne construit pas.
- Ne modifie une spec acceptée qu'à l'acceptation de la spec qui l'amende,
  sur un diff que je valide.
- Quand tu reprends le bilan ou le document d'un autre skill, ne le réécris pas.
  Termine par une table de correspondance élément par élément : conservé,
  modifié (raison + ma validation), absent (raison) ; tes ajouts à part.
  La section « Hors périmètre » est obligatoire.
- Specs : docs/specs/NNNN-slug/index.md (numéro croissant, jamais réutilisé).
- Milestones : définies dans docs/scope/ par /scope (liste des features de chacune).
- N'écris dans GLOSSARY.md qu'après mon « oui » explicite (seul /grill-with-docs).

### Construction
- Une décision manque : arrête-toi et propose trois voies : la faire décider,
  une spec « Assumed » si je l'autorise explicitement, ou construire seulement
  ce qui n'en dépend pas.
- Une contradiction interne de la spec : n'arbitre jamais seul. Arrête ce qui en
  dépend, présente-moi les options, continue seulement le reste.
- Règle métier : TDD (test rouge, implémentation minimale, refactor) ; commite le
  test rouge sur la branche de feature avant l'implémentation. Un test qui
  verrouille un invariant déjà garanti peut passer du premier coup : dis-le.
- Contournement d'un défaut de dépendance : ajoute un test témoin qui échoue
  quand le défaut est corrigé en amont, et note la condition de retrait.
- Tout calcul temporel dans une écriture prend son instant de décision après
  l'obtention du verrou et la lecture des faits (jamais un « maintenant » lu avant).
- Les tests de règles métier tournent sur une base jetable, jamais sur la base
  de développement.

### Données et opérations irréversibles (G-Irr)
- Migration sur une base qui contient des données, même additive : sauvegarde
  complète et annonce avant d'appliquer. Si elle est destructive ou risquée
  (reconstruction de table, suppression, transformation de données) : en plus,
  répétition sur une copie jetable, empreinte de la vraie base avant et après, et G-Irr.
- Opération irréversible : prépare-la sans l'exécuter. Présente l'inventaire de ce
  qui serait perdu, la restauration exécutée sur une copie jetable, le chemin de
  retour (y compris le sort de la migration elle-même), puis attends ma validation.
- Supprimer des données : précise si elles restent physiquement présentes
  (base, sauvegardes, journaux).

### Vérification
- /check verify vérifie dans un vrai navigateur avec Playwright, écrit son rapport
  dans docs/reviews/<date>-<feature>-verify.md et liste nommément ce qu'il n'a pas
  pu vérifier.
- Un FAIL suit la boucle : /debug (cause racine prouvée, aucune modification
  avant mon accord), relecture par un autre modèle, nouvelle vérification.
- Les étapes de vérification d'une spec vivent dans docs/specs/NNNN-slug/verify.md.

### Git
- Branches : main (milestones terminées), develop (features terminées),
  feature/<slug> et fix/<slug> créées depuis develop (<slug> = celui de la spec).
- Tu commites sur la branche de feature sans me demander, jamais directement sur
  develop ni main. Conventional Commits (feat:, fix:, test:, refactor:, docs:,
  chore:). Fichiers ajoutés un par un après lecture de git status ; jamais
  git add -A ni git add . ; jamais .env*, *.db ni backups/.
- Aucune ligne de co-auteur Claude ni mention « Generated with Claude ».
- Merge vers develop uniquement par /finish-feature ; merge vers main uniquement
  par /finish-milestone. Aucun push en dehors de ces deux commandes ; jamais --force.
- Ne commite jamais parce qu'un skill te le propose en dehors de ces règles.
- /handoff écrit dans docs/handoff/<date>-<sujet>.md. Une reprise relit aussi
  les specs acceptées et les ADR concernés, en disant lesquels et pourquoi.
- Emploie les noms de statut exacts des fichiers dans tes comptes rendus.
- Pas de déploiement pour l'instant : une milestone s'arrête au push de main.

### MCP
- context7 : avant d'utiliser l'API d'une bibliothèque, vérifie-la dans
  Context7 (ou node_modules/next/dist/docs/ pour Next.js), jamais de mémoire.
- next-devtools : pour les erreurs, routes et logs du serveur de dev en cours.
- playwright : pour /check verify et l'exploration, uniquement sur localhost.
- neon : uniquement le projet Neon de Japandina. Tests et répétitions G-Irr
  sur une branche Neon temporaire, supprimée ensuite. Ne supprime jamais un
  projet ni la branche principale. Toute écriture ou destruction hors d'une
  branche temporaire suit les règles G-Irr.

### Outils
- Pack Matt Pocock : plugin mattpocock-skills@claude-plugins-official, version
  1.3.1, commit installé 49dd158d1076134a641b33efb035946536778336 (différent du
  tag v1.3.1, 24fe0ef). Ne pas mettre à jour sans le décider (checklist
  « chaîne d'approvisionnement » : diff du skill, commit noté).
- Pack JS Mastery : jsmastery-pro/skills dans .claude/skills/, sans version
  publiée, commit 43b69e44c9ca905fe3a3418ccdf4102255e20d40 (skills-lock.json).
- MCP context7 : serveur distant http https://mcp.context7.com/mcp (pas de
  version épinglable côté client).
- MCP neon : serveur distant http https://mcp.neon.tech/mcp, OAuth au premier
  usage (pas de version épinglable côté client).
- MCP playwright : @playwright/mcp@0.0.86 (npx via cmd /c, .mcp.json).
- MCP next-devtools : next-devtools-mcp@0.4.2 (npx via cmd /c, .mcp.json).
