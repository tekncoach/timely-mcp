# Timely API MCP Server (Fork sans Nango)

MCP server pour l'API Timely avec authentification directe par Bearer token.

**Fork de** : [ampcome-mcps/timely-mcp](https://github.com/ampcome-mcps/timely-mcp)
**Modification** : Suppression de Nango, utilisation directe de `TIMELY_ACCESS_TOKEN`

## Installation

```bash
cd ~/mcp-servers/forks/timely-mcp
pip install requests pydantic mcp python-dotenv
```

## Configuration

### 1. Obtenir un token OAuth Timely

1. Aller sur `https://app.timelyapp.com/<account_id>/oauth_applications`
2. Créer une application OAuth
3. Récupérer `client_id` et `client_secret`
4. Effectuer le flow OAuth pour obtenir un `access_token`

### 2. Configurer l'environnement

```bash
export TIMELY_ACCESS_TOKEN="votre_access_token"
```

Ou créer un fichier `.env` :
```
TIMELY_ACCESS_TOKEN=votre_access_token
```

### 3. Ajouter à Claude Code

Dans `.mcp.json` :
```json
{
  "mcpServers": {
    "timely": {
      "command": "python",
      "args": ["/Users/pierre/mcp-servers/forks/timely-mcp/main.py"],
      "env": {
        "TIMELY_ACCESS_TOKEN": "votre_access_token"
      }
    }
  }
}
```

## Tools disponibles

### Accounts
- `list_accounts()` - Lister tous les comptes

### Users
- `list_users(account_id)` - Lister les utilisateurs
- `get_user(account_id, user_id)` - Détails d'un utilisateur
- `get_current_user(account_id)` - Utilisateur actuel

### Clients
- `list_clients(account_id)` - Lister les clients
- `create_client(account_id, name, active)` - Créer un client
- `update_client(account_id, client_id, ...)` - Modifier
- `delete_client(account_id, client_id)` - Supprimer

### Projects
- `list_projects(account_id)` - Lister les projets
- `create_project(account_id, name, description, client_id)` - Créer
- `update_project(account_id, project_id, ...)` - Modifier
- `delete_project(account_id, project_id)` - Supprimer

### Time Tracking (Events)
- `list_events(account_id, since, upto, user_id, project_id)` - Lister les entrées
- `get_event(account_id, event_id)` - Détails d'une entrée
- `create_event(account_id, day, from_time, to_time, note, project_id)` - Logger du temps
- `update_event(account_id, event_id, ...)` - Modifier
- `delete_event(account_id, event_id)` - Supprimer
- `start_timer(account_id, event_id)` - Démarrer timer
- `stop_timer(account_id, event_id)` - Arrêter timer

### Teams
- `list_teams(account_id)` - Lister les équipes
- `create_team(account_id, name)` - Créer

### Labels
- `list_labels(account_id)` - Lister les labels
- `create_label(account_id, name, color)` - Créer

### Reports
- `get_reports(account_id, start_date, end_date, user_ids, project_ids)` - Générer rapports

## API Timely

Documentation : https://dev.timelyapp.com/
