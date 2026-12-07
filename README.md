# PDF vector search (RAG over PDFs)

A small Node.js library for retrieval-augmented generation (RAG) over PDF documents. It extracts text from PDFs, splits it into chunks, stores OpenAI embeddings in PostgreSQL with [pgvector](https://github.com/pgvector/pgvector), and answers questions using the most relevant chunks as context.

## How it works

1. **Extract**: `pdf-parse` pulls the text out of each PDF.
2. **Chunk**: text is split by paragraph, falling back to sentences for long paragraphs, so each chunk stays within a size limit.
3. **Embed**: each chunk is embedded with OpenAI `text-embedding-ada-002` (1536 dimensions). API calls retry with exponential backoff.
4. **Store**: chunks and embeddings go into a `documents` table with an IVFFlat cosine index.
5. **Retrieve**: a question is embedded and the closest chunks are found with pgvector's `<=>` cosine-distance operator.
6. **Answer**: the top chunks are passed to the chat model as context. The answer comes back with the source filenames and their distance scores.

## Requirements

- Node.js 18+
- PostgreSQL with the `vector` extension available
- An OpenAI API key

## Setup

```bash
npm install
```

Create a `.env` file:

```
DB_USER=postgres
DB_PASSWORD=postgres
DB_HOST=localhost
DB_PORT=5432
DB_NAME=pdf_rag
OPENAI_API_KEY=your-key
```

Run the example, which indexes `doc001.pdf` and asks questions about it:

```bash
npm start
```

## Usage

```js
import PDFRagSDK from './pdf-rag-sdk.js';

const rag = new PDFRagSDK();          // uses a pg connection pool
await rag.init();                     // creates the extension, table and index

await rag.addDocument('./report.pdf');

const { answer, sourceDocuments } = await rag.askAboutDocuments('What are the key findings?');
console.log(answer);
console.log(sourceDocuments);         // [{ filename, similarity }], lower = closer

await rag.close();
```

### API

| Method | Description |
|---|---|
| `init()` | Enables pgvector and creates the `documents` table and index |
| `addDocument(filePath)` | Parses, chunks, embeds and stores a PDF; returns the inserted chunk IDs |
| `searchSimilar(query, limit = 3)` | Returns the closest chunks with their cosine distance |
| `askAboutDocuments(question, contextLimit = 3)` | Answers a question from the closest chunks and returns the sources |
| `listDocuments()` | Lists indexed files with a short preview |
| `deleteDocumentByFilename(filename)` | Removes every chunk of a file |
| `close()` | Closes the database connection |

## Tech

Node.js (ES modules), PostgreSQL, pgvector, OpenAI API, pdf-parse
