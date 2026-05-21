---
marp: true
theme: default
paginate: true
backgroundColor: #fff
html: true
style: |
  section {
    font-family: 'Segoe UI', Arial, sans-serif;
  }
  h1 {
    color: #2563eb;
  }
  h2 {
    color: #1e40af;
  }
  table {
    font-size: 0.8em;
  }
  .columns {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }
---

<!--
MERMAID SETUP:
Option 1: Use marp-cli with mermaid support
  npx @marp-team/marp-cli@latest --html -o presentation.pdf presentation.md

Option 2: Pre-render Mermaid diagrams at https://mermaid.live
  Then replace mermaid code blocks with ![](diagram.png)

Option 3: Use VS Code with "Marp for VS Code" + "Markdown Preview Mermaid Support" extensions
-->

# GPU Infrastructure Scenario Reasoning Agent

## Integrative Industry Synthesis

**Sambasiva Andaluri**
Udacity/Woolf MS in AI Capstone Project | May 2026

---

## The Problem

### GPU Infrastructure is Complex
- **Expensive hardware** often sits at <50% utilization
- **Fragmented monitoring** across the AI lifecycle
- **Compound incidents** require mental synthesis

### The Dashboard Fragmentation Problem
| Layer | Tool | Tracks |
|-------|------|--------|
| Infrastructure | Prometheus/Grafana | GPU util, memory, thermals |
| Training | W&B, MLflow | Loss curves, hyperparams |
| Inference | Custom metrics | Latency, throughput, SLAs |
| Agentic AI | LangSmith, traces | Tool calls, token usage |

<!--
SPEAKER NOTES:
- GPU hardware expensive → billions wasted at <50% utilization
- Key insight: EACH LAYER has its own dashboard
  - Infra team watches Prometheus
  - ML engineers watch Weights & Biases
  - Platform team watches inference metrics
  - AI engineers watch agent traces
- Problem: NO SINGLE VIEW connects them
- During incidents, operators alt-tab between 4 dashboards
- My synthesis: ONE agent that reasons across ALL layers
-->

---

# The Solution

## Scenario Reasoning Agent

An LLM-powered assistant that:

1. Accepts **natural language** what-if questions
2. **Decides which tools** are relevant (no hardcoded rules)
3. **Tools wrap models** → invoke them → return structured data
4. Reports **confidence levels** (R², MAE) and limitations

### Example Query
> "Traffic is spiking AND we lost 2 GPU nodes. It's 2PM. What do we do?"

<!--
SPEAKER NOTES:
- Natural language interface → operators don't write code
- LLM uses OpenAI function calling to SELECT tools
- Key architecture point: Tools WRAP models
  - predict_latency() wraps ML findings
  - forecast_demand() wraps PyTorch Transformer
  - analyze_incident() wraps knowledge base
- Tool invokes model → gets prediction → returns to agent
- Agent synthesizes ALL tool outputs into one response
- Confidence from actual model metrics, not hallucinated
-->

---

# Architecture

<!-- Generate from diagrams.md using mermaid.live -->
<img src="images/architecture.png" width="80%">

**Flow:** User Question → LLM decides tools → Tools invoke models → LLM synthesizes → Response with confidence

<!--
SPEAKER NOTES:
- LLM is the ORCHESTRATOR, not a hardcoded router
- Each tool is a WRAPPER around a model or knowledge base
- Tool execution: extracts params → calls model → formats output
- Example flow for compound scenario:
  1. LLM parses "traffic spike + hardware failure + 2PM"
  2. Decides: need latency + demand + incident tools
  3. Each tool invokes its underlying model
  4. LLM receives 3 structured outputs
  5. Synthesizes into unified recommendation
- No if/else in code → LLM reasoning decides routing
-->

---

# Prior Project Integration

**4 projects integrated → 3 callable tools + 1 orchestration pattern**

