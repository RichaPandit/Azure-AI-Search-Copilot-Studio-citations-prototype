# Variable Mapping — Copilot Studio + Azure AI Search + Semantic Grounding

This document explains the full variable flow between:

1. The **Copilot Studio Topic**
2. The **Power Automate (Agent) Flow**
3. The **AI Builder Custom Prompt**
4. The **LLM response returned to the Topic**

It ensures anyone reviewing or reusing this solution understands exactly how data moves across the retrieval → synthesis → response pipeline.

---

# 1. Topic → Flow (Input Binding)

The Topic passes the **user’s last message** into the Flow.

## Topic (AdaptiveDialog YAML)
```
input:
  binding:
    text: =System.LastMessage.Text
```

## Flow Trigger JSON
The Flow receives it as `triggerBody()?['text']`.

### Purpose
This provides the **exact user question** to use inside Azure AI Search and in the custom prompt.

---

# 2. Internal Flow Variables (End-to-End Processing)

The Flow transforms inputs, retrieves semantic chunks, cleans data, constructs the evidence block, builds the LLM prompt, and returns the grounded answer.

Below is the **complete mapping**.

---

## 2.1 User Question Normalization

| Action | Variable | Expression | Purpose |
|--------|----------|-------------|----------|
| `Compose_PromptUserQuestion` | `Compose_PromptUserQuestion` | `@{triggerBody()?['text']}` | Normalizes the user question for use in the LLM prompt |

---

## 2.2 Azure AI Search Semantic Retrieval

| Action | Variable | Purpose |
|--------|----------|----------|
| `HTTP` | `body('HTTP')` | Calls Azure AI Search using `queryType: semantic`, retrieves **top 5 ranked chunks** |

### Returned fields:
- `content` – chunk text  
- `source` – filename  
- `chunk_index`  
- `parent_id`

---

## 2.3 Chunk Transformation

| Action | Output Variable | Purpose |
|--------|------------------|---------|
| `Select_ContentLines` | array of bullet strings | Converts each chunk into `"- <content>"` |
| `Join_ContentLines` | `CombinedContext` | Combines all chunks into one block used as evidence |

Used in LLM prompt:
```
@{body('Join_ContentLines')}
```

---

## 2.4 Filename Extraction + Deduplication

| Action | Output Variable | Purpose |
|--------|------------------|----------|
| `Select_Sources` | array of filenames | Extracts `source` from each ranked chunk |
| `Compose_UniqueSources` | array | Deduplicates filenames via `union()` |
| `Join_UniqueSources` | `CombinedSources` | Joins filenames into a **single citation string** |

Used in LLM prompt:
```
Source:
@{outputs('Join_UniqueSources')}
```

---

# 3. Prompt Construction for LLM

## Action: `Compose_CustomPrompt`
This builds the **entire structured RAG prompt**:

```
User question:
"@{outputs('Compose_PromptUserQuestion')}"

Retrieved policy excerpts:
@{body('Join_ContentLines')}

...

Source:
@{outputs('Join_UniqueSources')}
```

### Inputs used:
- `Compose_PromptUserQuestion` (user question)  
- `Join_ContentLines` (all selected semantic chunks)  
- `Join_UniqueSources` (citation filenames)

---

# 4. LLM Invocation (AI Builder)

## Action: `Run_a_prompt`
Input:
- CombinedPrompt = `@{outputs('Compose_CustomPrompt')}`

Output:
- `predictionOutput.text` → **final grounded answer**

---

# 5. Flow → Topic Output Mapping

## Action: `Respond_to_the_agent`
```
"genresponse": "@{outputs('Run_a_prompt')?['body/responsev2/predictionOutput']?['text']}"
```
This becomes the **output** returned to the Topic.

---

# 6. Topic Handling of Flow Output

## YAML Mapping
```
output:
  binding:
    genresponse: Topic.genResponse
```

The Topic then sends to the user:
```
{Topic.genResponse}
```

---

# 7. Summary Table

| Stage | Variable Name | Description |
|--------|----------------|-------------|
| Topic Input | `System.LastMessage.Text` | User’s message |
| Flow Input | `triggerBody()?['text']` | User question passed to Flow |
| Compose | `Compose_PromptUserQuestion` | Normalized question |
| HTTP Search | `body('HTTP')` | Semantic chunk results |
| Select | `body('Select_ContentLines')` | Bullet-form chunks |
| Join (Chunks) | `CombinedContext` | Evidence block |
| Select (Sources) | filename array | Extracted filenames |
| Compose (Sources) | unique array | Deduplicated sources |
| Join (Sources) | `CombinedSources` | Final citation string |
| Prompt Build | `Compose_CustomPrompt` | Full structured prompt |
| LLM Output | `predictionOutput.text` | Generated grounded answer |
| Flow Output → Topic | `genresponse` | Returned answer |
| Topic Output | `{Topic.genResponse}` | Final message shown to user |

---

# 8. Final Notes

- This mapping reflects the **exact Flow JSON**, **semantic query**, and **custom prompt**.
- This file is fully safe to publish on GitHub.
- It supports reproducibility for anyone rebuilding your prototype.
