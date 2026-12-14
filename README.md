# lcrs.fr for Claude

Short links from your conversations with Claude. This plugin connects Claude Code to
[lcrs.fr](https://lcrs.fr), a French short-link service, and adds four skills for the jobs people
ask for most: campaign links with UTM parameters, click statistics, destination health checks and
QR codes.

[Version française plus bas](#lcrsfr-pour-claude).

## What you get

- The lcrs.fr MCP server (`https://lcrs.fr/mcp`), with 17 tools: create one link or up to 100 in a
  batch, search, read, update and delete links, read click statistics, get QR codes, list domains
  and tags, manage scheduled email reports and request a link export.
- Four skills that tell Claude how to use those tools well:
  - `campaign-links`: one link per channel, consistent UTM parameters and tags, no duplicates when
    the request is repeated;
  - `link-performance`: clicks over a period, top countries, referrers and devices, comparison
    between links or tags;
  - `link-health`: links whose destination is down, links under review or still being checked;
  - `qr-codes`: QR codes in PNG or SVG, with the brand style when the plan allows it.

## Install

In Claude Code, run:

```
/plugin install lcrs --marketplace lcrs-fr/claude-plugin-lcrs
```

On Claude Code versions before 2.1.275, add the marketplace first, then install the plugin:

```
/plugin marketplace add lcrs-fr/claude-plugin-lcrs
/plugin install lcrs@lcrs
```

The first call to a tool opens the lcrs.fr sign-in page. You choose one workspace and the access
scope (read only, or read and write); nothing else is shared. You need an lcrs.fr account; the
Free plan works, with lifetime click totals instead of detailed statistics.

On claude.ai, add the connector from the Claude directory instead: the skills are not needed there.

## Data sent to lcrs.fr

The tools send what Claude passes to them: destination URLs, slugs, titles, tags, UTM values,
report names and recipient email addresses. lcrs.fr returns the workspace's link data: short URLs,
destinations, tags, statuses and click counts, never visitor-level data. The plugin contains no
script and no hook; it does not read your files.

Connections are revoked from the Integrations page of the lcrs.fr dashboard. Details: the
[privacy policy](https://lcrs.fr/confidentialite) (section on Claude) and the
[connector page](https://lcrs.fr/integrations/claude).

## License

MIT, see [LICENSE](LICENSE).

---

# lcrs.fr pour Claude

Des liens courts depuis vos conversations avec Claude. Ce plugin relie Claude Code à
[lcrs.fr](https://lcrs.fr), service français de liens courts, et ajoute quatre skills pour les
demandes les plus courantes : liens de campagne avec paramètres UTM, statistiques de clics, état
des destinations et QR codes.

## Contenu

- Le serveur MCP de lcrs.fr (`https://lcrs.fr/mcp`) et ses 17 outils : créer un lien ou jusqu'à
  100 d'un coup, rechercher, lire, modifier et supprimer des liens, lire les statistiques, obtenir
  des QR codes, lister les domaines et les tags, gérer les rapports programmés par e-mail et
  demander un export des liens.
- Quatre skills qui indiquent à Claude comment se servir de ces outils :
  - `campaign-links` : un lien par canal, des UTM et des tags cohérents, aucun doublon quand la
    demande est répétée ;
  - `link-performance` : clics sur une période, principaux pays, provenances et appareils,
    comparaison entre liens ou tags ;
  - `link-health` : liens dont la destination ne répond plus, liens en examen ou en vérification ;
  - `qr-codes` : QR codes en PNG ou en SVG, au style de la marque si l'offre le permet.

## Installation

Dans Claude Code, lancez :

```
/plugin install lcrs --marketplace lcrs-fr/claude-plugin-lcrs
```

Avant la version 2.1.275 de Claude Code, ajoutez d'abord la marketplace, puis installez le plugin :

```
/plugin marketplace add lcrs-fr/claude-plugin-lcrs
/plugin install lcrs@lcrs
```

Le premier appel d'un outil ouvre la page de connexion de lcrs.fr. Vous choisissez un workspace et
la portée (lecture seule, ou lecture et écriture) ; rien d'autre n'est partagé. Il faut un compte
lcrs.fr ; l'offre Free suffit, avec le total des clics de chaque lien au lieu des statistiques
détaillées.

Sur claude.ai, ajoutez plutôt le connecteur depuis le répertoire de Claude : les skills n'y sont
pas nécessaires.

## Données envoyées à lcrs.fr

Les outils envoient ce que Claude leur transmet : adresses de destination, fins de lien, titres,
tags, valeurs UTM, noms des rapports et adresses e-mail de leurs destinataires. lcrs.fr renvoie
les données des liens du workspace : liens courts, destinations, tags, états et nombres de clics,
jamais de donnée sur les visiteurs. Le plugin ne contient ni script ni hook et ne lit pas vos
fichiers.

Une connexion se révoque depuis la page Intégrations du tableau de bord de lcrs.fr. Pour le
détail : la [politique de confidentialité](https://lcrs.fr/confidentialite) (section Claude) et la
[page du connecteur](https://lcrs.fr/integrations/claude).

## Licence

MIT, voir [LICENSE](LICENSE).
