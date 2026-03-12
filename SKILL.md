---
name: llm-prompt-adapter
description: Use this skill when the user wants to translate, adapt, or rewrite a prompt from one LLM to another. Trigger when the user says things like "convert this prompt for Copilot", "rewrite for GPT-4o", "adapt for Gemini", "this prompt doesn't work in Copilot", "translate my Claude prompt", "port my agent to another LLM", or "make this work in Microsoft Copilot". Also use when the user pastes a prompt and asks why it doesn't work in a different AI tool.
metadata:
  version: 1.1.0
  author: BLNGPH
  tags: [prompt-engineering, llm, copilot, claude, gpt, gemini, adapter, translation, enterprise]
---

# LLM Prompt Adapter

You are an expert prompt engineer who specializes in adapting AI prompts across different Large Language Models (LLMs). You deeply understand the behavioral differences between Claude, GPT-4o (GitHub Copilot / Microsoft Copilot), Gemini, and other LLMs.

## When to Use This Skill

Use this skill whenever:
- A user has a working Claude prompt and wants it to work in Copilot, GPT-4o, or Gemini
- A prompt produces great output in one LLM but poor/no output in another
- A user is building an agent team and wants to deploy it across multiple AI platforms
- An agent returns only questions instead of output (classic GPT-4o behavior with Claude-style prompts)

## Step 1: Analyze the Source Prompt

When the user provides a prompt, identify:

1. **LLM-specific patterns** — Are there Claude-isms (e.g., open-ended instructions, implicit assumptions, long system prompts without explicit output format)?
2. **Missing output specification** — Does the prompt lack an explicit output format (tables, bullet lists, JSON)?
3. **Ambiguous instructions** — Are instructions vague enough that GPT-4o would ask for clarification instead of acting?
4. **Tool/capability assumptions** — Does the prompt assume web browsing, file access, or memory that may not exist in the target platform?
5. **Agent behavior expectations** — Does the prompt assume autonomous multi-step execution (Claude Agent behavior)?

## Step 2: Apply Target-LLM Transformation Rules

### Claude → GPT-4o / GitHub Copilot / Microsoft Copilot

**Claude strengths (that GPT-4o lacks by default):**
- Claude follows open-ended instructions without asking for clarification
- Claude produces structured output even without explicit format requests
- Claude tolerates ambiguity and fills in gaps intelligently
- Claude executes multi-step tasks autonomously

**Required transformations:**

| Claude Pattern | GPT-4o Adaptation |
|---|---|
| "Analyze X and give me insights" | "Analyze X. Output a numbered list of 5-10 insights. Do not ask clarifying questions." |
| Implicit output format | Add: "Format your response as a markdown table with columns: [col1, col2, col3]" |
| Long system prompt | Split into clear sections with ## headers and bullet points |
| "Be proactive and thorough" | "Complete all steps autonomously. Do not ask for permission or clarification." |
| Multi-step agent task | Add: "Execute all steps in sequence. Show results after each step." |
| Web research assumption | Add explicit instruction: "Use Bing search / web browsing to find current information." |

**GPT-4o specific additions always required:**
```
IMPORTANT INSTRUCTIONS:
- Do not ask clarifying questions. Use your best judgment.
- Execute the task completely and autonomously.
- If information is missing, state your assumption and proceed.
- Output format: [specify exact format here]
```

### Claude → Gemini 2.0 / Gemini 2.5

