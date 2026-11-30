# Web Accessibility Audit

An audit of web content, run on 2026-11-29. Read the executive summary for the verdict, the priorities section for what to do first, and the findings tables for detail.

## Metadata

What was audited, with what, and under which settings.

| Field | Value |
|---|---|
| Date | 2026-11-29 |
| Scope | 3 items |
| Skills run | contrast-master, keyboard-navigator, performance-accessibility |
| Tooling | node v24.9.0, a11y-mcp-server 7.1.0 |
| Scan configuration | defaults, no config file found |
| Checks counted | 15 |

Audited:

- `D:/simulator-gh300/src/core/model.js`
- `D:/simulator-gh300/src/styles.css`
- `D:/simulator-gh300/src/ui/app.js`

## Executive summary

Pass. No critical or serious findings.

The headline numbers for this run.

| Measure | Value |
|---|---|
| Score | 100 out of 100 |
| Grade | A |
| Findings | 0 |
| Blocking (critical plus serious) | 0 |
| Verdict | Pass |

## Severity breakdown

Counts by severity, highest impact first.

| Severity | Count | What it means |
|---|---:|---|
| critical | 0 | Blocks a person from completing the task |
| serious | 0 | Major barrier with a difficult workaround |
| moderate | 0 | Real friction, workaround exists |
| minor | 0 | Noticeable but rarely blocking |

## Findings

No findings. Every check listed under "What passed" ran and came back clean.

## Remediation priorities

Nothing to remediate.

## Delta tracking

Movement since the previous report.

| Change | Count |
|---|---:|
| Fixed | 0 |
| New | 0 |
| Persistent | 0 |
| Regressed | 0 |

Score moved from 100 to 100.

## What passed

15 checks ran and found nothing.

- Alto contraste: seleção, ações e switch preservam indicadores distinguíveis.
- Contêineres de questão, estudo de caso, revisão, layout móvel e tabelas entram na ordem de foco somente quando têm overflow.
- Dialogues curtos: foco inicial seguro, contenção de Tab e restauração de foco.
- Diálogos longos: painel rolável recebe foco e responde a PageDown.
- Estatísticas de bancos aleatórios permanecem sem cache entre execuções.
- Forced colors: switch, donut, pills, barras e ação primária usam cores do sistema.
- Histórico e tentativas ativas são lidos uma vez por banco em cada render da home.
- Home guiada: caminho de preferências e próximo passo acessíveis por teclado.
- Metadados de bancos fixos e total de questões são calculados uma vez por sessão.
- Mudança de tela e descarte: foco segue para a nova tela ou cartão correspondente.
- Pausa: Tab permanece no diálogo e Escape encerra a pausa com foco na questão.
- Render instrumentado: chamadas de bankStats 30 para 3, buildSections 45 para 3, bankItems 54 para 15, history 31 para 16 e active 30 para 15.
- Status e barras de prontidão usam texto legível e trilhas contrastantes.
- Tema claro: ações principais, seleção de idioma e switches conferidos.
- Tema escuro: ações primárias usam fundo com contraste suficiente para texto branco.

## Next steps

1. Keep the current checks in continuous integration so this does not regress.
2. Re-audit when the interface changes materially, or quarterly.
3. Confirm the automated result with a manual screen reader and keyboard pass.

Automated checks find a minority of accessibility barriers. A passing score is a floor, not a guarantee.

## Findings data

The merged findings, embedded so the next run can compute a delta without parsing this document.

```json a11y-findings
{
  "skills": [
    "contrast-master",
    "keyboard-navigator",
    "performance-accessibility"
  ],
  "scope": [
    "D:/simulator-gh300/src/core/model.js",
    "D:/simulator-gh300/src/styles.css",
    "D:/simulator-gh300/src/ui/app.js"
  ],
  "findings": [],
  "passed": [
    "Alto contraste: seleção, ações e switch preservam indicadores distinguíveis.",
    "Contêineres de questão, estudo de caso, revisão, layout móvel e tabelas entram na ordem de foco somente quando têm overflow.",
    "Dialogues curtos: foco inicial seguro, contenção de Tab e restauração de foco.",
    "Diálogos longos: painel rolável recebe foco e responde a PageDown.",
    "Estatísticas de bancos aleatórios permanecem sem cache entre execuções.",
    "Forced colors: switch, donut, pills, barras e ação primária usam cores do sistema.",
    "Histórico e tentativas ativas são lidos uma vez por banco em cada render da home.",
    "Home guiada: caminho de preferências e próximo passo acessíveis por teclado.",
    "Metadados de bancos fixos e total de questões são calculados uma vez por sessão.",
    "Mudança de tela e descarte: foco segue para a nova tela ou cartão correspondente.",
    "Pausa: Tab permanece no diálogo e Escape encerra a pausa com foco na questão.",
    "Render instrumentado: chamadas de bankStats 30 para 3, buildSections 45 para 3, bankItems 54 para 15, history 31 para 16 e active 30 para 15.",
    "Status e barras de prontidão usam texto legível e trilhas contrastantes.",
    "Tema claro: ações principais, seleção de idioma e switches conferidos.",
    "Tema escuro: ações primárias usam fundo com contraste suficiente para texto branco."
  ],
  "notes": [],
  "counts": {
    "critical": 0,
    "serious": 0,
    "moderate": 0,
    "minor": 0
  },
  "components": [],
  "score": 100,
  "grade": "A",
  "penalty": 0,
  "checks": 15,
  "generated": "2026-11-29",
  "template": "web"
}
```
