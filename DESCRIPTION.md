# Description of the project and its tech stack

## Data sources
- [official dataset of medicines available in Poland](https://rejestry.ezdrowie.gov.pl/registry/rpl)
- official documents containing all legally required information for both patients and doctors
- map of ATC codes to their detailed descriptions with usage recommendations, interactions and more coming from Wikidata - [e.g entry](https://www.wikidata.org/wiki/Q186969)

## Features
- full-text and vector search engine over the "ChPL" (Charakterystyka Produktu Leczniczego) dataset
- ability to filter by usage recommendations based on ATC codes
- ability to view interactions a given medicines has by active substance and the medicines using those substances 
- log of all new medicines in the database in the "New" section


## Technologies

### SQLite
I've chosen SQLite as a primary database for the project because of its embedded nature. This make development and iteration much faster because there is no server process to manage.

Used features:
- FTS5 extension for a proper search
- sqlite-vec for vector search
- custom sqlite extension adding Morfeusz from ZIL IPI PAN as a Polish tokenizer

### Python
- backend of the site (communication with the db) with FastAPI
- ETL pipeline scripts managing data update
- embedding model inference
- uv for package management

### Sveltekit
- for less painful frontend experience
- Tailwind for CSS


## Database schema
- Main table with the metadata
- FTS virtual table
- vector virtual table
- metadata table tracking the number of entries, time of last update etc.
- TBF!

## Goal architecture
- SQLite db handling the queries passed from sveltekit to python backend

## Other 
- I want the only source of state to be the SQLite database and S3 like storage to keep already parsed raw text from the pdfs - the rest of the project must be stateless
- ~~the doucmetns need to be chunked under 512 tokens - I run inference on CPU and selected models don't support longer context~~
- selected embedding model [here](https://huggingface.co/sdadas/stella-pl-retrieval-8k) - but can change in the future
- I aim to deploy this project as a NixOS container for declarative deployments - to be implemented
