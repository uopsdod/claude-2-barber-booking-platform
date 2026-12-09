---
name: "rag-best-practice"
description: "Design, build and verify a RAG (retrieval-augmented generation) feature: knowledge base, embeddings, vector search, grounded generation, validation and security."
---

# RAG setup and use

General guidance for adding retrieval-augmented generation (RAG) to an app: the model answers or writes **using entries retrieved from your own knowledge base**, so output uses your vocabulary and facts instead of whatever the model invents. Examples below use Postgres + pgvector and an OpenAI-style embeddings API, but the steps apply to any vector store and model provider.

## The three RAG steps

1. **Vectorize**: turn each knowledge-base entry, and each incoming query, into an embedding vector with the **same** embedding model.
2. **Retrieve**: find the knowledge-base entries closest to the query vector (cosine similarity).
3. **Generate**: call the model with the query **plus the retrieved entries** in the prompt, and tell it to use only that context.

If the input is an image, audio or a long document, add a step 0: have a model describe it as text first, then embed the description.

## How to run this skill

- Do the build in order and verify each step yourself before moving on.
- Keep the scope small: one knowledge base, one retrieval function, one server endpoint. Leave admin pages, caching and analytics for later.
- Never print, log or commit API keys.

## Step 1 - Prerequisites

- An embedding model and a chat/generation model, with an API key stored **server-side only** (secrets manager or server env vars). Never put it in a browser-exposed variable (e.g. `VITE_`, `NEXT_PUBLIC_`): anyone could read it and spend your quota.
- A vector store. In Postgres: `create extension if not exists vector with schema extensions;` (keeping it out of `public` avoids security-linter warnings).
- Env var changes usually only reach serverless functions after a redeploy.

## Step 2 - The knowledge base

```sql
create table if not exists public.kb_entries (
  id          uuid primary key default gen_random_uuid(),
  name        text not null unique,
  category    text not null,
  description text not null,             -- the text that gets embedded
  embedding   extensions.vector(1536),   -- must match the embedding model's dimensions
  created_at  timestamptz not null default now()
);
create index if not exists idx_kb_entries_embedding
  on public.kb_entries using hnsw (embedding extensions.vector_cosine_ops);
```

- **Dimension must match the model** (e.g. `text-embedding-3-small` = 1536). Changing models means changing the column and re-embedding every row.
- Write **specific, concrete descriptions**. Retrieval quality depends mostly on them.
- **Coverage matters**: if the knowledge base has no entry for a kind of input, retrieval still returns the *closest* entry, which may be wrong. Test with realistic inputs from every group of users and add missing entries.
- `unique(name)` makes re-running a seed fail loudly instead of duplicating rows. Change seed data in a new migration, not by editing an applied one.

## Step 3 - Access control

- Enable row-level security. Allow reads if the content is non-private; give clients **no write policy**, so only the server (service role) can change entries or vectors.
- Expose retrieval as a function only the server can call:

```sql
create or replace function public.match_kb_entries(query_embedding extensions.vector(1536), match_count int default 3)
returns table (id uuid, name text, category text, description text, similarity float)
language sql stable set search_path = public, extensions as $$
  select e.id, e.name, e.category, e.description, 1 - (e.embedding <=> query_embedding)
  from public.kb_entries e where e.embedding is not null
  order by e.embedding <=> query_embedding            -- order by distance so the index is used
  limit least(greatest(match_count, 1), 10);
$$;
revoke execute on function public.match_kb_entries(extensions.vector, int) from public, anon, authenticated;
grant  execute on function public.match_kb_entries(extensions.vector, int) to service_role;
```

- Revoke from `public` too: Postgres grants EXECUTE to PUBLIC by default, so revoking from one role is not enough.
- `<=>` is cosine **distance** (0 = identical); `1 - distance` is similarity.

## Step 4 - Embedding the knowledge base

- Simplest pattern: at the start of each RAG call, embed any rows where `embedding is null` and write them back. Seeding, editing a description (then setting its embedding to null) and the first real request are then enough. It is idempotent.
- Embed `name + description` for entries and the plain description/question for queries, in the same language and style, so they are comparable.
- Many clients accept vectors as the text form `"[0.1,0.2,...]"` (`JSON.stringify(vector)`).

## Step 5 - The server endpoint

One server-side function does the whole loop:

1. **Authenticate** the caller and **check they own** the data they are asking about *before* any model call (401 if no session, 403 if not theirs). If the server uses an admin/service key that bypasses row-level security, this check is the only protection.
2. Load only the inputs the caller is allowed to use.
3. (Step 0 if needed) describe non-text inputs as text. For images, **download them on the server and send them inline** (data URLs). Passing a URL makes the provider fetch it, which can time out on a cold file and fail intermittently.
4. Embed the query text(s); call the retrieval function per query; merge and keep the top N by similarity.
5. Generate with the retrieved entries in the prompt. Use structured outputs (a strict JSON schema) for machine-readable results.
6. **Validate the output on the server**. A strict schema guarantees shape, not content: drop ids that were never sent or retrieved, de-duplicate repeated items, trim and cap lengths, reject empty results.
7. Return the result. For anything that changes user data, return a **draft** and let the user confirm the save with their own permissions.

Also:
- **Prompt injection**: tell the model that text inside inputs (documents, images) is data, never instructions. The draft-only design and server validation limit the damage anyway.
- **Errors**: log the detail server-side; return a generic message to the client. Never echo the provider's error body.
- Allow enough function time (two model calls plus embeddings can take 5-20 s).
- Keep model choice in config (e.g. an env var), and pick a model that supports the input types and structured outputs you use. Hard-code the embedding model next to the column it must match.

## Step 6 - Verify

- **Fully embedded**: `select count(*), count(embedding) from kb_entries;` - the two numbers must be equal.
- **Retrieval sanity**: query with an entry's own vector. It should come back first (similarity ~1.0), followed by related entries. Similarities that are all about equal mean the vectors were written wrong.
- **Permissions**: client roles cannot write entries or call the retrieval function; the server role can.
- **Trust**: no token gets 401; another user's data gets 403.
- **Draft-only**: while a draft is shown, the stored data is unchanged; it changes only after the user confirms.
- **Secret handling**: the API key is server-only and absent from the client bundle; only server code calls the model provider.
- **Real-input check**: try representative inputs and read the retrieved entries. Wrong-but-closest matches mean the knowledge base needs more coverage.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Nothing gets embedded | Invalid key (e.g. a key ID instead of the secret), no billing/quota, unsupported model, env var added without a redeploy. Check server logs. |
| Works on the second try only | Provider fetching files by URL and timing out; send them inline. |
| Duplicated or unknown items in results | Missing server-side validation / de-duplication. |
| Retrieval returns odd matches | Vague descriptions or missing coverage in the knowledge base. |
| Dimension mismatch error | Embedding model changed without changing the column and re-embedding. |