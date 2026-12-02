
# CORA — AI Portfolio Concierge

<p align="center">
  <a href="https://cora-portfolio.vercel.app/">
    <strong>🚀 View Live Application</strong>
  </a>
</p>

<p align="center">
  <img src="https://github.com/Shriyaak/AIportfolio/blob/215d763025bc3d2c0372b0e2157a20ece2730519/CORAimage.png" width="850"/>
</p>

An end-to-end AI-powered portfolio concierge built using Retrieval-Augmented Generation (RAG), Voyage AI, Supabase pgvector and Anthropic Claude Haiku 4.5.

CORA allows recruiters to explore professional experience, technical skills and projects through natural-language questions and browser-based voice interaction.

**Live Demo:** https://cora-portfolio.vercel.app/

**Status:** Deployed on Vercel.


## Highlights

- **Retrieval-Augmented Generation (RAG).** Built an end-to-end question-answering pipeline that retrieves relevant portfolio information before generating responses, reducing reliance on unsupported LLM-generated answers.
- **Custom knowledge base.** Designed and manually curated a structured JSON knowledge base containing professional experience, technical skills, education, projects, achievements and career information.
- **Semantic search with Voyage AI.** Generated 512-dimensional vector embeddings using the `voyage-3-lite` model to represent portfolio knowledge and incoming user queries.
- **Vector retrieval with Supabase and pgvector.** Implemented semantic similarity search using PostgreSQL vector operations and a dedicated Supabase RPC function to retrieve relevant knowledge chunks.
- **Context-aware answer generation.** Integrated Anthropic Claude Haiku 4.5 through the Anthropic SDK, supplying retrieved knowledge and a structured system prompt to generate relevant, conversational answers.
- **Prompt engineering and grounded responses.** Designed instructions that prioritise retrieved context, prevent invented professional experience and handle questions where supporting information is unavailable.
- **Browser-based voice interaction.** Integrated the Web Speech API to support voice-based questions, converting speech into text before passing it through the same RAG pipeline.
- **Retrieval evaluation.** Developed dedicated evaluation scripts and question sets to assess retrieval relevance and test how effectively the system retrieves information from the portfolio knowledge base.
- **Server-side API integration.** Kept Voyage AI, Anthropic and privileged Supabase credentials on the server rather than exposing them through the browser.

## Features

**AI-powered question answering**
- Natural-language questions about professional experience, skills, projects and education.
- Context-aware answers generated using Claude Haiku 4.5.
- Retrieval of relevant portfolio information before LLM response generation.
- Conversation-aware system instructions and response handling.
- Fallback behaviour when the knowledge base does not contain relevant information.
- Answers grounded in manually curated portfolio information.

**Knowledge base and retrieval**
- Manually structured portfolio knowledge base stored in JSON.
- Knowledge organised into relevant categories and content chunks.
- Voyage AI embedding generation using `voyage-3-lite`.
- 512-dimensional vector representations.
- Supabase PostgreSQL database with pgvector.
- Similarity-based retrieval through the `match_chunks` database function.
- Configurable similarity threshold and retrieval count.
- Dedicated knowledge preparation and embedding-generation scripts.

**Voice interaction**
- Browser-based voice input through the Web Speech API.
- Speech recognition converts spoken questions into text.
- Recognised questions enter the same semantic retrieval and answer-generation pipeline as typed questions.
- Natural-language interaction designed for recruiters and portfolio visitors.

**AI response generation**
- Anthropic Claude Haiku 4.5 integration.
- Structured system prompt with retrieved knowledge as context.
- Instructions to avoid fabricating projects, roles, achievements or professional information.
- Context prioritisation for more relevant and reliable answers.
- Handling of questions outside the available knowledge base.

**Evaluation and testing**
- Dedicated retrieval testing scripts.
- Curated evaluation questions covering profile, experience, projects, skills and out-of-scope queries.
- Retrieval result generation and inspection.
- Embedding validation, including vector dimensionality and numerical checks.
- Separate scripts for knowledge preparation, embedding generation and retrieval evaluation.

**Frontend and deployment**
- Next.js application with a responsive portfolio interface.
- AI concierge integrated into the portfolio experience.
- Browser-based voice interaction.
- Server-side API integration with external AI services.
- Deployed using Vercel.

## Architecture

CORA uses a two-stage architecture: an offline knowledge-ingestion pipeline and an online question-answering pipeline.

### 1. Knowledge ingestion (offline)

