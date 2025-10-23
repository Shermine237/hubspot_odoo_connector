# Migration d'Odoo 17 vers Odoo 19 - HubSpot Odoo Connector

## Résumé des changements

Ce document liste tous les changements effectués pour migrer le module `hubspot_odoo_connector` d'Odoo 17 vers Odoo 19.

## Changements effectués

### 1. Fichier Manifest (`__manifest__.py`)
- ✅ Version mise à jour de `17.0.1.0.0` à `19.0.1.0.1`

### 2. Fichiers de sécurité (`security/hubspot_odoo_connector_groups.xml`)
- ✅ **Supprimé** : Le champ `category_id` dans `res.groups` (n'existe plus dans Odoo 19)
- ✅ **Supprimé** : La définition de `ir.module.category` (plus nécessaire)
- Le groupe `group_hubspot_manager` fonctionne maintenant sans catégorie explicite

### 3. Fichiers de vues - Changement `tree` → `list`

#### a) Types de vues XML
**Fichier** : `views/hubspot_sync_history_views.xml`
- ✅ Changé `<tree>` → `<list>` 
- ✅ Changé l'ID de la vue de `hubspot_sync_history_view_tree` → `hubspot_sync_history_view_list`
- ✅ Changé le nom de la vue de `hubspot.sync.history.view.tree` → `hubspot.sync.history.view.list`

#### b) Modes de vue dans les actions (`view_mode`)
Les changements suivants ont été effectués dans `view_mode` pour remplacer `tree` par `list` :

**Fichier** : `views/hubspot_connector_views.xml`
- ✅ `view_mode="tree,form"` → `view_mode="list,form"`

**Fichier** : `views/hubspot_sync_history_views.xml`
- ✅ `view_mode="tree,form"` → `view_mode="list,form"`

**Fichier** : `views/crm_lead_views.xml`
- ✅ `view_mode="kanban,tree,graph,pivot,form,calendar,activity"` → `view_mode="kanban,list,graph,pivot,form,calendar,activity"` (2 occurrences)

**Fichier** : `views/res_partner_views.xml`
- ✅ `view_mode="kanban,tree,form,activity"` → `view_mode="kanban,list,form,activity"` (2 occurrences)

**Fichier** : `views/res_company_views.xml`
- ✅ `view_mode="tree,form"` → `view_mode="list,form"` (2 occurrences)

### 4. Syntaxe des attributs `invisible`

**Fichier** : `views/hubspot_connector_views.xml`

Les expressions booléennes dans les attributs `invisible` ont été mises à jour pour suivre la nouvelle syntaxe d'Odoo 19 :

- ✅ `invisible="field == True"` → `invisible="field"`
- ✅ `invisible="field == False"` → `invisible="not field"`
- ✅ `invisible="field != True"` → `invisible="not field"`

**Exemples de changements** :
- `invisible="connection==True"` → `invisible="connection"`
- `invisible="connection==False"` → `invisible="not connection"`
- `invisible="export_contacts == False"` → `invisible="not export_contacts"`
- `invisible="export_contacts != True and import_contacts != True and ..."` → `invisible="not export_contacts and not import_contacts and ..."`

**Total** : 18 occurrences d'attributs `invisible` mises à jour

## Types de vues valides dans Odoo 19

Les types de vues acceptés dans Odoo 19 sont :
- `list` (anciennement `tree`)
- `form`
- `graph`
- `pivot`
- `calendar`
- `kanban`
- `search`
- `qweb`
- `hierarchy`
- `activity`

## Fichiers modifiés

1. `security/hubspot_odoo_connector_groups.xml`
2. `views/hubspot_sync_history_views.xml`
3. `views/hubspot_connector_views.xml`
4. `views/crm_lead_views.xml`
5. `views/res_partner_views.xml`
6. `views/res_company_views.xml`

## Fichiers non modifiés (compatibles avec Odoo 19)

Les fichiers Python suivants n'ont pas nécessité de modifications :
- `models/hubspot_connector.py`
- `models/hubspot_sync_history.py`
- `models/res_partner.py`
- `models/res_company.py`
- `models/crm_lead.py`
- `security/ir.model.access.csv`

## Installation

Après ces modifications, le module peut être installé sur Odoo 19 avec les commandes suivantes :

1. Redémarrer le serveur Odoo 19
2. Mettre à jour la liste des modules
3. Installer le module `hubspot_odoo_connector`

## Notes importantes

- Le module nécessite la bibliothèque Python `hubspot-api-client`. Assurez-vous qu'elle est installée dans votre environnement Odoo 19.
- Les dépendances du module (`crm`, `project`) sont toujours valides dans Odoo 19.
- Aucun changement de logique métier n'a été effectué, seules les mises à jour de compatibilité ont été appliquées.

## Références

- [Guide de migration Odoo 19](https://www.odoo.com/documentation/19.0/)
- Documentation officielle sur les changements de vue dans Odoo 19
