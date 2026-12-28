# TODO : IA 101

Backlog des améliorations identifiées depuis l'analyse du 2026-07-24. Dernier audit transversal : **25 septembre 2026**. Coché = fait.

## 1. Fraîcheur du contenu (priorité haute)

Diagnostic mis à jour après l'audit du 2026-09-25 (voir `AUDIT-2026-09-25.md` et `ressources/suivi-des-sources.md`).

- [x] Actualiser la gamme de modèles après les sorties de septembre 2026 : GPT-6 Sol/Luna, Claude Opus 5.5, Gemini 3.8 Flash, Muse Spark 1.3 et Grok 4.7
- [x] Corriger les affirmations non étayées sur A2A et Microsoft Agent Framework
- [x] Ajouter une date de vérification et des sources primaires visibles sur les pages les plus périssables

- [x] ~~Remplacer les références "Llama 4" par "Muse Spark" (Meta a abandonné Llama comme modèle vitrine en avril 2026)~~ → corrigé dans `fondamentaux/types-dia.mdx`, `context-engineering/fenetre-de-contexte.mdx`, `fondamentaux/modeles-de-langage.mdx`, `ressources/glossaire.mdx` par `pedagogue-ia101` (2026-08-11)
- [x] ~~Corriger `AGENTS.md:31` qui cite encore GPT-4o/Claude 3.5 Sonnet/Gemini 1.5 Pro comme "modèles récents"~~ → corrigé par `pedagogue-ia101` (2026-08-11)
- [x] ~~Ajouter une leçon sur le MCP et les agents outillés~~ → déjà couvert en profondeur dans `context-engineering/agents-et-outils.mdx` (MCP, A2A) + `ressources/glossaire.mdx`. Constaté obsolète lors de l'audit du 2026-08-11
- [x] ~~Ajouter une leçon sur les modèles de raisonnement~~ → déjà couvert dans `prompt-engineering/chain-of-thought.mdx`. Constaté obsolète lors de l'audit du 2026-08-11
- [x] ~~Actualiser le chiffre IEA dans `ia-responsable/empreinte-environnementale.mdx` avec le rapport de suivi d'avril 2026 (485 TWh en 2025, +17 %)~~ → corrigé, référence ajoutée aussi dans `ia-responsable/ressources-ia-responsable.mdx` par `pedagogue-ia101` (2026-08-11)
- [x] ~~Ajouter un indicateur de dernière révision par page~~ → décidé de ne pas l'ajouter (2026-08-11) : redondant avec la page Nouveautés et le registre de fraîcheur, aurait ajouté de la maintenance sur 33 pages sans valeur claire pour le lecteur
- [x] Créer une page "Nouveautés" / changelog pédagogique → `ressources/nouveautes.mdx` créée (2026-08-11), historique rétro-rempli depuis le lancement du cours (24/07/2026), ajoutée en fin du groupe « Références »
- [x] Intégrer le basculement AI Act du 2 décembre 2026 (délai de grâce du marquage échu, nouvelles interdictions) dans `ia-responsable/cadre-reglementaire.mdx` (2026-12-07)
- [x] ~~Mistral Large 4 : confirmer la fenêtre de contexte sur docs.mistral.ai avant de remplacer Large 3~~ → 1 000 000 tokens, Large 3 remplacé (2026-12-28, extraits de recherche des pages officielles)
- [x] ~~Surveillance : OpenAI a révélé le nom "Astra" pour son prochain modèle majeur~~ → Astra confirmé et sorti sous le nom GPT-6 Astra le 03/09/2026, devient le modèle phare d'OpenAI (GPT-5.6 reste disponible en parallèle). Références mises à jour par `pedagogue-ia101` (2026-09-07) dans `fondamentaux/modeles-de-langage.mdx`, `fondamentaux/types-dia.mdx`, `fondamentaux/tokens-et-embeddings.mdx`, `prompt-engineering/chain-of-thought.mdx`, `context-engineering/fenetre-de-contexte.mdx`, `ressources/outils-et-plateformes.mdx`, `ressources/glossaire.mdx`