| Project | Integration | Tool |
|---------|-------------|------|
| **ML Latency Predictor** | SHAP findings (r=0.39) | `predict_latency()` |
| **DL Demand Forecaster** | Actual PyTorch model | `forecast_demand()` |
| **AIOps Incident Response** | Knowledge base + safeguards | `analyze_incident()` |
| **GenAI Advisor** | LLM orchestration pattern | *(embedded in agent)* |

<!--
SPEAKER NOTES:
- This is TRUE synthesis, not just code merging
- Each tool WRAPS its project's model/findings:
  - predict_latency: uses SHAP insight that rolling_latency correlates r=0.39 with load
  - forecast_demand: LOADS actual PyTorch Transformer model file
  - analyze_incident: searches actual knowledge base JSON
- GenAI contributes the PATTERN (function calling), not a tool
- Key: tools return R² and MAE so agent reports confidence
- Mixed approach: actual model (DL) vs analytical model (ML)
  - XGBoost had version incompatibility → used findings instead
  - This is pragmatic engineering, not a failure
-->

---

# Live Demo

## → Switch to Jupyter Notebook (Scenario 4)

**Query:**
> "Traffic is spiking AND we just lost 2 GPU nodes to hardware failures. It's 2PM on a Tuesday. What do we do?"

**Watch for:**
1. LLM calls **all 3 tools** (it decides, no hardcoding)
2. Parameters extracted automatically from natural language
3. Each tool invokes its model → returns structured data + R²
4. Final synthesis combines insights with confidence levels

<!--
SPEAKER NOTES:
- HAVE NOTEBOOK READY with Scenario 4 cell queued
- Narrate as it runs:
  - "Watch the tool calls appear..."
  - "LLM extracted traffic_multiplier=2.0 from 'spiking'"
  - "hour=14 from '2PM'"
  - "alert_type='hardware failure' from 'lost 2 GPU nodes'"
- Point out: each tool WRAPS a model
  - predict_latency → applies SHAP findings
  - forecast_demand → runs actual PyTorch inference
  - analyze_incident → searches knowledge base
- Final output: unified recommendation, not 3 separate answers
- Highlight R² values: 0.573 (moderate), 0.962 (high)
-->

---

# Live Demo - Sequence

<!-- Generate from diagrams.md -->
<img src="images/demo_sequence.png" width="80%">

<!--
SPEAKER NOTES:
- This diagram shows the ACTUAL execution flow
- User question → LLM planning → parallel tool calls → synthesis
- Key point: tools run INDEPENDENTLY
  - Each wraps its own model
  - Each returns structured JSON with metrics
- LLM does TWO things:
  1. PLANNING: which tools to call (function calling)
  2. SYNTHESIS: combine outputs into coherent response
- No orchestration code decides routing → pure LLM reasoning
-->

---

# Tool Outputs Example

### predict_latency()
```json
{
  "predicted_latency_seconds": 34.75,
  "will_violate_sla": true,
  "model_R2": 0.573,
  "insight": "At 2x traffic, latency increases by ~9.8s"
}
```

### forecast_demand()
```json
{
  "forecast_mean": 10200,
  "model_R2": 0.962,
  "temporal_insight": "Hour 14 is peak (high demand expected)"
}
```

<!--
SPEAKER NOTES:
- Each tool returns STRUCTURED data, not free text
- R² included in EVERY response → agent reports confidence
- predict_latency: R²=0.573 → moderate confidence
  - "I trust this, but 43% variance unexplained"
- forecast_demand: R²=0.962 → high confidence
  - Transformer model performing well
- will_violate_sla: boolean flag for decision-making
- Insights are human-readable explanations
- Agent synthesizes these → doesn't just concatenate
-->

---

# Failure Case

## What the System CAN'T Do

**Scenario:** "GPU utilization slowly dropped from 60% to 45% over a month. No alerts."

| Tool | What It Needs | Why It Can't Help |
|------|---------------|-------------------|
| predict_latency | A request to analyze | No specific request here |
| forecast_demand | A traffic spike | Demand is steady/declining |
| analyze_incident | An alert to triage | No alert fired |

