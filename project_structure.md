### which_quote_project/
│
├── README.md
│
├── requirements.txt
│
├── docker/
│   └── neo4j/
│       └── docker-compose.yml
│
├── data/
│   ├── raw/
│   │   └── enwikiquote-20250601-pages-articles.xml
│   │
│   ├── processed/
│   │   └── quotes_cleaned.json
│   │
│   └── embeddings/
│       └── speaker_embeddings.json
│
├── config/
│   ├── settings.yaml
│   └── users.yaml
│
├── wikiquote_ingestion/
│   ├── __init__.py
│   ├── stream_parser.py
│   ├── quote_extractor.py
│   ├── wiki_cleaner.py
│   └── export_records.py
│
├── graph_db/
│   ├── __init__.py
│   ├── neo4j_connection.py
│   ├── schema.py
│   ├── loader.py
│   ├── indexes.py
│   └── autocomplete_query.py
│
├── voice_system/
│   ├── __init__.py
│   ├── audio_capture.py
│   ├── asr.py
│   ├── speaker_enrollment.py
│   ├── speaker_identification.py
│   ├── tts.py
│   └── response_formatter.py
│
├── orchestrator/
│   ├── __init__.py
│   └── main.py
│
├── scripts/
│   ├── ingest_wikiquote.py
│   ├── build_graph.py
│   ├── enroll_users.py
│   └── run_system.py
│
├── demo/
│   ├── sample_audio/
│   └── demo_script.md
│
├── report/
│   ├── report.pdf
│   └── figures/
│
└── presentation/
    └── which_quote_presentation.pptx


### Streamlit Flow
→ User clicks Mic
→ Streamlit captures audio
→ voice_system.asr
→ speaker_identification
→ orchestrator
→ graph_db autocomplete
→ response_formatter
→ tts
→ Streamlit plays audio
