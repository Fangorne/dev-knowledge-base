# Claude Models

Comparison of available Claude models: characteristics, costs, and use cases.

---

## 1️⃣ Model List

| Model | Version | Context Window | Status |
| --- | --- | --- | --- |
| **Claude 4.7** (Opus) | `claude-opus-4-7` | 200K tokens | 🔴 Retired |
| **Claude 4.6** (Opus) | `claude-opus-4-6` | 200K tokens | ✅ Active |
| **Claude 4.6** (Sonnet) | `claude-sonnet-4-6` | 200K tokens | ✅ Active |
| **Claude 4.5** (Haiku) | `claude-haiku-4-5-20251001` | 200K tokens | ✅ Active |

### Model Family Hierarchy

```text
Opus 4.6     ← Most powerful, versatile, best reasoning
Sonnet 4.6   ← Speed/quality balance, best cost/performance ratio
Haiku 4.5    ← Fast and lightweight, reduced costs
```

---

## 2️⃣ Token Costs

### Pricing by Model (USD per 1M tokens)

| Model | Input | Output | Cache Input* | Cache Output* |
| --- | --- | --- | --- | --- |
| **Opus 4.6** | $15 | $45 | $1.50 | $4.50 |
| **Sonnet 4.6** | $3 | $15 | $0.30 | $1.50 |
| **Haiku 4.5** | $0.80 | $4 | $0.08 | $0.40 |

*Cache: used for repeated requests (prompt caching)

### Cost Estimation by Task

#### Short Document (1,000 tokens input → 500 tokens output)

| Model | Approximate Cost |
| --- | --- |
| Opus 4.6 | $0.0345 |
| Sonnet 4.6 | $0.0045 |
| Haiku 4.5 | $0.0012 |

#### Long Document (50K tokens input → 5K tokens output)

| Model | Approximate Cost |
| --- | --- |
| Opus 4.6 | $1.050 |
| Sonnet 4.6 | $0.165 |
| Haiku 4.5 | $0.060 |

---

## 3️⃣ When to Use Each Model?

### 🔵 Claude Opus 4.6

**Best for**: Complex tasks, advanced reasoning, critical code

#### Use Cases

- **Complex Programming**: System architectures, multi-file refactoring, difficult algorithms
- **Deep Analysis**: Security reviews, code audits, subtle pattern detection
- **Creativity/Writing**: Creative content, long-form writing, nuanced translation
- **Multi-Step Reasoning**: Planning, complex problem decomposition
- **Critical Decisions**: Production code, mission-critical systems

#### Strengths

- Best reasoning and comprehension
- Fewer errors on complex tasks
- Better instruction following

#### Tradeoffs

- **Cost**: ~5.6x more expensive than Sonnet
- Slower response time
- Overkill for simple tasks

#### Example

```text
Task: "Refactor this microservices architecture 
to reduce latency by 40% while maintaining scalability"
→ Opus 4.6: ✅ Recommended
```

---

### 🟢 Claude Sonnet 4.6

**Best Cost/Performance Ratio**: Optimal balance for most cases

#### Use Cases

- **Daily Development**: New features, bug fixes, refactoring
- **Standard Code**: Code generators, completions, improvements
- **Documentation**: README writing, docstrings, comments
- **Testing & QA**: Test writing, quick code reviews
- **Prototyping**: MVP, POC, rapid exploration
- **Moderate Analysis**: Debugging, optimization, simple patterns

#### Strengths (Sonnet)

- **Cost Optimal**: ~1/6 the price of Opus
- Superior speed (~30% faster responses)
- Very good quality for 90% of tasks
- Excellent cost/quality ratio

#### Tradeoffs (Sonnet)

- **Cost Optimal**: ~1/6 the price of Opus
- Superior speed (~30% faster responses)
- Very good quality for 90% of tasks
- Excellent cost/quality ratio

#### Tradeoffs

- Less performant than Opus on very complex reasoning
- Can fail on extremely subtle tasks
- Less nuanced in certain contexts

#### Example

```text
Task: "Add a function to validate email addresses"
→ Sonnet 4.6: ✅ Optimal (fast + cheap)
```

---

### 🟡 Claude Haiku 4.5

**Fastest and Most Economical**: Ideal for lightweight tasks

#### Use Cases

- **Simple Tasks**: Replacements, renames, typo fixes
- **Categorization**: Classification, tagging, simple data extraction
- **Quick Generation**: Slugs, IDs, formatted strings
- **Factual Questions**: Lookups, basic information retrieval
- **Moderation**: Spam detection, flagging, basic checks
- **Fast Loops**: When calling the API 100+ times in succession

#### Strengths (Haiku)

- **Minimum Cost**: ~1/40 the price of Opus
- **Ultra-Fast**: Near-instantaneous responses
- Perfect for loops and repeated calls
- Ideal for real-time interactive tools

#### Tradeoffs (Haiku)

- Limited on reasoning and nuance
- Can hallucinate on complex questions
- Poor understanding of subtle contexts
- Limited performance on complex code

#### Example

```text
Task: "Convert this text to a URL slug"
→ Haiku 4.5: ✅ Perfect (2ms + $0.0008)
```

---

## 4️⃣ Decision Matrix

```text
Quick Decision:

Simple question?
  ├─ YES  → Haiku 4.5
  └─ NO   → Continue...

Standard code/docs?
  ├─ YES  → Sonnet 4.6
  └─ NO   → Continue...

Ultra-complex task (architecture, security, creation)?
  ├─ YES  → Opus 4.6
  └─ NO   → Sonnet 4.6 (default)
```

---

## 5️⃣ Practical Recommendations

### For Claude Code CLI

```bash
# Default (common usage)
claude                 # Uses Sonnet 4.6 by default

# Quick switching
/model haiku          # Switch to Haiku for lightweight tasks
/model sonnet         # Return to Sonnet
/model opus           # Switch to Opus for complex tasks

# Fast mode (Opus only)
/fast                 # Opus with accelerated responses
```

### Strategy by Project Type

| Project Type | Recommended Model | Fallback |
| --- | --- | --- |
| Automation scripts | Haiku | Sonnet |
| Standard development | Sonnet | Opus |
| System design, architecture | Opus | Sonnet |
| Critical/security code | Opus | Sonnet |
| Quick prototypes | Haiku/Sonnet | — |
| Data science / ML | Opus | Sonnet |

### Prompt Caching

- If you send the same large context 3+ times → use **prompt caching**
- Reduces input costs by 90% after the first request
- All models support it

---

## Important Notes

- ✅ **Sonnet by Default**: Best choice for 80% of cases
- 🚀 **Haiku for Volume**: Excellent for loops, monitoring, real-time
- 💎 **Opus for Quality**: When perfection matters more than cost
- 📊 **Token Counting**: Use the `count_tokens()` API to estimate before sending
- 🔄 **Fast Mode**: `/fast` on Opus gives Opus with 30-40% faster responses
- 🎯 **Retirements**: Opus 4.7 is retired — always use Opus 4.6