The portfolio information is manually organised into a structured knowledge base. The ingestion scripts prepare the information into searchable chunks, generate embeddings through Voyage AI and prepare the corresponding vector data for storage in Supabase.

```mermaid
flowchart TD
    A[Manually Curated Portfolio Knowledge Base] 
    --> B[Knowledge Preparation]

    B --> C[Content Chunking and Structuring]

    C --> D[Generate Embeddings]

    D --> E[Voyage AI]
    
    E --> F[512-Dimensional Vectors]

    F --> G[Embedding Validation]

    G --> H[Supabase PostgreSQL]

    H --> I[pgvector Vector Store]

    I --> J[Semantic Search Ready]
```

### 2. Question-answering flow (online)

When a visitor submits a question, CORA generates a query embedding, searches the vector database for relevant knowledge, constructs a context-aware prompt and passes it to Claude Haiku to generate the response.

```mermaid
flowchart TD
    A[Recruiter / Portfolio Visitor]

    A --> B{Input Method}

    B --> C[Typed Question]
    B --> D[Voice Input]

    D --> E[Web Speech API]
    E --> F[Speech Transcript]

    C --> G[User Query]
    F --> G

    G --> H[Next.js Server-side Logic]

    H --> I[Generate Query Embedding]

    I --> J[Voyage AI]

    J --> K[Query Vector]

    K --> L[Supabase pgvector]

    L --> M[Semantic Similarity Search]

    M --> N[Relevant Knowledge Chunks]

    N --> O[Prompt Engineering]

    O --> P[System Prompt + Retrieved Context]

    P --> Q[Claude Haiku 4.5]

    Q --> R[Generated Answer]

    R --> S[Portfolio Interface]
```

### 3. Detailed request sequence

```mermaid
sequenceDiagram
    participant U as Recruiter
    participant F as Next.js Frontend
    participant A as Next.js Server
    participant V as Voyage AI
    participant D as Supabase / pgvector
    participant L as Claude Haiku

    U->>F: Submit text or voice question

    opt Voice input
        F->>F: Web Speech API recognition
        F->>F: Convert speech into text
    end

    F->>A: Send user question

    A->>V: Generate query embedding
    V-->>A: Return 512-dimensional vector

    A->>D: Execute match_chunks RPC
    D->>D: Perform vector similarity search
    D-->>A: Return relevant knowledge chunks

    A->>A: Construct context-aware prompt
    A->>A: Combine system instructions and retrieved context

    A->>L: Send prompt and context
    L-->>A: Generate grounded response

    A-->>F: Return generated answer
    F-->>U: Display response
```

## RAG implementation

The core of CORA is its retrieval-augmented generation pipeline.

Instead of sending a question directly to an LLM, the system first searches a custom knowledge base for relevant information.

**1. Knowledge preparation**

A manually curated JSON knowledge base stores portfolio information in structured categories, including professional experience, skills, projects, education and achievements.

The knowledge preparation scripts transform this information into structured content chunks suitable for embedding and retrieval.

**2. Embedding generation**

Voyage AI's `voyage-3-lite` model converts textual knowledge into numerical vector representations.

The implementation uses 512-dimensional embeddings and includes validation to ensure the generated vectors have the expected dimensions and contain valid numerical values.

**3. Vector storage and retrieval**

Supabase PostgreSQL with pgvector stores the knowledge embeddings.

For each incoming question:
- Generate an embedding using Voyage AI.
- Pass the query vector to the Supabase `match_chunks` RPC function.
- Retrieve the most semantically relevant knowledge chunks.
- Apply a similarity threshold to filter the retrieved results.

The application currently uses a similarity threshold of `0.5` and retrieves up to `10` matching chunks.

**4. Context construction**

The retrieved content is formatted into a context section and combined with the system prompt.

This ensures that Claude receives relevant portfolio information alongside the question rather than relying entirely on its pretrained knowledge.

**5. Answer generation**

Anthropic Claude Haiku 4.5 generates the final response using the retrieved information and structured prompt instructions.

The prompt is designed to:
- Prioritise information from the retrieved context.
- Avoid inventing professional experience or achievements.
- Distinguish between documented information and unavailable information.
- Provide relevant answers in a conversational format.
- Handle questions requiring complete lists or exact counts carefully.

## Knowledge base design

The knowledge base is manually created and maintained rather than populated through automatic web scraping.

It contains structured portfolio information such as:

| Category | Information |
|---|---|
| Professional profile | Background, professional summary and career direction |
| Work experience | Roles, responsibilities and achievements |
| Technical skills | AI/ML, programming, backend and cloud technologies |
| Projects | Project descriptions, tools and implementation details |
| Education | Academic qualifications and background |
| Achievements | Quantifiable outcomes and professional contributions |
| Career information | Career history and relevant transitions |
| Frequently asked questions | Structured question-and-answer information |

This approach provides control over the information available to the AI and allows portfolio content to be updated independently of the response-generation logic.

## Prompt engineering

A structured system prompt controls how Claude interprets retrieved information and generates responses.

The prompt includes:
- Role and behaviour instructions for the portfolio assistant.
- Rules for prioritising retrieved knowledge.
- Context-grounding requirements.
- Restrictions against fabricated professional claims.
- Guidance for missing or incomplete information.
- Instructions for questions involving exact counts and exhaustive lists.
- Conversation-specific response guidance.

The goal is to make CORA function as a reliable portfolio information assistant rather than a general-purpose chatbot.

## Security and configuration

- Anthropic and Voyage AI API credentials are loaded through environment variables.
- Privileged Supabase credentials are accessed through server-side code.
- External AI API calls are performed by the server-side application logic.
- The frontend does not need direct access to privileged database credentials.
- Environment files are excluded from source control.
- Production environment variables are configured through the deployment environment.

## Tech stack

| Area | Technology |
|---|---|
| Frontend | Next.js, React, JavaScript |
| Backend | Next.js server-side logic and API integration |
| Hosting | Vercel |
| Embeddings | Voyage AI (`voyage-3-lite`) |
| Embedding dimensions | 512 |
| Vector database | Supabase PostgreSQL |
| Vector search | pgvector |
| Retrieval | Supabase RPC (`match_chunks`) |
| LLM | Anthropic Claude Haiku 4.5 |
| AI integration | Anthropic SDK |
| Voice input | Web Speech API |
| Knowledge storage | Structured JSON knowledge base |
| Evaluation | Node.js evaluation scripts |

## Project structure

```text
cora/
│
├── app/
│   ├── page.js
│   ├── projects/
│   └── extras/
│
├── components/
│   └── core/
│       └── WelcomeVoice/
│
├── lib/
│   ├── cora.js
│   └── knowledge_base.json
│
├── scripts/
│   ├── generate_embeddings.mjs
│   ├── prepare_migrations.mjs
│   ├── seed_knowledge.mjs
│   ├── test_retrieval.mjs
│   └── evaluate_retrieval_v1.mjs
│
├── eval/
│   ├── cora_v1_eval_questions.csv
│   ├── knowledge_chunks_preview.json
│   ├── knowledge_chunks_embedded.json
│   └── v1_retrieval_results.json
│
├── package.json
├── package-lock.json
└── .gitignore
```

*The structure above highlights the main project files and folders; supporting components and configuration files are omitted for readability.*

## Running locally

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd cora
```

**2. Install dependencies**

```bash
npm install
```

**3. Configure environment variables**

Create a `.env.local` file in the project root.

```env
NEXT_PUBLIC_SUPABASE_URL=
SUPABASE_SERVICE_KEY=
VOYAGE_API_KEY=
ANTHROPIC_API_KEY=
```

Only use server-side access for privileged credentials. Never expose service keys or API secrets through `NEXT_PUBLIC_` variables.

**4. Start the development server**

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

## Deployment

CORA is deployed using Vercel.

The Next.js application uses server-side logic to communicate with external AI services and Supabase.

Deployment configuration includes:
- Vercel application hosting.
- Production environment variables for external service integrations.
- Supabase PostgreSQL database connectivity.
- Voyage AI embedding API access.
- Anthropic Claude API access.

## What this project shows

Building an end-to-end Retrieval-Augmented Generation application, designing and maintaining a custom knowledge base, generating and validating vector embeddings, implementing semantic retrieval using PostgreSQL and pgvector, and integrating an LLM through server-side APIs.

It demonstrates practical experience with:
- RAG architecture and implementation.
- Knowledge preparation and embedding pipelines.
- Vector databases and semantic search.
- Prompt engineering and context-grounded generation.
- LLM integration and API orchestration.
- Retrieval testing and evaluation.
- Browser-based voice interaction.
- Full-stack application development and cloud deployment.

CORA brings these components together into a deployed AI-powered portfolio experience, allowing recruiters to explore professional information through natural-language and voice-based interaction.
