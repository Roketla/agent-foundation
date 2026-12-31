# 0007 — Claude segueix l'última versió amb àlies

- Estat: proposat; s'accepta en fusionar la PR
- Data: 2026-12-31
- Substitueix: les versions fixes de Claude de 0005; la resta de 0005 es manté
- Abast: selecció de models quan el motor és Claude Code

## Context

La política fixava Haiku, Sonnet i Opus 5.5. Amb la sortida de la 5.6, els projectes
continuaven amb el model anterior fins que algú editava i regenerava la configuració.

## Decisió

`policy.claude` usa els àlies `haiku`, `sonnet` i `opus`. Claude Code els resol a
l'última versió disponible. El router tradueix els IDs complets de l'inventari a
l'àlies de la família. Codex i Cursor conserven els seus IDs.

## Conseqüències i verificació

Un model nou s'aplica sense revisió prèvia: el comportament o el cost poden canviar
sense cap commit. Si un projecte necessita estabilitat, fixa la versió amb les
variables `ANTHROPIC_DEFAULT_*_MODEL`. Els tests comproven que la política no fixa
versions i que el router accepta IDs de versions diferents.
Font: [configuració de models](https://code.claude.com/docs/en/model-config).
