# AI Feature Design

Designing LLM-powered features well requires understanding how the underlying model behaves. This isn't academic — the architecture decisions that determine whether an AI feature is reliable or not are made at the product spec level, not the engineering implementation level.

This guide covers two areas: how to design LLM calls, and how to design the data architecture that feeds them.

The good news: good product thinking and good LLM-aware design usually converge on the same answers. The principles below aren't workarounds for model limitations — they're design patterns that produce better user experiences and more trustworthy outputs simultaneously. PMs who reason carefully from product requirements — accuracy, attribution, user trust, UX flow — tend to arrive at architecturally sound decisions without needing to study machine learning.

---

## Part 1: LLM Call Design

### 1. One call, one job

Each LLM call should have a single, focused objective. When you ask a model to do two cognitively distinct tasks in one prompt — classify and generate, extract and summarize — you are dividing its attention across competing goals. Output quality degrades on both tasks.

**In practice:** A job search automation system that extracts structured signals from job descriptions and generates tailored resumes uses two separate calls: one to extract signals at the time each job is discovered, and one to generate the resume when the user requests it. The extraction call has one job. The generation call has one job. The signals extracted in the first call become structured input that enriches the second — sequential, focused calls compound rather than conflict. Combining them would give the model two objectives and noisier, larger input at the same time.

### 2. No-fabrication constraints are load-bearing for high-stakes outputs

LLMs generate statistically plausible text — not factually grounded text. The model's default is to produce output that sounds right, not output that is true. For anything users will act on as fact — a resume, a financial summary, a medical recommendation — an explicit "do not invent content" instruction must be in the prompt. Without it, the model fills gaps with plausible-sounding fabrications because that is what its training rewards.

**In practice:** A resume generation prompt must state explicitly: "Only use content from the provided profile — do not invent or fabricate anything." Without this constraint, the model produces polished-sounding bullets that do not appear in the user's actual experience history. The constraint is not a safeguard bolted on after the fact — it is what makes the product trustworthy.

### 3. Context window is a budget, not a bin

A model's context window is shared between input and output. Large inputs consume part of that budget before the model writes a single token of output. If you set `max_tokens` too low relative to the expected output size, the model truncates mid-generation — which silently corrupts structured outputs like JSON. If you set it arbitrarily high without accounting for input size, you may hit the window limit on the input side.

Set `max_tokens` deliberately. Estimate expected output length. For structured outputs, err on the side of more room, not less.

**In practice:** A resume generation call returns both rendered HTML and a structured `selected_components` JSON object explaining every selection decision. The HTML alone can be 2,000+ tokens. Setting `max_tokens` to 1,024 truncates the JSON mid-object and breaks the downstream parser. The right value is derived from expected output size — not set arbitrarily.

### 4. Prompts are production artifacts

A prompt is not a configuration string. It is production code that determines output behavior. Changing one sentence can change what the model returns — sometimes dramatically, in ways that only appear across many samples. Single-run prompt comparisons are noise. The model's output is probabilistic: the same prompt, run twice, can produce meaningfully different outputs.

Version-control every prompt that affects user-facing output. Test changes with multiple samples before deploying. Treat prompt regressions the same way you treat code regressions.

**In practice:** A signal extraction prompt includes a detailed seniority classification guide with rules for edge cases: "In Product and Engineering, 'Principal' and 'Staff' are director-equivalent IC levels — classify as 'director', not 'senior'." This rule exists because without it the model classifies inconsistently — sometimes director, sometimes senior, depending on how the job description is phrased. Removing or paraphrasing this instruction changes filtering behavior downstream. It is version-controlled and treated as an architecture decision, not a suggestion.

### 5. Structured output requires explicit schema enforcement

When you need a model to return JSON, say so explicitly and specify the exact keys. Models return valid, consistent JSON when given a schema. Without one, they produce loosely structured text with inconsistent keys that breaks downstream parsers. Also handle the common failure mode: models frequently wrap JSON in markdown code fences. Strip them before parsing.

```python
# Prompt
"Return a JSON object with these exact keys: required_skills, preferred_skills,
keywords, seniority_level, company_type, core_competencies, industry_context.
Return only valid JSON, no explanation."

# Parser — handles the code fence wrapping failure mode
raw = message.content[0].text.strip()
if raw.startswith("```"):
    raw = raw.split("```")[1]
    if raw.startswith("json"):
        raw = raw[4:]