**The Gap:** Tools are EVENT-driven. They can't detect gradual drift.

<!--
SPEAKER NOTES:
- I INTENTIONALLY included this failure case
- Shows intellectual honesty and self-awareness
- All 3 tools are designed for EVENTS:
  - Spike, failure, alert = events
  - Slow drift over weeks = NOT an event
- Why this matters: real ops has slow degradation
  - Memory leaks, disk filling, config drift
- Future fix: add detect_trend() tool
  - Statistical process control on time-series
  - Detect when metric crosses control limits
- Key point: knowing limits is as important as capabilities
-->

---

# Failure Case - Diagram

<!-- Generate from diagrams.md -->
<img src="images/failure_case.png" width="80%">

**Future Fix:** Add `detect_trend()` using statistical process control.

<!--
SPEAKER NOTES:
- Diagram shows tools returning "no actionable data"
- Agent can't synthesize if tools have nothing to report
- This is a CAPABILITY GAP, not a bug
- Future improvement: detect_trend() tool would:
  - Query Prometheus for 30-day metrics
  - Apply control charts (Shewhart, CUSUM)
  - Detect when trend crosses limits
- Shows I understand system boundaries
-->

---

# Ethical Considerations

## 1. Automation Bias
- LLMs sound confident even when wrong
- **Mitigation**: Report R²/MAE/Confidence scores in every response

## 2. Accountability Gap
- Multiple tools contribute - who's responsible?
- **Mitigation**: Full reasoning chain for auditability

## 3. Human Oversight
- High-severity actions (P1/P2) require approval
- **Mitigation**: System is advisory, not autonomous

<!--
SPEAKER NOTES:
- Automation bias: LLMs generate fluent text → operators may over-trust
  - Fix: every response shows R², MAE, confidence level
  - Operators can calibrate: "R²=0.57 → take with grain of salt"
- Accountability: if 3 tools contribute and advice is wrong, who's liable?
  - Fix: full reasoning chain logged and auditable
  - Can trace back: "this came from latency tool, which used SHAP finding X"
- Human oversight: AIOps safeguards require human approval for P1/P2
  - System RECOMMENDS, humans DECIDE
  - Never autonomous for high-severity actions
- These align with responsible AI frameworks
-->

---

# Tradeoffs

| Decision | Tradeoff |
|----------|----------|
| **LLM-based planning** | Flexibility vs. determinism |
| **Mixed model loading** | Pragmatism vs. purity |
| **Transparency** | Auditability vs. conciseness |
| **Tool composition** | Modularity vs. integration depth |

<!--
SPEAKER NOTES:
- LLM planning: handles novel scenarios, but less predictable than rules
  - Could add guardrails for critical paths
- Mixed model loading: PyTorch worked, XGBoost had version issues
  - Pragmatic: used findings analytically when model wouldn't load
  - Not a failure → two valid integration patterns
- Transparency: every tool call logged, but verbose output
  - Could add summary mode for ops vs. detailed mode for debugging
- Tool composition: each tool independent → easy to add/remove
  - But: tools don't share state, can't build on each other's output
- These are DESIGN DECISIONS, not accidents
-->

---

# Key Metrics

| Component | Metric | Confidence |
|-----------|--------|------------|
| ML Latency Predictor | R²=0.573, MAE=8.52s | Moderate |
| DL Demand Forecaster | R²=0.962, MAE=1050 | High |
| AIOps KB | 11 issues indexed | N/A |

### Model Loading Status
- DL Forecaster: **Actual PyTorch model** loaded
- ML Predictor: **Analytical model** (XGBoost version issues)
- AIOps: **Knowledge base** loaded (JSON)

<!--
SPEAKER NOTES:
- MEMORIZE THESE NUMBERS - mentor will likely ask
- ML R²=0.573 → 57% variance explained, 43% unexplained
  - Moderate confidence, useful but not definitive
  - MAE=8.52s → predictions off by ~8.5 seconds on average