- [ ] Veille 2026-11-30 : trancher la hiérarchie de la famille Gemini 4 (Neon, Argon, Carbon, Hydrogen, désormais aussi Helium, annoncé le 18/12/2026) et le statut de Gemini 3.8 Flash. Veille 2026-12-21 : la page des dépréciations de l'API Gemini ne liste aucun arrêt pour 3.8 Flash et aucune source Google ne classe les modèles, donc non tranché. Veille 2026-12-28 : Gemini 4 Carbon ajouté aux leçons, hiérarchie face à Neon toujours non confirmée
- [ ] Veille 2026-12-21 : Mistral 5 Flash et Mistral 5 Nano (aperçus à poids ouverts du 17/12/2026 selon SiliconANGLE), lire la source primaire mistral.ai avant tout ajout aux leçons. Veille 2026-12-28 : aperçu public et contexte d'1 M de tokens confirmés par extraits de mistral.ai/news/mistral-5/, attendre la disponibilité générale
- [x] ~~Veille 2026-11-30 : Mistral Large 4, confirmer la fenêtre de contexte (1 M annoncé vs 512 K exposés) sur mistral.ai avant de remplacer Mistral Large 3~~ → fait (2026-12-28). Réserve consignée au registre : OpenRouter expose 524 288 tokens
- [x] ~~Veille 2026-11-30 : AI Act, basculer la ligne « marquage lisible par machine » du 02/12/2026 en « En vigueur »~~ → fait par la veille du 2026-12-07 (PR #20)

## 2. Engagement & découvrabilité

Le site donne du contenu gratuit mais n'a aucun mécanisme pour transformer les lecteurs en audience durable.

- [x] Renseigner `footer.socials` dans `docs.json` → site + LinkedIn ajoutés (2026-08-01)
- [x] Ajouter une page "À propos" → page `ressources/le-projet.mdx` créée (genèse, mention IA, stack), placée en haut de la sidebar (2026-08-01). NB : `images/nicolas-sandoz.png` reste disponible mais non utilisée sur cette page
- [x] Ajouter un moyen de capter les lecteurs → lien LinkedIn ajouté au footer et à la page "Le Projet" (2026-08-01). Newsletter non mise en place
- [x] Ajouter un CTA de feedback en fin de leçon → `docs.json` a déjà `feedback.thumbsRating: true` (widget natif Mintlify actif sur toutes les pages), constaté lors de la relecture du 2026-08-11. Un CTA de partage dédié reste à considérer si besoin, mais le feedback de base est couvert

## 2 bis. Nouvelle partie « IA Responsable » (2026-08-04)

Quatrième onglet ajouté après Context Engineering : 9 pages dans `ia-responsable/`, réparties en 3 groupes (impact environnemental, impacts humains et sociétaux, passer à l'action). Sources primaires vérifiées à la date du 2026-08-04.

- [x] Faire de `ia-responsable/cadre-reglementaire.mdx` et `ia-responsable/ordres-de-grandeur.mdx` des cibles de veille prioritaires → périmètre n°3 ajouté à `veilleur-ia101`, avec exigence de sources primaires sur le réglementaire (2026-08-04)
- [x] Sortir le groupe « Ressources » de l'onglet Context Engineering → onglet « Ressources » autonome en fin de navigation (2026-08-04). La page de sources du chapitre IA Responsable a été renommée « Sources & références » pour éviter la confusion
- [x] Trancher tutoiement/vouvoiement → **vouvoiement**, `AGENTS.md` corrigé (il prescrivait « tu » à tort). Le contenu était déjà conforme ; le tutoiement reste admis à l'intérieur des exemples de prompts, où il s'adresse au modèle (2026-08-04)

## 3. Pédagogie

- [x] Ajouter un quiz de fin de chapitre pour ancrer l'apprentissage → un `<Accordion>` "Testez vos connaissances" ajouté sur les 33 leçons des 4 chapitres (2026-08-11)
- [x] Indiquer un niveau de difficulté / prérequis par section → bloc `<Info>` (Niveau · Prérequis · Temps de lecture) ajouté en tête des 33 leçons des 4 chapitres (2026-08-11)
- [x] Exercices pratiques "à essayer maintenant" avec des prompts copiables → `prompt-engineering/patterns-reutilisables.mdx` (2026-07-24), + technique d'auto-évaluation ajoutée dans `prompts-iteratifs.mdx`
- [x] Corriger les simplifications trompeuses sur les paramètres, les capacités émergentes, les embeddings et le Chain-of-Thought (2026-09-25)
- [ ] Étendre les exercices pratiques avec critères d'auto-évaluation aux 23 leçons qui n'en proposent pas encore, par lots de 6 pages
- [ ] Définir 3 parcours courts sur l'accueil : découverte, usage professionnel et conception d'applications

## 4. Technique / SEO

- [x] Vérifier les liens externes cités → 79 URLs du site testées (HTTP HEAD/GET) le 2026-08-11 : toutes valides. Les 403/999 observés (openai.com, claude.ai, x.ai, iso.org, dl.acm.org, linkedin.com) sont des blocages anti-bot connus de ces domaines, pas des liens cassés
- [x] Configurer une image `og:image` par défaut dans `docs.json` pour le partage social → déjà en place (`seo.image`), constaté lors de la relecture du 2026-08-11
- [x] Revoir `AGENTS.md` → déjà personnalisé (rôles des agents, ton, vouvoiement, bornes de contenu), ce n'est plus le template par défaut. Constaté lors de la relecture du 2026-08-11
- [ ] Centraliser les références de modèles dans une source structurée unique afin d'éviter les divergences entre les 7 pages qui les citent
- [ ] Ajouter un contrôle automatisé des liens internes, des métadonnées et des faits arrivés à échéance dans `ressources/suivi-des-sources.md`

## 5. Process

- [x] Mettre en place une cadence de révision régulière → veille hebdomadaire automatisée (2026-08-01) : agent `veilleur-ia101` (veille, lecture seule) + routine Claude Code cloud du lundi matin qui orchestre `veilleur-ia101` puis `pedagogue-ia101` et ouvre une PR à revoir. Voir `.claude/agents/veilleur-ia101.md`
- [ ] Décider d'un rythme de publication de nouvelles leçons pour donner une raison de revenir sur le site
