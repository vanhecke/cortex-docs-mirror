# rules.db

`data/rules.db` is a read-only SQLite database of built-in analytics, AppSec
and posture rules. Open it with `bin/cortex-rules` or `sqlite3`.

## Schema

```sql
CREATE TABLE texts (id INTEGER PRIMARY KEY, body TEXT NOT NULL UNIQUE);
CREATE TABLE rules (
  id TEXT PRIMARY KEY,
  parent_id TEXT REFERENCES rules(id),
  kind TEXT NOT NULL,
  type TEXT,
  name TEXT NOT NULL,
  severity TEXT NOT NULL,
  description TEXT,
  goal_id INTEGER REFERENCES texts(id),
  response_id INTEGER REFERENCES texts(id),
  card TEXT NOT NULL,
  extra TEXT NOT NULL
);
CREATE TABLE rule_techniques (rule_id TEXT, technique_id TEXT, name TEXT);
CREATE TABLE rule_tactics (rule_id TEXT, tactic_id TEXT, name TEXT);
CREATE TABLE rule_data (rule_id TEXT, source TEXT);
CREATE TABLE mitre (id TEXT PRIMARY KEY, constant TEXT, description TEXT);
CREATE VIRTUAL TABLE rules_fts USING fts5(
  name, description, techniques, data, tokenize = 'porter unicode61');
CREATE VIEW rules_full AS
  SELECT rules.*, goal.body AS goal, response.body AS response
  FROM rules
  LEFT JOIN texts AS goal ON goal.id = rules.goal_id
  LEFT JOIN texts AS response ON response.id = rules.response_id;
```

Rule ids are `analytics/<name>`, `appsec/<name>` or `posture/<name>`.
Variations add `#1`, `#2`, and point at the parent card. Goals and responses
live once in `texts`. `extra` is JSON of every source field not stored
elsewhere. `rules_fts` does not index goals or responses.

## Example queries

```sh
bin/cortex-rules search "rare domain" --kind analytics
bin/cortex-rules search --technique T1558 --data okta
bin/cortex-rules show analytics/abnormal-communication-to-a-rare-domain
bin/cortex-rules sql "SELECT kind, COUNT(*) FROM rules GROUP BY kind"
```

```sql
SELECT id, severity, card FROM rules_full
WHERE kind = 'analytics' AND severity = 'High'
ORDER BY id;

SELECT r.id, t.technique_id, t.name
FROM rules r
JOIN rule_techniques t ON t.rule_id = r.id
WHERE t.technique_id LIKE 'T1059%';
```
