# ARGUS: Text-to-SPARQL with Embedding-Guided Grounding and Self-Healing Generation

Anonymized supplemental material for ISWC 2026 Research Track submission.

## Repository Structure

```
ARGUS-anonymous/
├── src/                          # Pipeline source code
│   ├── run_query_pipeline.py     # Main pipeline (single query)
│   ├── run_query_pipeline_batch_resumable.py  # Batch execution mode
│   ├── retrieval.py              # Embedding-guided IRI grounding
│   ├── GPT5Client.py             # OpenAI Responses API wrapper
│   ├── embed_classes.py          # Class embedding generation
│   ├── embed_predicates.py       # Predicate embedding generation
│   └── embedding_benchmark.py    # Embedding provider comparison (OpenAI vs Gemini)
│
├── config/                       # Prompts and schemas
│   ├── clause_chunk_schema.json  # Clause type definitions (spo/filter/enum/modifier/scope)
│   ├── clause_chunker_prompt.txt # Clause segmentation prompt
│   ├── sparql_prompt_template.txt        # SPARQL generation prompt
│   └── sparql_error_correction_prompt.txt # Self-healing repair prompt
│
├── ontology/                     # Anonymized ontology schema
│   ├── output.ttl                # Class and property definitions (RDF/Turtle)
│   └── reference_turtle.txt      # Reference Turtle template for prompt injection
│
├── embeddings/                   # Pre-computed embedding indices
│   ├── classes_with_embeddings.jsonl     # 937 class embeddings (text-embedding-3-large)
│   └── predicates_with_embeddings.jsonl  # 31 predicate embeddings
│
├── data/                         # Processed ontology data
│   ├── classes_ready.jsonl       # Classes prepared for embedding
│   └── predicates_ready.jsonl    # Predicates prepared for embedding
│
├── artifacts/                    # Pre-computed numpy vectors
│   ├── classes_vectors.npy       # Class embedding matrix
│   ├── classes_manifest.json     # Class index mapping
│   ├── predicates_vectors.npy    # Predicate embedding matrix
│   └── predicates_manifest.json  # Predicate index mapping
│
├── benchmark/                    # Evaluation data
│   ├── benchmark_questions_master.csv        # 189 questions, 15 categories
│   ├── benchmark_out.openai.query.results.csv # OpenAI embedding retrieval (348 rows)
│   └── benchmark_out.gemini.query.results.csv # Gemini embedding retrieval (348 rows)
│
└── results/                      # Full evaluation outputs
    ├── gpt5-mini/                # ARGUS (GPT-5 Mini) — 192 queries
    │   ├── summary.json          # Aggregate results (188/192 success)
    │   └── query_*/              # Per-query artifacts:
    │       ├── user_query.txt    #   Natural language input
    │       ├── extracted.json    #   Clause segmentation output
    │       ├── llm_prompt.txt    #   Full generation prompt
    │       ├── sparql_query.txt  #   Generated SPARQL
    │       ├── graphdb_result.txt #  Execution result
    │       └── attempt_*/        #   Self-healing iterations (if needed)
    └── gpt5/                     # ARGUS (GPT-5) — 189 queries
        ├── summary.json          # Aggregate results (189/189 success)
        └── query_*/              # Same per-query structure
```

## Verifying Paper Claims

### Table 2: Comparative Performance
- **ARGUS (GPT-5 Mini)**: `results/gpt5-mini/summary.json` → 188/192 (97.9%)
- **ARGUS (GPT-5)**: `results/gpt5/summary.json` → 189/189 (100%)

### Ablation Study (§5.5)
Per-query attempt counts can be verified from `results/gpt5-mini/query_*/`:
- Count folders with only `attempt_1/` = first-shot success
- Count folders with `attempt_2/`, `attempt_3/`, etc. = repair-dependent

### Embedding Retrieval (Table 6)
- `benchmark/benchmark_out.openai.query.results.csv`: 334/348 top-1 correct (95.98%)
- `benchmark/benchmark_out.gemini.query.results.csv`: 332/348 top-1 correct (95.40%)
- Reproduce with: `python src/embedding_benchmark.py`

### Benchmark Characterization (Table 1)
- `benchmark/benchmark_questions_master.csv`: 189 questions across 15 categories

## Dependencies

```
pip install openai numpy pandas tqdm
```

Optional (for Gemini comparison): `pip install google-generativeai`

## Privacy Notice

The target knowledge graph is proprietary and accessed via a restricted SPARQL endpoint that cannot be made publicly available. The ontology namespace has been anonymized. All ontology schema definitions, pre-computed embeddings, and full per-query execution logs are provided to enable independent verification of all reported results.

## License

This material is provided for peer review purposes. Upon acceptance, all resources will be published with persistent identifiers (DOI via Zenodo) under an open license.