result = json.loads(raw)
```

---

## Part 2: Data & Retrieval Architecture

RAG (Retrieval-Augmented Generation) is the foundational pattern for grounding LLM outputs in a known content corpus: index a corpus, retrieve relevant content when a query arrives, generate a response grounded in what was retrieved.

The gap between a naive RAG implementation and a production-grade one is entirely in how each of those three stages is designed. The five principles below represent the decisions that separate reliable from unreliable in practice.

### 1. Separate indexing from retrieval

Indexing (building and storing the corpus) and retrieval (using it to answer a query) should be separate pipeline stages with different cadences and different triggers. When they are combined into a single on-demand operation, every user-facing query pays the latency cost of corpus processing. Separation also lets you pre-enrich the corpus — extracting signals, structuring content, adding metadata — before retrieval time, so the retrieval step starts with better inputs.

**In practice:** A job search automation system polls for new jobs every 3 hours and extracts structured signals from each job description immediately at poll time — not when the user requests a resume. When the user triggers generation hours or days later, the signals are already in the database. The generation call reads pre-computed, structured data. User-facing latency is lower. The extraction call had a focused context. Both stages are better for being separate. The cadence of indexing (every 3 hours, automated) is completely different from the cadence of retrieval (on-demand, user-triggered) — they should not be coupled.

### 2. Structure your corpus with attribution

Naive RAG chunks documents by token count or paragraph boundary. This is a blunt instrument: content from different sources ends up in the same chunk, attribution gets lost, and the model receives context it cannot reliably trace to an origin. The result is content bleed — the model uses content from Source A while appearing to describe Source B.

Structure your corpus so every piece of content is a discrete, pre-attributed unit before it reaches the model. When the model retrieves and uses content, it always knows exactly where it came from.

**In practice:** A resume generation system stores accomplishment bullets as a JSON array nested inside their company and role entry — not as a flat list of strings. Each bullet is structurally inseparable from its source company. The model never has to infer which bullet belongs to which employer; the data structure enforces it. This was designed to prevent UX confusion (the user seeing a Paramount bullet attributed to their Goldman Sachs role). It also prevents the underlying failure mode: flat corpus design makes cross-source content bleed inevitable. The same decision that served the user experience also served the data architecture.

### 3. Enrich queries before retrieval

Standard RAG sends the raw user query to the retrieval step. For simple keyword lookups, this is sufficient. For semantic retrieval — where the query and the relevant content use different language, or where relevance depends on context the raw query doesn't contain — it fails. The model retrieves content that is mathematically similar without being actually relevant.

Enrich the query with pre-extracted structured signals before the retrieval step. The model gets two representations of the question: the raw text and a structured interpretation of what it is actually asking for.

**In practice:** A resume generation call receives three inputs: the raw job description, the full profile bank, and a pre-extracted signals object (`required_skills`, `preferred_skills`, `keywords`, `seniority_level`, `company_type`, `core_competencies`). The signals are the structured interpretation of the JD. The model uses them to focus its bullet selection — it knows the job emphasizes AI transformation and change management leadership before it starts reading through accomplishment bullets. Without the signals, the model must simultaneously parse the JD for intent and select bullets in the same pass. Separating those two tasks makes each one more reliable.

### 4. Use LLM judgment for retrieval when semantic nuance matters

Standard RAG retrieves by vector similarity — a mathematical measure of how close the query and chunk embeddings are in vector space. This works for surface-level semantic matching. It fails when relevance requires judgment: weighing competing factors, understanding that a technically similar piece of content is not the right choice for this specific context, recognizing domain-specific priorities the user hasn't stated explicitly.

For retrieval tasks that require contextual judgment, use the LLM as the retriever. Send the structured corpus and the enriched query and ask the model to select the most relevant items. This costs more tokens than vector search, so it is best suited for corpora that are structured and scoped — not large, open-ended document collections.

**In practice:** A resume generation system asks Claude to select the 3–5 most relevant accomplishment bullets per role given the job signals. A vector search might surface a "managed a $7M project budget" bullet for a change management role because dollar amounts appear in both. Claude reading the extracted signals (`core_competencies: ["change management", "AI transformation"]`) understands that a bullet about leading an AI-enabled workforce transformation is more relevant — even though it may be less similar by vector distance. The judgment required (domain context, signal weighting, role fit) exceeds what cosine similarity can provide.

### 5. Build attribution into generation outputs

Users of AI-generated content in high-stakes domains need to trust what they're reading. Trust requires transparency: what information was used to generate this, and why was it chosen. Without a retrieval record, there is no way for a user to verify or audit the output — and no way for a developer to debug it when quality degrades.

Design generation prompts to return both the rendered output and a structured record of what was selected and why. Store both. Surface the selection record to users when trust is at stake.

**In practice:** A resume generation call returns two fields: `rendered_html` (the resume) and `selected_components` (a structured record of which bullets were chosen per company, which summary variant was used, which skills were included, and the rationale for each decision). Both are stored in the database. Users can audit exactly what was selected from their profile and why — building trust in an output that directly affects their career. When output quality is wrong, the selection record shows immediately whether the problem was in retrieval (wrong bullets chosen) or generation (bullets were right, rendering was wrong).

---

## Decision Checklist

Run through this when designing any LLM-integrated feature. Each question maps to a failure mode that shows up in production.

**LLM call design:**
- [ ] Does each call have a single, focused objective? Or am I asking the model to do two distinct things at once?
- [ ] If this output will be shown to users as fact, is there an explicit no-fabrication constraint in the prompt?
- [ ] Is `max_tokens` set deliberately, with expected output size in mind — not set arbitrarily?
- [ ] Is this prompt version-controlled? Have changes been tested across multiple samples before deploying?
- [ ] If the output must be structured (JSON, specific schema), is the exact schema specified in the prompt?

**Data & retrieval architecture:**
- [ ] Are the indexing phase (building/storing the corpus) and retrieval phase (using it) separated? Do they run on different cadences?
- [ ] Is every piece of corpus content structured with clear attribution, or is content from different sources blending together?
- [ ] Is the query enriched with pre-extracted structured signals, or is raw user input going directly to retrieval?
- [ ] Does the retrieval step require contextual judgment? If so, is LLM-as-retriever the right approach over vector similarity alone?
- [ ] Can the user see what content was used to generate the output? Do they need that visibility to trust it?

---

## Applying This in Your CLAUDE.md

The `project-CLAUDE.md` template includes an **AI Feature Design Rules** section. When your project has LLM-integrated features, populate that section with the rules relevant to your design. Claude Code reads it at session start and applies these constraints automatically when building — without you re-explaining them each session.

The goal is the same as every other CLAUDE.md rule: document the decision once, prevent the mistake permanently.
