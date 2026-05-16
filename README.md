# English Studies

Repositório pessoal para organizar estudos de inglês do zero ao avançado, com integração ao NotebookLM.

## Estrutura

```
en/
├── levels/          → Conteúdo organizado por nível CEFR
│   ├── A1/          → Iniciante absoluto
│   ├── A2/          → Básico
│   ├── B1/          → Intermediário
│   ├── B2/          → Intermediário superior
│   ├── C1/          → Avançado
│   └── C2/          → Proficiência nativa
├── notebooklm/      → Fontes, guias e exports do NotebookLM
├── progress/        → Rastreamento de progresso semanal
└── resources/       → Livros, podcasts, canais e ferramentas
```

## Níveis CEFR

| Nível | Nome               | Descrição                                         |
|-------|--------------------|---------------------------------------------------|
| A1    | Iniciante          | Frases simples, vocabulário básico                |
| A2    | Básico             | Situações cotidianas, comunicação simples         |
| B1    | Intermediário      | Viagem, trabalho básico, textos familiares        |
| B2    | Interm. Superior   | Fluência em tópicos complexos e técnicos          |
| C1    | Avançado           | Expressão espontânea e fluida                     |
| C2    | Proficiente        | Compreensão de quase tudo, naturalidade nativa    |

## Cada nível contém

```
nivel/
├── vocabulary/   → Listas de palavras, frases e expressões
├── grammar/      → Notas e exercícios gramaticais
├── reading/      → Textos e artigos lidos
├── listening/    → Transcrições e notas de áudios/podcasts
└── writing/      → Textos produzidos (diário, redações, emails)
```

## Fluxo de estudo com NotebookLM

```
Material externo (PDF, vídeo, artigo)
        ↓
  notebooklm/sources/{nivel}/
        ↓
  Adicionar ao NotebookLM → gerar resumo, guia de estudo, podcast
        ↓
  notebooklm/study-guides/{nivel}/   ← guias exportados
  notebooklm/audio-summaries/        ← podcasts gerados
        ↓
  Estudar o conteúdo e anotar em levels/{nivel}/
```

## Como usar este repositório

1. Identifique seu nível atual → comece pela pasta correspondente
2. Adicione materiais em `notebooklm/sources/` → processe no NotebookLM
3. Salve os outputs (guias, resumos) em `notebooklm/study-guides/`
4. Anote aprendizados em `levels/{nivel}/vocabulary/`, `grammar/` etc.
5. Registre progresso semanalmente em `progress/weekly/`

## Progresso atual

Veja [progress/tracker.md](progress/tracker.md) para acompanhar a evolução por nível.
