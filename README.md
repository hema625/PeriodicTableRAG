# The Periodic Table of RAG

An interactive, visual periodic table that maps out the entire **Retrieval-Augmented Generation (RAG)** ecosystem — every technique, tool, model, and pattern organized into a single beautiful view.

Inspired by the [DevSecOps Periodic Table](https://digital.ai/learn/devsecops-periodic-table/) by Digital.ai.

![Preview](https://img.shields.io/badge/elements-75-blue) ![Categories](https://img.shields.io/badge/categories-12-purple) ![License](https://img.shields.io/badge/license-MIT-green)

## Features

- **75 elements** across 12 color-coded categories covering the full RAG pipeline
- **Click-to-open modals** with descriptions, related tools, and concepts for each element
- **Category filters** — click one or more category buttons to highlight specific areas (multi-select)
- **Hover animations** with smooth scale and shadow effects
- **Dark theme** with gradient header and vibrant category colors
- **Responsive design** — works on desktop and tablets
- **Zero dependencies** — single HTML file, no build tools, no frameworks

## Categories

| Color | Category | Elements | Examples |
|-------|----------|----------|----------|
| Blue | Data Ingestion | 7 | PDF Parser, Web Scraper, OCR Engine |
| Teal | Chunking | 7 | Recursive, Semantic, Token-based |
| Purple | Embedding Models | 7 | OpenAI Embed, SBERT, BGE, Jina |
| Red | Vector Stores | 7 | Pinecone, Chroma, FAISS, pgvector |
| Orange | Retrieval | 7 | Similarity, Hybrid, BM25, Multi-Query |
| Magenta | Reranking | 5 | Cross-Encoder, ColBERT, FlashRank |
| Green | Generation / LLMs | 7 | GPT-4, Claude, Llama, Mistral |
| Gold | Orchestration | 6 | LangChain, LlamaIndex, DSPy |
| Cyan | Evaluation | 6 | RAGAS, Faithfulness, DeepEval |
| Rose | Advanced Patterns | 6 | Agentic RAG, GraphRAG, HyDE |
| Lime | Prompt Engineering | 5 | Few-Shot, Chain-of-Thought |
| Violet | Guardrails & Safety | 5 | Hallucination Det., PII Filter |

## Getting Started

1. **Clone the repo**
   ```bash
   git clone https://github.com/<your-username>/PeriodicTableRAG.git
   cd PeriodicTableRAG
   ```

2. **Open in browser**
   ```bash
   open index.html
   ```
   Or simply double-click `index.html` — no server needed.

3. **(Optional) Serve locally**
   ```bash
   python3 -m http.server 8080
   # Visit http://localhost:8080
   ```

## How to Use

- **Browse** — Scroll through the periodic table to explore RAG concepts
- **Filter** — Click category buttons at the top to highlight specific areas
- **Learn** — Click any element card to open a detailed modal with description and related tools
- **Reset** — Click "Show All" to clear filters

## Tech Stack

- Pure **HTML / CSS / JavaScript** — no frameworks, no build step
- CSS Flexbox for the periodic table layout
- CSS transitions and transforms for animations
- Vanilla JS for filtering, modals, and interactivity

## Project Structure

```
PeriodicTableRAG/
├── index.html      # Complete self-contained application
├── README.md
└── .gitignore
```

## Contributing

Contributions are welcome! You can:

- Add new elements to existing categories
- Propose new categories
- Improve descriptions and related tools
- Enhance the UI/UX

To add a new element, add an entry to the `ELEMENTS` array in `index.html`:

```javascript
{ n: 76, sym: 'Xx', name: 'Your Element', cat: 'category_id',
  desc: 'Description of the element.',
  tags: ['Tag1', 'Tag2', 'Tag3'] }
```

## License

MIT License — feel free to use, modify, and share.
