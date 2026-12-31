# 0007 — Els models segueixen l'última versió de cada família

- Estat: proposat; s'accepta en fusionar la PR
- Data: 2026-12-31
- Substitueix: les versions fixes de Claude de 0005; la resta de 0005 es manté
- Abast: selecció de models a Claude Code, Codex i Cursor

## Context

La política fixava versions concretes i es quedava enrere: Claude 5.5 quan ja hi havia
la 5.6, i Codex amb Luna i Terra 5.6, que el catàleg oficial ja marca com a antics.

## Decisió

`policy.claude` usa els àlies `haiku`, `sonnet` i `opus`. Claude Code els resol a
l'última versió disponible. El router tradueix els IDs complets de l'inventari a
l'àlies de la família.

Codex no té cap àlies d'última versió documentat. `CODEX_CAPACITY` classifica famílies
(Luna, Terra, Sol, Astra) i `update-codex` puja cada nivell a la versió més nova del
catàleg oficial, sense canviar de família ni baixar de versió. Cal executar-lo.

Cursor tampoc té àlies. Deep ja usa Grok 4.7, el més nou. Light i standard es queden
a 4.6: usuaris de Cursor han descrit subagents amb 4.7 rebutjats o executats amb un
altre model, i no consta que estigui resolt. Es revisa a mà amb l'inventari de Cursor.

## Conseqüències i verificació

A Claude, un model nou s'aplica sense revisió prèvia: el comportament o el cost poden canviar
sense cap commit. Si un projecte necessita estabilitat, fixa la versió amb les
variables `ANTHROPIC_DEFAULT_*_MODEL`. Els tests comproven que la política no fixa
versions i que el router accepta IDs de versions diferents.
Fonts: [models de Claude Code](https://code.claude.com/docs/en/model-config),
[models de Codex](https://learn.chatgpt.com/docs/models),
[incidència de Cursor](https://forum.cursor.com/t/subagents-set-to-grok-4-7-silently-fall-back-to-auto-composer-grok-4-6-works/172728).