- DL R²=0.962 → 96% variance explained
  - High confidence, Transformer performing well
  - MAE=1050 → ~1050 requests/5min error
- Model loading: honest about what's running
  - PyTorch loaded fine → actual inference
  - XGBoost had pickle version mismatch → used findings analytically
  - Both approaches valid for synthesis
-->

---

# Professional Relevance

## Direct Application
- Oracle Cloud Infrastructure - GPU cluster management
- Daily challenges: latency prediction, capacity planning, incident response

## Skills Demonstrated
- **System design**: Composing specialized tools into workflows
- **ML integration**: Model findings as callable functions
- **Responsible AI**: Confidence propagation, human oversight
- **Cross-domain synthesis**: ML + DL + GenAI + Agentic

<!--
SPEAKER NOTES:
- Direct relevance to my OCI role
  - Manage GPU clusters, deal with these exact scenarios
  - This pattern could extend to network, storage, database ops
- Skills demonstrated map to industry needs:
  - System design: real AI systems = multiple models orchestrated
  - ML integration: not just training models, but USING them in systems
  - Responsible AI: knowing when to trust predictions, when to escalate
  - Cross-domain: rare to find people who span ML + systems + ethics
- This positions for AI platform engineering roles
-->

---

# Future Improvements

1. **Trend Detection**
   - Statistical process control for gradual degradation

2. **Live Telemetry**
   - Connect to Prometheus/Grafana

3. **Feedback Loop**
   - Track outcomes to calibrate confidence

4. **XGBoost Loading**
   - Resolve version compatibility

<!--
SPEAKER NOTES:
- Trend detection: addresses the failure case
  - Add detect_trend() tool with control charts
- Live telemetry: currently uses simulated scenarios
  - Production: pull real metrics from Prometheus
  - Tools would query actual cluster state
- Feedback loop: calibration over time
  - "We followed recommendation X, outcome was Y"
  - Adjust confidence based on track record
- XGBoost: engineering task, not research
  - Re-train with current xgboost version
  - Or export model as ONNX for portability
- These are CONCRETE next steps, not vague ideas
-->

---

# Summary

## What I Built
A scenario reasoning agent that integrates 4 prior projects via LLM orchestration

## Key Innovation
LLM decides which tools to call - no if/else rules in code

## Honest Limitations
Tools only react to discrete **events** (spikes, failures, alerts).
They can't detect **gradual changes** over weeks/months.
*I demonstrated this failure case to show self-awareness.*

## Responsible Design
Every response includes confidence (R²), full reasoning chain, human approval for critical actions

<!--
SPEAKER NOTES:
- Synthesis, not code merging: NEW orchestration layer
- 4 projects → 3 tools + 1 pattern
- Innovation: LLM reasoning replaces hardcoded routing
  - Same agent handles capacity, reliability, compound scenarios
- Honest about limits: tools are event-driven
  - Failure case shows what system CAN'T do
  - Maturity: knowing limits = knowing capabilities
- Responsible: confidence metrics, auditability, human oversight
- Ready for questions!
-->

---

# Questions?

## Key Numbers to Remember

| Metric | Value |
|--------|-------|
| ML R² | 0.573 |
| DL R² | 0.962 |
| Tools | 3 |
| Scenarios | 5 + 1 failure |

---

### Thank You

**Sambasiva Andaluri**
Udacity/Woolf MS in AI Capstone Project | May 2026
Integrative Industry Synthesis

<!--
SPEAKER NOTES:
- Keep notebook open for code questions
- Ready to demo any scenario
- Key numbers memorized:
  - ML R²=0.573, MAE=8.52s
  - DL R²=0.962, MAE=1050
  - 3 tools, 5 scenarios + 1 failure
- If asked about XGBoost: "version incompatibility, used findings analytically"
- If asked about failure case: "shows self-awareness, trend detection is future work"
- If stuck: "That's a great question, let me think..."
-->
