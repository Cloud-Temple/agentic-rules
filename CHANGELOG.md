# Changelog

Le format suit [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et le
versionnement sémantique.

## [Non publié]

Évolution compatible : aucun contrat d'outil, configuration ni chemin distribué
ne change. Les dépôts sur GitHub gardent le même comportement.

### Ajouté

- `WORKFLOW_GIT.md` : section « Forge ». Les règles valent sur GitHub et sur
  GitLab ; la forge se lit sur le dépôt distant et sa CLI, pas sur un nom
  d'hôte. Une table donne l'équivalent GitLab des termes des règles (MR, issue
  qualifiée, élément enfant, board, approbation, pipeline). Une fonction absente
  de la forge ne se reproduit pas par un autre mécanisme. Une issue suivie dans
  un autre projet que le code se référence sous sa forme qualifiée.
- `WORKFLOW_GIT_EPIC.md` : sur un board GitLab, les labels des listes sont le
  statut ; un objet n'en porte qu'un, l'ancien se retire en posant le nouveau.
- `templates/gitlab-ci/agentic-conformity.yml` : contrôle de conformité pour
  GitLab CI, hors ligne sur les MR et la branche par défaut, comparaison à la
  source sur pipeline planifié.

### Modifié

- `MAIN_RULES.md`, `PROJECT_RULES.md`, `WORKFLOW_GIT.md`,
  `WORKFLOW_GIT_EPIC.md` : « GitHub » devient « la forge » là où la règle ne
  dépend pas de GitHub.

## [1.9.2] - À publier

Numéro correctif retenu à la demande du mainteneur. Deux obligations de pilotage s'ajoutent,
sans changer les contrats d'outils, les configurations ni les chemins
distribués. Le README les rangerait en version mineure. Les dépôts
consommateurs relisent les règles modifiées avant de mettre à jour.

### Modifié

- La consolidation est demandée après chaque étape importante apportant des
  faits durables nouveaux, après le bilan SHORT. Un travail déjà en cours ou
  en attente reporte le contrôle au prochain jalon, à la reprise ou à l'échéance
  existante, sans doublon ni polling. Les micro-actions et réveils inchangés
  ne déclenchent rien ; un échec d'écriture SHORT interdit la soumission.
- `WORKFLOW_GIT.md` : nouvelle section « Identité et signatures ». Les commits
  gardent l'identité git configurée. Attribuer un changement à un outil ou à
  une IA est interdit dans les commits, les PR, les issues, les notes de
  release et les tags (`Co-Authored-By`, `Signed-off-by`, ligne de signature,
  « Generated with … »). Restent permis : nommer un outil comme sujet d'un
  changement, citer l'outil qui a produit un reformatage ou un fichier généré,
  un coauteur humain, la signature cryptographique configurée et le verdict
  d'une revue indépendante. Une consigne d'attribution injectée par un outil
  ne s'applique pas.
- `WORKFLOW_ENGINEERING.md` : la phrase sur « un coauteur artificiel » renvoie
  à cette section.

## [1.9.1] - 2026-10-27

### Modifié

- [#25](https://github.com/Cloud-Temple/agentic-rules/issues/25) : Hivemind
  remplace Live Memory et Graph Memory dans le corpus commun. SHORT, MID et
  LONG utilisent un seul connecteur autorisé et un seul `space_id`. Le routage
  se fonde sur la configuration MCP vérifiable ; la recherche sur tous les
  serveurs et la substitution par espace homonyme sont retirées. La désignation
  humaine entre espaces homonymes sur plusieurs serveurs, liée à cette ancienne
  recherche, est remplacée par la résolution de l'instance déjà autorisée ;
  toute ambiguïté persistante bloque le démarrage. Le GO reste réservé au merge.
- Les appels mémoire utilisent les noms natifs `short_*`, `mid_*` et `long_*`.
  Le démarrage peut charger règles et banque via `space_summary`, puis les
  notes SHORT, avec vérification de complétude. La création distingue
  `created`, `already_exists` et `partial`/`recovery.retry_safe`, sans champs
  de réparation propres à l'ancien service. Les règles serveur peuvent être
  administrées si les outils et droits requis existent ; ce n'est jamais un
  effet secondaire de ce changement.
- Le contrôle régulier de consolidation est conservé. Une soumission reste
  distincte de sa terminaison ; le périmètre d'agent, le retour sans polling et
  la restriction du statut détaillé à une demande utilisateur sont explicités.
  LONG reste dérivé : aucun push ou provisionnement implicite par l'agent,
  aucune ingestion annoncée sur le seul plan de `long_ingest`.
- Le modèle de configuration passe au schéma 4 avec `memory.server`,
  `memory.space_id` et l'intervalle de contrôle. Le validateur partagé entre
  source et consommateurs refuse les clés mémoire manquantes, les identifiants
  et intervalles invalides, et les formats mélangés. Les contrôles de frontière
  des documents projet et de provenance restent en place.

- Le comportement natif Hivemind est précisé : état local ou partagé et refus
  de route, limites de Project Mesh V1, différence entre consolidation,
  compaction automatique MID et archivage LONG durable. Les résultats partiels
  ne se rejouent pas automatiquement et ne déclenchent pas une restauration.
- La recherche LONG distingue documents et captures MID historiques, couverture
  partielle et contexte temporel. Les résultats sont des preuves à évaluer,
  sans assimiler date de capture et date de fait ni sérialiser des champs
  textuels redondants. Les passations SHORT gardent décisions, blocages et
  prochaine action ; une ancienne synthèse ne réactive pas une tâche.

### Migration requise

La version cible est 1.9.1 pour cette transition, malgré un changement de
protocole et un prérequis de migration qui dépassent une correction sans effet
de contrat. Cette numérotation ne doit pas être comprise comme une compatibilité
transparente avec les anciens services.

Le connecteur et l'espace doivent avoir été migrés vers Hivemind avant
l'adoption de ce profil. La version 1.9.1 n'est ni une migration automatique,
ni un déploiement de service : le protocole et le prérequis de connexion
changent. Les configurations des schémas 1 à 3 restent lisibles comme alias
si elles ciblent Hivemind, sans autoriser un fallback vers Live/Graph.
`update` préserve leur contenu. Un schéma 3 sans intervalle, accepté par le
`check` de 1.9.0, est désormais refusé : ajouter sous `memory.live`
`consolidation_check_interval_hours: disabled` ou un entier positif. Les
schémas 1 et 2 sans cette clé conservent une échéance désactivée. Un contrôle
vert ne prouve ni le connecteur ni la migration effective.
L'ancienne configuration Graph n'est pas un
namespace LONG et n'est ni transférée ni supprimée implicitement. Le tag 1.9.0
reste intact. Aucun modèle de revue ni point de GO humain n'est modifié.

## [1.9.0] - 2026-10-26

Les PR [#24](https://github.com/Cloud-Temple/agentic-rules/pull/24) et
[#26](https://github.com/Cloud-Temple/agentic-rules/pull/26) sont intégrées.

### Modifié

- [#26](https://github.com/Cloud-Temple/agentic-rules/pull/26) : contrôle de la
  banque Live Memory à la reprise, aux jalons et selon une échéance configurable
  pendant les longues sessions, sous la responsabilité d'un coordinateur ou
  mainteneur annoncé. Le modèle de configuration passe au schéma 3 et propose
  un intervalle de `24` heures. Les configurations antérieures sans cette clé
  désactivent uniquement cette échéance ; les contrôles à la reprise et aux
  jalons s'appliquent. Le contrôle ne déclenche une consolidation que si elle
  est nécessaire et ne crée aucun minuteur. Le suivi des travaux asynchrones
  distingue une soumission, une disparition de la file et une réussite prouvée.
  Le contrôle shell ne valide pas le nouveau réglage ; sa lecture relève de
  l'agent. Aucun gain de latence n'est présumé.
- [#24](https://github.com/Cloud-Temple/agentic-rules/pull/24) : Claude Opus
  5.5 high et GPT 6.1 Sol high deviennent les modèles de revue pour Claude et
  Codex, en remplacement de Claude Fable 5.1 high et GPT 5.6 Astra high.
  Un pilote Sol 6.1 doit utiliser un autre fournisseur pour sa revue indépendante
  ou signaler son indisponibilité.
  Le pilote transmet explicitement le niveau `high` à l'outil et vérifie
  le réglage retourné. Cette obligation remplace la consigne précédente de ne
  pas forcer le niveau de raisonnement : c'est une évolution de comportement.
  Le relecteur doit toujours être différent du pilote.
- Le versionnement réserve les majeures aux incompatibilités réelles ; les
  évolutions compatibles, y compris les nouvelles obligations de pilotage,
  relèvent des mineures. Les consommateurs doivent relire les règles modifiées
  même lors d'une mise à jour mineure.
  Cette version remplace ainsi la convention de 1.8.0, qui imposait une majeure
  pour toute règle plus contraignante : une nouvelle obligation compatible
  relève désormais d'une mineure.

### Compatibilité

Le contrôle régulier et la transmission explicite du niveau `high` renforcent
les obligations du corpus sans supprimer de contrat d'outil, de clé de
configuration ni de chemin distribué existant : la version est mineure selon
la convention précisée dans cette version. Les dépôts consommateurs doivent
relire les règles avant leur mise à jour. Leur configuration locale est
préservée ; l'activation de l'échéance pour
les longues sessions se fait en ajoutant la nouvelle clé et en passant
`schema_version` à `3`.

## [1.8.0] - 2026-09-20

### Modifié

- `AGENTIC_RULES/REVIEWERS.md` : mise à jour des modèles de relecture indépendante :
  - Anthropic : `claude fable 5.1 high`
  - OpenAI : `gpt 5.6 astra high`
  - LLMaaS : `nemotron-3-super:120b`

## [1.7.0] - 2026-09-17

### Corrigé

- `agentic-rules.sh` : un fichier dont le nom contient un saut de ligne
  échappait au contrôle d'ajout local. Le défaut avait deux moitiés, et ne
  corriger que la première l'aurait laissé exploitable. L'énumération découpait
  sur `\n`, si bien que le seul fichier `MAIN_RULES.md<LF>PROJECT_RULES.md`
  rendait deux noms tous deux présents au corpus ; elle se termine désormais sur
  `\0`, accepté par GNU comme par BSD. Mais la comparaison passait aussi par
  `grep -x`, où un motif contenant un saut de ligne vaut plusieurs motifs
  alternatifs : elle se fait maintenant par égalité de chaînes, terme à terme.
  Le tri disparaît plutôt que d'appeler `sort -z`, absent de BSD, l'étape n'en
  dépendant pas. Le diagnostic rend les caractères de contrôle visibles, sinon
  un tel nom étalait le message sur plusieurs lignes. Signalé en #18, trouvé par
  la revue indépendante de #17.

  Gravité mesurée : ce n'est pas une maladresse possible mais un contournement
  qui demande de fabriquer le nom exprès. Il fonctionnait dans les dix dépôts
  porteurs du corpus et dans les trois PR d'installation en attente.

- `scripts/check-source.sh` portait le même défaut, en pire, et rien en aval ne
  le rattrapait : c'est lui qui décide de ce qui part en distribution. Un fichier
  nommé `.provenance<LF>project.config.yml` traversait le contrôle sans rien
  déclencher, le dépôt source restant `conforme`. Un nom finissant par `.md`
  était refusé, mais par accident, par le glob d'un autre contrôle, et le
  diagnostic nommait alors un fichier qui n'existe pas. Mêmes corrections que
  dans le script distribué, plus le remplacement de `$(ls AGENTIC_RULES/*.md)`
  par un glob, la substitution de commande découpant sur les sauts de ligne.

- Le contrôle du dépôt source n'était exercé par aucun test. Il l'est désormais
  sur une copie jetable, avec un parasite ordinaire et un parasite à nom
  fabriqué. Cette copie se construit depuis le MANIFEST, fichier par fichier :
  recopier le répertoire y faisait entrer ce qui traîne dans l'arbre de travail,
  et un `.DS_Store` posé par le Finder faisait tomber deux assertions qui ne
  parlent pas de lui. Le contrôle qui attrape une règle ajoutée sans sa ligne au
  MANIFEST devenait de ce fait inexerçable, la copie ne contenant par
  construction que des fichiers manifestés : le cas s'injecte donc après coup,
  en amputant le MANIFEST copié. Deux entrées y sont amputées tour à tour, une
  sous `AGENTIC_RULES/` pour le scénario réel d'une règle ajoutée sans sa ligne,
  une à la racine parce qu'elle seule met ce contrôle hors d'atteinte de celui
  des fichiers parasites et rend donc le refus imputable à lui seul.

## [1.6.0] - 2026-09-17

### Ajouté

- `WORKFLOW_ENGINEERING.md` : le code qui compte va dans un fichier. Une
  commande d'inspection jetable reste une commande, et une vérification
  ponctuelle aussi, mais du code qui sera rejoué ou qui modifie un état n'a rien
  à faire dans un bloc de texte passé au shell : il n'apparaît dans aucun diff,
  ne se teste pas séparément et échappe aux contrôles du tableau de risque.
  Second motif, indépendant du premier et venu d'un autre dépôt : une commande
  longue se fait tronquer, et une commande tronquée échoue à moitié ou réussit à
  moitié. Les deux règles étaient tombées en démontant les `.clinerules`, l'une
  dans `mcp-alerts` justifiée par la relecture, l'autre dans `mcp-agent`
  justifiée par la fiabilité. Signalées en #8.
- `WORKFLOW_ENGINEERING.md`, section « Réglages et publics » : une valeur qui
  gouverne un comportement en exploitation se règle, une constante qui définit un
  format reste dans le code. La frontière n'est pas « est-ce un nombre », c'est de
  savoir si deux déploiements du même service auraient besoin de valeurs
  différentes. Le point 2 du contrat de travail, lu seul, poussait à figer la
  constante puisqu'il décourage d'ajouter un paramètre sans besoin actuel. Un test
  plus lâche, « un exploitant pourrait-il vouloir autre chose », a été écarté :
  il justifierait n'importe quel paramètre et viderait le point 2. Signalée en #11.
- `WORKFLOW_ENGINEERING.md`, même section : la question de l'autre public. Une
  capacité livrée à un agent par les outils MCP s'expose aussi à une personne par
  une console ou une ligne de commande, et l'inverse. La question se pose et se
  répond ; la duplication ne s'impose pas. Sans cette question, une capacité
  n'existe que d'un côté sans que personne l'ait décidé. Signalée en #10.
- `WORKFLOW_ENGINEERING.md` : une lecture paginée n'est exploitable qu'une fois
  prouvée complète, en comparant le nombre d'éléments rendus au total annoncé.
  Le corpus disait déjà qu'une liste partielle ne prouve pas une absence ; il ne
  disait rien de la lecture tronquée dont on tire un diagnostic. Deux incidents
  sur le board de `mcp-agent`, dont un où une limite portée à 200 en masquait
  encore 41 sur 241 : une limite choisie à la main se fait rattraper par la
  croissance, c'est la comparaison qui protège. Signalée en #12.
- `WORKFLOW_ENGINEERING.md` : une vérification ne vaut que ce que son moment
  garantit. Relire juste après avoir écrit ne prouve que l'instant. Relire une
  seconde fois avant de tenir la tâche pour finie, une fois les autres mutations
  passées. La règle nomme sa limite et lui donne un remède : cette seconde lecture
  ne protège que s'il s'est passé quelque chose entre les deux, donc quand rien ne
  suit la mutation, le reste du travail passe d'abord et la relecture vient en
  dernier ; à défaut, la persistance se dit non établie. Second volet de #12,
  documenté par l'incident `mcp-agent#54` : un statut posé puis vérifié est
  retrouvé à sa valeur précédente après d'autres mutations sur le même board, sans
  qu'aucune erreur soit rendue. L'hypothèse d'une automation y a été investiguée
  et **réfutée** par la timeline de l'item, qui porte le même acteur humain que
  les écritures des agents. Ce qui est établi est donc la collision d'identité
  sous jeton partagé : l'audit ne distingue pas les écrivains et l'origine reste
  indéterminable.

### Modifié

- `MAIN_RULES.md`, contrat de travail point 2 : un réglage que l'exploitation
  devra changer est un besoin actuel, pas une abstraction. Sans cette précision,
  le point interdisait ce que la nouvelle règle exige.
- `WORKFLOW_GIT_EPIC.md` : la lecture d'état d'un Project et la lecture de
  vérification paginent toutes les deux et peuvent être tronquées de la même
  façon, auquel cas la vérification confirme la troncature. Renvoi vers la règle
  générale plutôt qu'une seconde formulation. Un board est par ailleurs écrit par
  plusieurs mains : les objets touchés se relisent une seconde fois en fin de lot,
  ou en dernier quand la mise à jour tient en une écriture.

## [1.5.0] - 2026-09-17

### Corrigé

- `agentic-rules.sh` : l'énumération du répertoire des règles n'utilise plus
  `find -printf`, une extension GNU que le `find` de BSD refuse. Sur macOS la
  substitution rendait une chaîne vide, la boucle tournait une fois sur cette
  ligne vide, et le contrôle annonçait `AJOUT LOCAL AGENTIC_RULES/` suivi d'un
  nom de fichier vide, puis `non conforme`. Un défaut d'outil se lisait comme une
  dérive du dépôt, et envoyait le contributeur chercher un fichier parasite qui
  n'existait pas. `find . -mindepth 1 | sed` donne le même résultat des deux
  côtés. Signalé en #15 depuis une session macOS.
- `agentic-rules.sh` : une énumération qui ne rend aucune ligne est désormais
  nommée `ENUMERATION VIDE`, et ne conclut plus à une dérive. Une absence de
  données n'est pas une preuve. Un dépôt réellement vidé de `AGENTIC_RULES/`
  produisait le même symptôme par un autre chemin.
- `agentic-rules.sh` : un `..` qui revient dans le dépôt n'est plus refusé comme
  s'il en sortait. Le contrôle testait le motif sur la chaîne brute, avant toute
  résolution, si bien que `DESIGN/../DESIGN/x.md` était déclaré sortant alors
  qu'il désigne un fichier interne. La branche suivante faisait déjà le travail
  correctement, en résolvant les liens et en comparant à la racine : le
  diagnostic est maintenant `HORS DEPOT`, rendu par la résolution, et il ne
  s'applique qu'aux chemins qui sortent vraiment. Signalé en #9. La règle de
  `MAIN_RULES.md` parlait déjà d'un chemin qui remonte hors de la racine, pas
  d'un chemin qui contient `..` : c'est le script qui divergeait de la règle.

### Ajouté

- Neuf assertions. Un `find` interposé qui refuse `-printf` comme celui de BSD,
  sous lequel le contrôle doit rester conforme **et** continuer à détecter un
  vrai ajout local en le nommant. Un `find` muet, sous lequel le contrôle doit
  refuser en disant `ENUMERATION VIDE` sans jamais parler de dérive. Et un `..`
  interne qui doit passer pendant qu'un `..` sortant reste refusé.
  Six de ces neuf assertions tombent contre le script d'avant correctif. Les
  trois autres ne discriminent pas seules, et le dire vaut mieux que compter
  neuf preuves : sous l'ancien code la boucle voyait toujours sa ligne vide
  fantôme, donc le contrôle refusait de toute façon, pour la mauvaise raison.
  Ce sont les assertions voisines, sur le nom du fichier et sur le libellé de
  l'échec, qui font la différence. La troisième est un contrôle de propreté qui
  n'a jamais eu vocation à discriminer.
  Une septième assertion tombe aussi, mais elle existait déjà : c'est celle du
  chemin remontant, dont l'attendu passe de `CHEMIN SORTANT` à `HORS DEPOT`.
- `scripts/test/run.sh` : l'empreinte de comparaison échoue bruyamment si sa
  moitié arborescence ne rend rien. Elle reste liée à GNU, et le harnais
  l'assume. Sous un `find` sans `-printf`, cette moitié se taisait pendant que
  les empreintes de contenu continuaient de sortir : les quatre comparaisons qui
  s'en servent ne voyaient plus ni changement de type, ni de mode, ni de
  structure, et passaient en ne comparant que le contenu. Mesuré, pas supposé.
  Le garde-fou porte sur cette moitié précise, parce qu'un contrôle global sur la
  concaténation n'aurait jamais rien détecté. Et il arrête la suite, mesuré : la
  fonction rend un code que chaque appelant vérifie. Quitter depuis la fonction
  ne servait à rien, elle n'est appelée que dans des substitutions de commande,
  et l'arrêt n'y tuait que le sous-shell pendant que la suite finissait en vert.
- `check-source.sh` portait le même `find -printf` que le script distribué. Il
  n'est pas dans la charge utile et la CI de la source tourne sur Linux, mais
  laisser le défaut dans l'outil qui valide la source pendant qu'on le corrige
  dans l'outil distribué n'avait pas de sens.

## [1.4.0] - 2026-09-17

### Modifié

- `REVIEWERS.md` : l'obligation `reasoning_effort: "none"` disparaît de la ligne
  `codex`. Elle était justifiée par un HTTP 400 dès que des function tools sont
  présents ; la mesure montre que des appels `codex exec` en `medium` et en
  `xhigh`, serveurs MCP chargés, passent sans erreur. La contrainte valait peut-
  être pour l'API directe, pas pour la CLI, qui est la façon dont le corpus fait
  réellement relire.
  Seule la CLI a été mesurée ; aucun autre chemin d'invocation n'est décrit par le
  corpus, et aucune contrainte n'est réintroduite sur la foi d'une supposition.
- `REVIEWERS.md` : le tableau annonçait ne déclarer aucun niveau de raisonnement
  alors que la colonne de `codex` en imposait un. La contradiction est levée par
  le retrait de ce niveau, sans ajout de phrase.
- `REVIEWERS.md` : la colonne « Contrainte d'invocation » de `codex` porte
  désormais une contrainte réelle et propre à ce fournisseur, ses outils MCP
  absents de la liste visible.

### Ajouté

- `REVIEWERS.md` : ne pas forcer le niveau de raisonnement du relecteur. Un
  niveau bas rend des verdicts sans que les règles du dépôt aient été ouvertes,
  et parfois un blocage annoncé sans qu'un appel ait été tenté, indiscernable
  d'un vrai blocage. Une contrainte technique réelle se nomme avec son périmètre
  au lieu d'être généralisée.
- `REVIEWERS.md` : les outils MCP de `codex` sont différés. Ils n'apparaissent
  pas dans la liste que le modèle introspecte et restent appelables par leur nom.
  Mesure du 17 septembre 2026, au niveau de raisonnement par défaut, sur le poste
  qui porte deux serveurs mémoire : vingt-deux outils visibles, aucun de l'un ou
  l'autre serveur, et l'appel nommé de `system_whoami` aboutit et rend la réponse
  complète. Ce compte dépend de la configuration du poste, il reste ici et ne
  figure pas dans la règle.
  Un relecteur qui se fie à sa liste conclut qu'il n'a pas de mémoire, et le
  prérequis bloquant de `MAIN_RULES.md` arrête la revue avant qu'elle commence.
  Ce que l'on fournit au relecteur doit le dire, et lui laisser la vérification
  de son propre accès plutôt que de l'en dispenser.
- `REVIEWERS.md` : nommer le serveur mémoire et l'espace parmi les éléments de
  contexte fournis au relecteur quand plusieurs serveurs exposent des outils
  homonymes. Le relecteur travaille en session non interactive et ne peut pas
  exécuter la branche de « Trouver l'espace du projet » qui demande à
  l'utilisateur de choisir ; lever l'ambiguïté en amont l'en dispense.
- `MAIN_RULES.md` : le prérequis mémoire nomme son unique exception. La session
  de revue indépendante travaille en lecture seule, établit son accès en lecture
  et rien d'autre ; la moitié écriture lui est inapplicable, et ce qu'elle ne
  peut pas établir, elle ne l'affirme pas. Le corpus la définissait en lecture
  seule tout en lui opposant un prérequis exigeant lecture et écriture, sans
  jamais dire comment elle s'en acquitte.
- `PROJECT_RULES.md` : l'étape 1 du démarrage renvoie à cette exception.
- `MAIN_RULES.md` : aucun remède du prérequis qui suppose une écriture n'est
  applicable à la session de revue, où qu'il soit décrit. Devant un blocage
  mémoire, quelle qu'en soit la cause, elle le signale et s'arrête sans rendre de
  verdict. Sans cette généralité, chaque section prescrivant un remède laissait la
  revue sans issue, et il fallait les rattraper une par une.
- `PROJECT_RULES.md` : « Espace mémoire absent » et « Mémoire absente ou en
  panne » portent cette conduite à l'endroit où elles prescrivent leurs remèdes.
  La première n'offrait que `space_create`, une écriture interdite au relecteur,
  tout en refusant l'arrêt puisque ce cas n'est pas une panne. La seconde, qui
  définit la portée d'un blocage mémoire, prescrit la vérification d'une écriture
  et renvoie à cette même création : une exclusion locale ne la fermait pas.
- `REVIEWERS.md` : ce que fait le relecteur si l'ambiguïté entre deux espaces
  homonymes l'atteint malgré la précision demandée en amont. Il n'attend pas une
  réponse qu'une invocation bornée ne recevra jamais : c'est un blocage mémoire.
  La conduite se déduisait jusqu'ici de trois textes enchaînés.
- `REVIEWERS.md` : le relecteur établit sa lecture en lisant réellement l'espace,
  et n'affirme pas la moitié écriture. Une version intermédiaire de cette PR la
  faisait tenir à un droit déclaré par le serveur ; la revue a vérifié le schéma
  réel de l'appel d'identité et montré que la donnée ne le soutient pas, les
  permissions étant portées par le jeton et les espaces listés à plat, sans être
  croisés. Le fichier le dit désormais, pour éviter que l'inférence soit refaite.
  L'issue #2 affirmait par ailleurs une vérification « en lecture et en écriture »
  alors que les trois appels qu'elle donnait ne lisent que.

## [1.3.0] - 2026-09-16

### Modifié

- `PROJECT_RULES.md` : nouvelle section « Trouver l'espace du projet ».
  L'espace est cherché sur tous les serveurs Live Memory de la session, pas
  seulement sur celui que `memory.live.server` déclare. Trouvé sur plusieurs,
  l'utilisateur choisit ; sur un seul, l'agent le retient sans demander ; sur
  aucun, la création bornée existante s'applique. Le serveur retenu devient le
  serveur effectif que cible toute la session, et l'agent corrige
  `memory.live.server` s'il diffère.
- `PROJECT_RULES.md` : les renvois au serveur déclaré visent désormais le serveur
  effectif, dans la table des espaces, le ciblage des appels, l'étape 1 du
  démarrage et la section « Mémoire absente ou en panne ».
- `MAIN_RULES.md` : la section d'autonomie distingue autoriser une action et
  désigner son objet. Le merge reste le seul point d'autorisation humaine. Le
  choix entre deux espaces homonymes est une désignation, nommée comme seule
  exception au principe « continuer le travail indépendant de la réponse »,
  parce qu'aucun travail n'est indépendant de la mémoire qui sera chargée.
- `PROJECT_RULES.md` : un refus d'accès rencontré pendant la recherche n'est pas
  une absence. Tant qu'il n'est pas élucidé, ne rien créer. Sans cette clause,
  un serveur qui refuse au lieu de répondre « absent » ramenait le doublon vide.
- `PROJECT_RULES.md` : un identifiant trouvé sur un seul serveur mais dont la
  description ou le propriétaire désigne un autre projet est une collision, pas
  l'espace cherché. L'agent arrête, avec la portée d'un blocage mémoire mais sans
  son remède : ne rien créer, ne pas relancer la recherche, ne pas demander
  l'ouverture d'un accès à l'espace d'un tiers. Seule une personne peut corriger
  `memory.live.space_id`. Quand description et propriétaire sont tous deux vides,
  l'espace est retenu, mais l'agent dit qu'il n'a rien pu lire plutôt que de
  laisser croire à une vérification concluante.
- `MAIN_RULES.md` : la collision d'identifiant rejoint les causes d'arrêt
  obligatoire du prérequis mémoire, qui se lisaient comme une liste fermée. Le
  paragraphe de remède qui suit dit maintenant qu'il ne vaut que pour les trois
  premières : une collision n'a ni accès à rétablir ni configuration à réparer
  dans la session, et l'agent ne modifie pas `memory.live.space_id` de lui-même.
- `PROJECT_RULES.md` : la correction de `memory.live.server` désigne où vivent les
  données persistées du projet. Elle relève de la dernière ligne du tableau de
  risque de `WORKFLOW_ENGINEERING.md` et passe par une PR dédiée, jamais par un
  commit direct ni mêlée à la branche d'une autre tâche.
- `project.config.example.yml` : le commentaire de `memory.live.server` dit ce
  que la clé désigne réellement, la cible de création et non le seul serveur
  consulté.

### Pourquoi

Un dépôt peut déclarer un espace qui vit sur l'autre serveur. La règle
précédente interdisait de regarder ailleurs, puis prescrivait la création : elle
produisait un doublon vide pendant que la mémoire réelle restait sur le serveur
non consulté, sans qu'aucune erreur ne le signale. Le cas est réel dans la
flotte.

## [1.2.0] - 2026-09-16

### Ajouté

- `project.config.yml` : clé `project.instructions_file`. Elle désigne un
  document du dépôt que l'agent lit au démarrage, après `PROJECT_RULES.md`.
  Un dépôt peut enfin porter du savoir qui ne vaut que pour lui sans sortir du
  corpus, et sans qu'une mise à jour l'écrase.
- `MAIN_RULES.md` : une ligne d'index pour ce document, et une section qui borne
  ce qu'il a le droit de contenir.
- `agentic-rules.sh` : le contrôle de conformité échoue si ce champ porte un
  chemin absolu, un chemin qui remonte hors du dépôt, ou un chemin vers un
  fichier qui n'existe pas.

### Modifié

- Le schéma de configuration passe en version 2, et `MAIN_RULES.md` dit
  enfin à quoi sert ce numéro. Un champ que la génération déclarée connaissait
  mais qui a disparu du fichier reste un champ non traité, donc bloquant. Un
  champ introduit plus tard est simplement absent et vaut `disabled`. Les huit
  dépôts déjà installés restent donc conformes sans être touchés.
- `config_value` lit une clé par son chemin complet, `project.instructions_file`
  et non `instructions_file`. Le schéma réutilise `server` sous `memory.live` et
  sous `memory.graph` : une lecture par nom terminal rendait la valeur de la
  mauvaise section, en silence.

### Pourquoi un pointeur plutôt qu'un fichier réservé

Un fichier réservé dans `AGENTIC_RULES/` aurait demandé une seconde exception
dans le répertoire dont la promesse est d'être identique partout, et obligé
chaque dépôt à déplacer son savoir. Le pointeur réutilise le seul canal de
variation existant et laisse chaque document là où le projet le range.

### Confinement

Le chemin désigne un fichier du dépôt. Un chemin absolu, une remontée hors de la
racine, ou un lien symbolique dont la cible sort du dépôt sont refusés. Cette
règle vaut des deux côtés : le contrôle de conformité la vérifie, et
`MAIN_RULES.md` la donne à l'agent, qui n'exécute jamais ce contrôle. Un
pointeur non vérifiable ne s'ouvre pas.

Le détail des quatre passes de revue qui ont mené à cette forme est dans la
PR #7, pas ici.

## [1.1.0] - 2026-09-16

### Ajouté

- `PROJECT_RULES.md` : section « Espace mémoire absent ». Un dépôt qu'on vient
  de mettre en conformité déclare un `space_id` qui n'existe pas encore. Les
  règles n'avaient pas ce cas et le traitaient comme une panne, donc un arrêt
  du travail, alors qu'il suffisait de créer l'espace. L'agent tente désormais
  `space_create` une fois, avec l'identifiant exact de la configuration.

### Modifié

- `PROJECT_RULES.md` : « Mémoire absente ou en panne » interdisait toute
  recréation après un refus d'accès. Cette interdiction visait le contournement
  d'un refus, mais elle bloquait aussi le premier démarrage légitime. Elle
  autorise maintenant la tentative unique décrite dans la nouvelle section, et
  continue d'interdire le changement d'espace, l'élargissement des droits et
  les réessais en boucle.

### Pourquoi la création est sûre

Le serveur rend le même refus d'accès pour un espace absent et pour un espace
existant hors des droits du jeton. La lecture seule ne tranche pas, alors que
`space_create` sur un espace existant rend `already_exists` sans rien écraser :
la tentative sert de test autant que de remède.

Le statut seul ne conclut pas. Sur un espace existant, le serveur répare l'accès
du jeton qui l'a créé et l'annonce dans `creator_access_repair`, donc un
`already_exists` peut être un démarrage normal. Une création peut à l'inverse
porter `creator_access_pending` quand le droit n'a pas pu être écrit, et le
serveur demande alors de rejouer le même appel. La règle impose de lire ces
champs et borne l'ensemble à deux appels. Une réponse inclassable conduit à
l'arrêt, et c'est la lecture suivie de la note de cadrage qui prouve l'accès.

Les `rules` restent vides pour que le serveur applique sa structure par défaut :
elles sont immuables après création. Un serveur sans modèle par défaut refuse
l'appel, ce qui signale un défaut de configuration, pas un espace manquant.

## [1.0.0] - 2026-09-15

Première version du corpus dans son dépôt dédié.

### Filiation

Le corpus vivait auparavant dans `Cloud-Temple/starter-kit`, sous
`boilerplate/AGENTIC_RULES/`, jusqu'à la version `v2.0.4` du starter-kit. Il
n'y était pas distribué : les dépôts créés depuis le boilerplate ne recevaient
pas les règles, le répertoire d'installation étant ignoré par Git. Ce dépôt
existe pour que la source soit unique, versionnée pour elle-même et réellement
distribuée. La numérotation repart à `1.0.0` ; l'historique antérieur reste
lisible dans le starter-kit.

### Ajouté

- Les cinq fichiers de règles transposés depuis le starter-kit `v2.0.4`.
- `AGENTIC_RULES/REVIEWERS.md`, un modèle de relecture par fournisseur.
  Anthropic `claude-sonnet-5`, OpenAI `gpt-5.6-terra`, LLMaaS `qwen3.8:27b`.
  Aucun niveau de raisonnement ni tier, pour que la revue soit reproductible.
- `AGENTIC_RULES/project.config.example.yml`, seul fichier variable d'un dépôt
  à l'autre, avec ses trois états, valeur, `disabled` et `TO_FILL`.
- Les fichiers d'amorçage `AGENTS.md`, `CLAUDE.md` et `QWEN.md`, distribués
  avec le corpus pour qu'un dépôt soit couvert quel que soit l'outil agentique.
- `AGENTIC_RULES/agentic-rules.sh`, installation, mise à jour et contrôle de
  conformité par empreinte, vendoré avec le corpus pour que le contrôle se fasse
  sans accès sortant. `AGENTIC_RULES/.provenance` nomme le tag, le commit et le
  hachage de chaque fichier distribué. L'installation prépare tout dans un
  répertoire d'attente avant bascule et refuse d'écraser un fichier existant.
- `AGENTIC_RULES/MANIFEST`, la liste de la charge utile, distribuée avec elle.
- `scripts/test/run.sh`, cinquante-quatre assertions hors réseau sur le script,
  dont le retour arrière d'une bascule échouée, le refus d'un MANIFEST portant
  un chemin remontant, et la falsification cohérente que seul `--remote` voit.
- `scripts/check-source.sh`, qui refuse un fichier de règles absent du MANIFEST
  ou un fichier parasite dans `AGENTIC_RULES/`.
- `templates/workflows/agentic-conformity.yml`, le job de CI à copier dans
  chaque dépôt consommateur.

### Modifié depuis le starter-kit v2.0.4

- La langue n'est plus imposée au français. L'agent écrit dans la langue
  publique déclarée par le projet, ou à défaut dans celle de l'utilisateur.
  `MAIN_RULES.md` et `WORKFLOW_GIT.md` disaient l'inverse l'un de l'autre.
- Les identifiants mémoire ne sont plus des marqueurs à remplacer dans le texte
  des règles. Ils sont lus dans la configuration du projet, ce qui rend le
  corpus identique partout.
- Graph Memory ne se retire plus en supprimant sa section des règles. Il se
  désactive par configuration, pour la même raison.
- La revue indépendante renvoie à `REVIEWERS.md` au lieu de laisser le choix
  du modèle implicite.