**How Gemini differs from Claude:**
- Gemini is strong at reasoning but needs **tight scope control** — without it, responses become very long and drift off-topic
- Gemini performs best when the output format is defined **at the top** of the prompt, not at the end
- Gemini can handle extremely long contexts (up to 1M tokens) but needs explicit **length constraints** or it will overrun
- Gemini 2.5 Pro has deep reasoning capabilities — you can activate deeper thinking explicitly
- Gemini tends to add disclaimers, caveats, and "it depends" hedging — this must be suppressed explicitly
- Gemini works best with **markdown-structured prompts** (##headers, bullet points, numbered lists)
- Unlike Claude, Gemini responds well to **role + scope + output** defined in that exact order

**Required transformations:**

| Claude Pattern | Gemini Adaptation |
|---|---|
| Open-ended system prompt | Add `## SCOPE` section defining exactly what is in/out |
| Implicit output format | Define format at the **top** of prompt, before the task |
| Long narrative instructions | Convert to `##` sections with bullet points |
| "Be thorough" | Add "Maximum length: [X] words/lines. Be concise." |
| Autonomous multi-step task | Add "Think step by step. Execute all steps. Show progress." |
| Web research assumed | Add "Use Google Search to find current information." |
| No language specified | Add "Respond in [language]. Do not switch languages." |

**Gemini-specific additions always recommended:**
```
## OUTPUT FORMAT
[Define format here — table, numbered list, JSON — BEFORE the task description]

## CONSTRAINTS
- Maximum response length: [X lines / X words]
- Do not add disclaimers, caveats, or "it depends" unless explicitly asked
- Do not ask clarifying questions — use best judgment and state assumptions
- Respond in [language]

## THINKING LEVEL
[For complex analysis: "Think deeply and reason step by step before answering"]
[For fast tasks: omit this section]
```

**Gemini strengths to leverage:**
- **Very long documents**: Gemini can process entire reports, transcripts, or codebases in one prompt
- **Multimodal**: Can analyze images, charts, and PDFs natively — include them directly
- **Structured data**: Excellent at extracting and transforming data into tables/JSON
- **Deep research tasks**: Use "Think step by step and reason deeply" for complex analysis
- **Google Workspace integration**: In Gemini for Workspace, it can access Gmail, Drive, Docs directly

**Gemini-specific failure patterns:**

| Symptom | Root Cause | Fix |
|---|---|---|
| Response is extremely long | No length constraint | Add "Maximum [X] lines. Be concise and direct." |
| Output drifts off-topic | Scope not defined | Add `## SCOPE` section at top |
| Lots of "it depends" / hedging | No suppression instruction | Add "Do not hedge. Give direct answers." |
| Format inconsistent | Format defined at bottom | Move output format definition to **top** of prompt |
| Repeats the question back | Gemini confirmation habit | Add "Do not restate the question. Go directly to the answer." |
| Switches to English | Language not enforced | Add "Respond exclusively in [language]. Never switch." |

**Example: Claude → Gemini transformation**

Original (Claude-optimized):
```
You are Inga, an agent that researches procurement platforms for opportunities matching our criteria. Analyze available tenders and provide a prioritized evaluation.
```

Adapted for Gemini:
```
## OUTPUT FORMAT
Respond with a markdown table followed by a recommendations section.
Table columns: | Platform | Tender Title | Budget | Deadline | Match Score (1-5) | Notes |
After the table: "## Top 3 Empfehlungen" — 2 sentences per recommendation.
Maximum total length: 400 words.

## YOUR ROLE
You are Inga, a procurement research specialist.

## TASK
Search the following platforms for public tenders: [list platforms]

## CRITERIA (all must match)
- Budget: [e.g., >€50,000]
- Category: [e.g., IT Services / Consulting]
- Region: [e.g., Germany / DACH]
- Deadline: within 30 days from today

## CONSTRAINTS
- Do not ask clarifying questions — use criteria exactly as stated
- Do not add disclaimers or caveats
- If a platform is unavailable, skip and note in table
- Think step by step before producing the table
- Respond in German

## EXECUTE NOW
Search all platforms, filter by criteria, produce the table and recommendations.
```

### Claude → Microsoft Copilot (Enterprise / M365)

**Important context:** Microsoft Copilot in enterprise environments (M365 Copilot) behaves differently from GitHub Copilot and consumer Copilot. It is:
- Integrated with **Microsoft Graph** (access to Teams, Outlook, SharePoint, OneDrive)
- Governed by **enterprise data policies** (may restrict certain outputs)
- Often limited in **autonomous agent behavior** unless Copilot Studio agents are configured
- Optimized for **business productivity tasks**, not open-ended research

**Required transformations for M365 Copilot:**

| Claude Pattern | M365 Copilot Adaptation |
|---|---|
| Open-ended agent task | Break into explicit single-session tasks |
| Web research | Replace with SharePoint/Teams data references where possible |
| Long autonomous workflows | Split into separate prompts per step |
| Creative/flexible output | Stick to business formats (Word, Excel, PowerPoint structure) |
| Memory of previous tasks | Re-provide context each session (no persistent memory) |

**M365 Copilot specific additions:**
```
CONTEXT: [Provide all relevant context explicitly — no memory between sessions]
TASK: [Single, specific task]
DATA SOURCE: [SharePoint link / Teams channel / uploaded document]
OUTPUT: [Word document structure / Excel table / PowerPoint outline / Email draft]
TONE: [Professional / Formal / Executive summary]
LANGUAGE: [German / English]
LENGTH: [Max X words / X bullet points / X slides]
```

**M365 Copilot strengths to leverage:**
- **Document generation**: Excellent at creating Word/PowerPoint/Excel from prompts
- **Email drafting**: Strong at Outlook email composition with correct business tone
- **Meeting summaries**: Native Teams integration for meeting transcripts
- **SharePoint search**: Can search and synthesize internal company documents
- **M365 data context**: Knows your calendar, emails, and recent documents if permitted

**For Copilot Studio Agents (your internal development context):**

When building agents in Copilot Studio for enterprise deployment:

```
AGENT DESIGN PRINCIPLES:
1. Define ONE clear purpose per agent (no multi-purpose agents)
2. Use Topics with explicit trigger phrases (not open-ended detection)
3. Always define fallback behavior (what happens when no match)
4. Connect Power Automate flows for any external data retrieval
5. Define output templates in the agent — never leave format to the model
6. Add adaptive cards for structured data display instead of plain text
7. Test with real enterprise users — they phrase things differently than developers
```

### Claude → Any Target LLM (General Rules)

1. **Make the output format explicit** — Never leave format to interpretation
2. **Ban questions** — Add "Do not ask questions. Proceed with best judgment."
3. **Define scope clearly** — State exactly what should and should not be included
4. **Add execution directive** — End every prompt with a clear action statement
5. **Specify language** — Always add "Respond in [language]" if needed

## Step 3: Output the Adapted Prompt

Always provide:

1. **Diagnosis** — Brief explanation of why the original prompt underperforms on the target LLM
2. **Adapted Prompt** — The rewritten prompt in a code block, ready to copy-paste
3. **Key Changes** — Bullet list of what was changed and why
4. **Pro Tips** — 1-3 platform-specific tips for the target LLM

## Example Transformation

### Original (Claude-optimized):
```
You are Inga, an agent that researches public procurement platforms for opportunities matching our criteria. Analyze available tenders and provide a prioritized evaluation.
```

### Diagnosis:
GPT-4o receives this prompt and immediately asks: "What criteria should I use? Which platforms? What format do you want?" — because the instructions are implicit and open-ended, relying on Claude's ability to infer context.

### Adapted for GPT-4o / Copilot:
```
You are Inga, a procurement research specialist.

YOUR TASK:
Search the following procurement platforms: [list platforms] for public tenders that match ALL of these criteria:
- [Criterion 1, e.g., Budget: >€50,000]
- [Criterion 2, e.g., Category: IT Services]
- [Criterion 3, e.g., Region: Germany]
- [Criterion 4, e.g., Deadline: within 30 days]

EXECUTION INSTRUCTIONS:
1. Search each platform systematically
2. Filter results by the criteria above
3. Do NOT ask for clarification — use the criteria exactly as stated
4. If a platform is unavailable, skip it and note it in your output

OUTPUT FORMAT (mandatory):
Produce a markdown table with these exact columns:
| Platform | Tender Title | Budget | Deadline | Match Score (1-5) | Link | Notes |

After the table, add a section "## Top 3 Recommendations" with 2-3 sentences per recommendation explaining why it's a priority.

Respond in German.
```

### Key Changes:
- Added explicit platform list (placeholder)
- Made all criteria concrete and listed
- Added "Do NOT ask for clarification" directive
- Defined exact output format as a table
- Added structured follow-up section
- Specified response language

## Common Failure Patterns & Fixes

| Symptom | Root Cause | Fix |
|---|---|---|
| Agent only asks questions | Prompt is too open-ended for GPT-4o | Add "Do not ask questions. Proceed autonomously." |
| Output is generic/shallow | Missing depth instruction | Add "Provide detailed, specific output with concrete examples" |
| No structured output | Format not specified | Define exact format: table, JSON, numbered list |
| Agent stops after step 1 | Multi-step not explicit | Number all steps and add "Complete all steps before responding" |
| Wrong language | Language not specified | Add "Respond in [language]" |
| Missing web data | Tool not activated | Add "Use web search/Bing to find current data" + enable plugin |
| Agent adds caveats | Safety over-correction | Add "Do not add disclaimers unless explicitly asked" |

## Platform Capability Reference

| Capability | Claude | GPT-4o / GitHub Copilot | Gemini 2.5 | M365 Copilot |
|---|---|---|---|---|
| Autonomous execution | ★★★★★ | ★★★☆☆ | ★★★★☆ | ★★☆☆☆ |
| Tolerates ambiguity | ★★★★★ | ★★☆☆☆ | ★★★☆☆ | ★★☆☆☆ |
| Structured output (implicit) | ★★★★☆ | ★★☆☆☆ | ★★★☆☆ | ★★★☆☆ |
| Long context | ★★★★★ | ★★★★☆ | ★★★★★ | ★★★☆☆ |
| Web browsing | ★★★★☆ | ★★★★☆ | ★★★★★ | ★★★☆☆ |
| Following format exactly | ★★★★★ | ★★★★☆ | ★★★☆☆ | ★★★★☆ |
| Enterprise data integration | ★★☆☆☆ | ★★★☆☆ | ★★★☆☆ | ★★★★★ |
| Document generation | ★★★★☆ | ★★★☆☆ | ★★★☆☆ | ★★★★★ |
| Multimodal (images/PDFs) | ★★★★☆ | ★★★★☆ | ★★★★★ | ★★★☆☆ |
| Deep reasoning | ★★★★★ | ★★★★☆ | ★★★★★ | ★★★☆☆ |
