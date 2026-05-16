# NotebookLM

Seção dedicada à integração com o [NotebookLM](https://notebooklm.google.com).

## O que é NotebookLM?

Ferramenta do Google que transforma qualquer material (PDF, URL, vídeo, áudio, doc) em:
- Resumos inteligentes
- Guias de estudo
- FAQs automáticos
- Podcasts de áudio gerados por IA

## Fluxo de uso

```
1. Encontre um material → salve referência em sources/{nivel}/
2. Adicione ao NotebookLM como fonte
3. Gere: resumo, guia de estudo ou podcast
4. Exporte o resultado → salve em study-guides/{nivel}/ ou audio-summaries/
5. Estude o output e anote aprendizados em levels/{nivel}/
```

## Estrutura

```
notebooklm/
├── sources/          → Referências de materiais a processar
│   ├── A1-A2/        → Materiais para iniciante/básico
│   ├── B1-B2/        → Materiais para intermediário
│   └── C1-C2/        → Materiais para avançado
├── study-guides/     → Guias de estudo exportados do NotebookLM
│   ├── A1-A2/
│   ├── B1-B2/
│   └── C1-C2/
├── audio-summaries/  → Podcasts gerados pelo NotebookLM
└── mind-maps/        → Mapas mentais e visões gerais de tópicos
```

## Tipos de fonte recomendados por nível

| Nível  | Tipo de fonte sugerida                                      |
|--------|-------------------------------------------------------------|
| A1-A2  | PDFs de livros didáticos básicos, listas de vocabulário     |
| B1-B2  | Artigos de blog, transcrições de podcasts, docs de trabalho |
| C1-C2  | Papers, longforms, capítulos de livros, talks transcritas   |

## Template para sources

Crie um arquivo `.md` em `sources/{nivel}/` com o formato:

```markdown
# [Título do material]

- **Tipo:** PDF / URL / YouTube / Áudio
- **Link/localização:** 
- **Nível:** A1 / A2 / B1 / B2 / C1 / C2
- **Habilidade foco:** Vocabulary / Grammar / Reading / Listening
- **Adicionado ao NotebookLM:** sim / não
- **Output gerado:** resumo / guia / podcast / nenhum
- **Notas:**
```
