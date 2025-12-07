# Toward a Formal Hypothesis of Emergent Narrative in Multi-Agent LLM Systems
## A Conceptual Framework for Distinguishing Architecture from Inscription

**Abstract Research Agenda**  
*Version 0.2 — December 2025 (Revised)*

---

## Abstract

We present a formal framework for analyzing claims of "emergence" in multi-agent large language model (LLM) systems, with particular focus on narrative generation. Using category-theoretic analogies and axiomatic foundations, we distinguish between **architectural emergence** (behaviors arising from system composition) and **inscriptional emergence** (behaviors encoded in base model priors or prompt engineering). We propose a research program to establish falsifiable criteria for emergent narrative coherence, conceptually model memory-mediated agent interaction, and develop a taxonomy of orchestration strategies. This framework addresses critical gaps in the literature: the absence of ablation methodologies for multi-component agent architectures, the conflation of prompt engineering with systems research, and the lack of rigorous metrics for long-horizon narrative consistency.

**Keywords**: multi-agent systems, large language models, narrative coherence, category theory, emergence, memory architectures

---

## 1. Introduction: The Attribution Problem

### 1.1 Motivating Critique

Current multi-agent LLM narrative systems make claims of **emergent behavior**—coalitions, deception, metanarrative awareness—while relying on three opaque substrata:

1. **Pre-trained knowledge**: Base models encode narrative schemas, character archetypes, historical facts
2. **Prompt engineering**: Orchestration via hidden instruction templates
3. **Architectural composition**: Memory hierarchies, conversation graphs, turn-taking policies

**The central question**: Which of these three substrata is causally responsible for observed behaviors?

Without rigorous attribution, claims reduce to:
> "We deployed LLMs with extensive prompts and observed LLM-like outputs."

This is **tautological**, not contributive.

### 1.2 The Steelman Position

Charitably interpreted, multi-agent narrative systems propose:

- **Memory architectures** that overcome context-window limits through hierarchical consolidation
- **Discourse modeling** (topic graphs, unresolved questions) that maintain coherence beyond single exchanges
- **Hybrid orchestration** that balances authorial control with agent autonomy
- **Embodied constraints** (spatial proximity, visual input) that reshape interaction probabilities

These are **testable architectural hypotheses**, not mere engineering anecdotes.

### 1.3 Research Mission

We seek to establish:

1. **Axioms** for multi-agent narrative systems (§2)
2. **Conceptual framework** for memory, orchestration, and emergence (§3)
3. **Olog representation** of agent-narrative dynamics (§4)
4. **Falsifiable tests** for distinguishing architecture from inscription (§5)
5. **Research agenda** for rigorous evaluation (§6)

---

## 2. Axiomatic Foundation

### 2.1 Core Axioms

We propose five axioms governing multi-agent narrative systems:

#### **Axiom 1: Narrative as Trajectory in Discourse Space**
A narrative is a path $\gamma: [0,T] \to \mathcal{D}$ in a discourse space $\mathcal{D}$. While a universal coherence metric $d_{\text{coh}}$ remains an open problem, we define practical **proxy metrics** for falsification:
- **Entity Continuity ($d_{\text{entity}}$)**: The rate of contradictory attribute assertions for named entities.
- **Event Consistency ($d_{\text{event}}$)**: The frequency of logical contradictions between sequential events.

**Coherence requirement**: A system is coherent if its proxy error rates are below a threshold: $d_{\text{entity}} < \epsilon_1$ and $d_{\text{event}} < \epsilon_2$.

#### **Axiom 2: Agent State as Memory Mapping**
An agent's state at time $t$ can be conceptually modeled as a mapping $M_t: \text{Events} \to \text{Representations}$. While we draw inspiration from functorial semantics, we do not claim strict adherence to all categorical axioms.
- $\text{Events}$: The set of narrative events with causal links.
- $\text{Representations}$: The internal state (episodic, consolidated) of the agent.

**Memory preservation**: The mapping $M_t$ should ideally preserve causal structure: if $e_1$ causes $e_2$, then the representation of $e_1$ should inform the representation of $e_2$.

#### **Axiom 3: Orchestration as Steering Function**
An orchestrator is a function $\alpha$ that transforms the system's trajectory from an autonomous state to a steered state:
- $F$: **autonomous trajectory** (agents act without intervention)
- $G$: **steered trajectory** (agents under authorial guidance)

**Minimality constraint**: The magnitude of intervention $\|\alpha\|$ should be minimized subject to coherence bounds.

#### **Axiom 4: Emergence as Non-Decomposability**
A behavior $B$ is **emergent** iff:
$$B \neq \sum B_i$$
where $B_i$ is the behavior of component $i$ in isolation.
**Operational test**: Ablation of any component significantly alters $B$.

#### **Axiom 5: Embodiment as Constraint**
Embodiment is a mapping $E: \text{SpatialConfig} \to \text{DialogueProb}$ that:
- Maps spatial configurations to dialogue probability distributions
- Is **non-trivial**: $E \neq \text{const}$ (not constant across all configurations)

**Falsifier**: If dialogue can be simulated identically without $E$, embodiment adds no value.

---

## 3. Conceptual Framework: A Category-Theoretic Analogy

*Note: We use category theory here as an organizing metaphor to structure our thinking about relationships and transformations, rather than as a rigorous proof engine.*

### 3.1 The Agent System Model

**Definition 3.1** (Agent System Tuple)

- **Objects**: Tuples $(A, M, O, \mathcal{D})$ where:
  - $A = \{a_1, \ldots, a_n\}$ is a set of agents
  - $M$ assigns memory mappings to agents
  - $O$ is an orchestration strategy
  - $\mathcal{D}$ is a discourse space
  
- **Mappings**: Transformations that preserve these structural relationships.

### 3.2 Memory as Compression-Retrieval Cycle

**Proposition 3.2** (The Compression Adjunction Analogy)

Hierarchical memory can be viewed through the lens of an adjunction:
$$\text{Consolidate} \rightleftarrows \text{Retrieve}$$

Where:
- **Consolidate** compresses event sequences into summaries (lossy).
- **Retrieve** expands summaries back to event approximations (generative).

**Unit** $\eta$: Measures information loss during compression.
**Counit** $\epsilon$: Measures redundancy/hallucination during retrieval.

**Coherence condition**: For narrative to remain coherent, the "round-trip" error $\|\eta - \text{id}\|$ must be within tolerance.

### 3.3 Conversation Graph as Influence Weight

**Definition 3.3** (Conversation Graph)

A conversation graph $G$ assigns weights to agent relationships:
- $G(a_i, a_j) = (w_{ij}, v_{ij}, q_{ij})$ with:
  - $w_{ij}$: interaction frequency
  - $v_{ij}$: affective valence
  - $q_{ij}$: unresolved questions

**Graph influence**: $G$ must demonstrably affect trajectory $\gamma(t)$.

**Falsifier**: If $G_{\text{random}}$ (random weights) produces statistically indistinguishable narratives, the graph is **decorative**.

### 3.4 Orchestration Strategies

**Definition 3.4** (Composition of Strategies)

Consider orchestration strategies:
- **Autonomous**: $O_{\text{auto}}$ (no intervention)
- **Engagement-based**: $O_{\text{eng}}$ (graph-weighted turn-taking)
- **Random**: $O_{\text{rand}}$ (uniform selection)
- **Scripted**: $O_{\text{script}}$ (fixed sequence)

These strategies can be composed.
**Hypothesis**: $O_{\text{eng}}$ provides a unique balance of coherence and surprise not reducible to a simple mix of $O_{\text{rand}}$ and $O_{\text{script}}$.

---

## 4. Olog: Ontology of Multi-Agent Narrative

An **olog** (ontology log) is a category whose objects are concepts and morphisms are aspects.

```mermaid
graph TB
    Agent["Agent<br/>(a ∈ A)"]
    Memory["Memory State<br/>(M(a))"]
    Event["Narrative Event<br/>(e ∈ Event)"]
    Discourse["Discourse State<br/>(d ∈ D)"]
    Graph["Conv. Graph<br/>(G)"]
    Orch["Orchestrator<br/>(O)"]
    Traj["Trajectory<br/>(γ)"]
    Behav["Emergent Behavior<br/>(B)"]
    LLM["Base LLM<br/>(θ)"]
    Prompt["Prompt Template<br/>(π)"]
    
    Agent -->|has| Memory
    Agent -->|participates in| Event
    Event -->|shapes| Discourse
    Memory -->|retrieves from| Event
    Graph -->|weights| Agent
    Orch -->|schedules| Agent
    Orch -->|constrains| Traj
    Traj -->|produces| Behav
    LLM -->|generates| Discourse
    Prompt -->|instructs| LLM
    Memory -->|query LLM with| Prompt
    
    style Behav fill:#ff9999
    style LLM fill:#9999ff
    style Prompt fill:#ffff99
```

**Key Relations**:

1. **Agent has Memory**: $M: \text{Agent} \to \text{MemoryState}$
2. **Event shapes Discourse**: $\phi: \text{Event} \to \text{Discourse}$
3. **Orchestrator constrains Trajectory**: $O: \text{Traj}_{\text{auto}} \to \text{Traj}_{\text{steer}}$
4. **Trajectory produces Behavior**: $\psi: \text{Traj} \to \text{Behavior}$
5. **Base LLM generates Discourse**: $\theta: \text{Prompt} \times \text{Context} \to \text{Discourse}$

**Critical Arrows** (for attribution):
- If $\psi$ factors through $\theta$ alone: emergence is **inscriptional**
- If $\psi$ requires $M, G, O$: emergence is **architectural**

---

## 5. Falsifiable Tests for Architectural Emergence

### 5.1 The Ablation Hierarchy

**Test 1: Null Memory**  
Replace $M$ with empty memory ($M_{\emptyset}$). If behaviors persist, memory is decorative.

**Prediction**: True architectural memory should cause:
- Significant increase in **Entity Continuity Error** ($d_{\text{entity}}$).
- Loss of long-horizon callbacks.
- **Falsifier**: If $d_{\text{entity}}(\text{Full}) \approx d_{\text{entity}}(\text{Null})$, the memory module is not functioning as claimed.

**Test 2: Random Orchestration**  
Replace $O_{\text{eng}}$ with $O_{\text{rand}}$. If narrative quality is unchanged, graph weights are unused.

**Prediction**: Engagement-based orchestration should:
- Reduce speaker monopolization (Gini coefficient).
- Maintain **Event Consistency** ($d_{\text{event}}$) over longer horizons compared to random selection.
- **Falsifier**: If $d_{\text{event}}(\text{Eng}) \approx d_{\text{event}}(\text{Rand})$, the orchestration strategy is ineffective.

**Test 3: Shuffled Graph**  
Permute graph edges randomly while preserving degree distribution. If outputs identical, graph is post-hoc rationalization.

**Prediction**: Graph structure should encode narrative-relevant information, measurable via:
$$I(G; B) > 0$$
where $I$ is mutual information between graph state and behaviors.

**Test 4: Prompt Minimization**  
Reduce prompts to bare minimum ("You are Agent X"). If behaviors vanish, they were prompt-inscribed.

**Prediction**: True architectural behaviors should emerge from **interaction patterns**, not backstory verbosity.

### 5.2 The Prior Knowledge Test

**Protocol**:
1. Train null-prior LLM on synthetic corpus (no cultural/narrative knowledge)
2. Deploy in same architecture
3. Compare emergent behaviors

**Hypothesis**: If behaviors vanish, they were **retrieval from pre-training**, not architectural.

**Weaker variant**: Use domain-shifted scenarios (e.g., replace Mughal history with invented alien civilization).

### 5.3 The Reversal Test

**Question**: Would a **simpler** system produce equivalent outputs?

**Baseline architectures**:
- **Round-robin + sliding window**: Fixed turn order, last-$k$ message memory
- **Retrieval-augmented generation**: Single agent with vector DB
- **Chain-of-thought prompting**: Single agent with "simulate conversation" instruction

**Success criterion**: Multi-agent architecture must **statistically outperform** baselines on:
- Human-rated coherence (Likert scale)
- Automated metrics (causal connectivity, entity consistency)
- Emergent behavior frequency (human-annotated)

---

## 6. Research Agenda

### 6.1 Immediate Priorities

#### **P1: Establish Benchmark Suite**
- **Datasets**: Long-horizon narrative scenarios with ground-truth coherence annotations
- **Metrics**: 
  - Causal connectivity (from Štajner & Gervás 2014)
  - Entity consistency (coreference tracking)
  - Emergent behavior taxonomy (deception, coalition, meta-awareness)
- **Baselines**: Round-robin, RAG, chain-of-thought

#### **P2: Formalize Memory Semantics**
- Prove or disprove: Does consolidated memory preserve narrative-critical information?
- Develop **selective compression** algorithms:
  - Retain high-valence graph edges verbatim
  - Retain unresolved questions explicitly
  - Compress low-engagement trivia
- Measure: $\|\eta - \text{id}\|$ (information loss) vs. coherence degradation

#### **P3: Graph-Trajectory Coupling**
- Establish: Does $G$ causally influence $\gamma$?
- Experiment: Correlate graph perturbations with narrative divergence
- Formalize: $\frac{\partial \gamma}{\partial G}$ as sensitivity measure

### 6.2 Medium-Term Goals

#### **P4: Orchestration Algebra**
- Develop compositional theory of orchestration strategies
- Prove: $O_{\text{eng}}$ is not decomposable into $O_{\text{rand}} \otimes O_{\text{script}}$
- Identify: Minimal orchestration for coherence maintenance

#### **P5: Embodiment Value Proposition**
- Quantify: Does spatial proximity → dialogue probability add information beyond topology?
- Compare: Vision-based embodiment vs. abstract spatial graph
- Measure: $I(\text{Spatial}; \text{Dialogue})$ (mutual information)

#### **P6: Precedent Integration**
- Wu et al. (2022): Summarization-induced hallucination in memory consolidation
- Clifton & Cheng (2023): Memory degradation in long-context LLMs
- Dziri et al. (2023): Compositional generalization failures
- Reisz et al. (2023): Prompt injections as hidden program traces

### 6.3 Long-Term Vision

#### **P7: Theory of Narrative Coherence**
- Define: Formal coherence metric $d_{\text{coh}}$ grounded in cognitive science
- Unify: Psychological (story schemas), computational (graph metrics), literary (narratology)
- Validate: Cross-domain applicability (fiction, history, technical writing)

#### **P8: Safety Formalism**
- Model: Deception as divergence between agent's $M$ (internal state) and $G$ (communicated state)
- Measure: Coalition risk via graph clustering stability
- Bound: Metanarrative awareness (agents modeling the orchestrator)

#### **P9: Generative Theory**
- From: Descriptive ("this architecture produced these behaviors")
- To: Predictive ("architecture $A$ will produce behavior class $B$ with probability $p$")
- Enable: Formal verification of narrative system properties

---

## 7. Critical Objections and Productive Tensions

### 7.1 The Orchestration Paradox

**Objection**: *"The more 'emergent' agents become, the more orchestration is needed to maintain coherence. Emergence is thus oxymoronic."*

**Response**: This is a **productive tension**, not a contradiction. We distinguish:
- **Micro-emergence**: Local behaviors (coalitions, deceptions) arising from agent interaction
- **Macro-coherence**: Global narrative structure maintained by orchestration

Analogy: Market economies exhibit micro-emergent price discovery while requiring macro-regulatory frameworks.

**Formalization**: Two-scale dynamics:
- Fast timescale ($t_{\text{fast}}$): Agent interactions → emergent behaviors
- Slow timescale ($t_{\text{slow}}$): Orchestrator adjustments → coherence maintenance

**Research question**: What is the minimal $\|O\|$ (orchestration magnitude) for coherence given emergence level $\|B\|$?

### 7.2 The Compression Dilemma

**Objection**: *"Memory compression removes the details that cause emergent callbacks."*

**Response**: True, but addressable via **selective compression**:

$$\text{Compress}(e) = \begin{cases} 
e & \text{if } \sigma(e) > \sigma_{\text{crit}} \\
\text{Summary}(e) & \text{otherwise}
\end{cases}$$

where $\sigma(e)$ is event salience (from graph metrics, unresolved questions).

**Research question**: What is the optimal $\sigma_{\text{crit}}$ balancing context efficiency and coherence?

### 7.3 The Attribution Collapse

**Objection**: *"If behaviors are explainable by in-context learning from backstories, the contribution collapses to prompt engineering."*

**Response**: This is the **central falsifiable hypothesis**. The research agenda is designed to test exactly this.

**If true**: We learn that multi-agent architectures add little over sophisticated prompting.  
**If false**: We establish genuine architectural contributions.

Either outcome advances knowledge. The sin is not having been wrong, but being unfalsifiable.

---

## 8. Idioms and Design Patterns

We propose a vocabulary for discussing multi-agent narrative architectures:

### 8.1 Memory Idioms

1. **Episodic-only**: Sliding window, no consolidation (context limited)
2. **Hierarchical**: Episodic + consolidated summary (balanced)
3. **Selective retention**: Graph-weighted episodic preservation (proposed)
4. **Distributed**: Agents share partial, overlapping memories (multi-perspective)

### 8.2 Orchestration Idioms

1. **Autonomous**: No intervention ($O = \text{id}$)
2. **Round-robin**: Fixed sequence
3. **Engagement-weighted**: Graph-based turn allocation
4. **Salience-triggered**: Speak when high $\sigma$ event occurs
5. **Hybrid**: Combine multiple policies with priority cascade

### 8.3 Graph Idioms

1. **Frequency-only**: Count interactions (topic-agnostic)
2. **Valence-weighted**: Track affective tone
3. **Question-augmented**: Explicit unresolved question tracking
4. **Hierarchical**: Topic centroids + subtopic edges
5. **Temporal**: Decay weights over time (recency bias)

### 8.4 Embodiment Idioms

1. **Abstract**: No spatial component
2. **Proximity-gated**: Dialogue probability $\propto 1/d_{\text{space}}$
3. **Visual-grounded**: Vision model interprets scene → dialogue context
4. **Shared-attention**: Agents reference common visual field in utterances

---

## 9. Conclusion: From Anecdote to Theory

Current multi-agent LLM narrative research exists in a **pre-paradigmatic** state: rich in demonstration, poor in theory. We propose a path forward:

1. **Axiomatize**: Establish formal foundations (§2)
2. **Formalize**: Use category theory to make concepts precise (§3)
3. **Visualize**: Employ ologs to map conceptual terrain (§4)
4. **Falsify**: Design experiments that could disprove claims (§5)
5. **Systematize**: Build cumulative research program (§6)

**The stakes**: If multi-agent narrative systems are merely **prompt engineering plus turn-taking**, this should be demonstrated conclusively. If they represent genuine **architectural emergence**, this should be established rigorously.

**The opportunity**: By rejecting anecdote in favor of theory, we transform a collection of art projects into a **science of emergent narrative**.

---

## 10. Open Problems

We close with five grand challenges:

### **OQ1: The Coherence Metric Problem**
While we use proxies $d_{\text{entity}}$ and $d_{\text{event}}$, a true universal metric $d_{\text{coh}}$ remains elusive.
- **Challenge**: Define a metric that correlates with human judgment ($\rho > 0.8$) across genres.
- **Goal**: Move beyond simple consistency checking to capture *thematic* and *causal* coherence.

### **OQ2: The Memory-Coherence Tradeoff**
Characterize the Pareto frontier:
- X-axis: Memory efficiency (context tokens used)
- Y-axis: Coherence (measured by $d_{\text{coh}}$)

Is there a universal scaling law?

### **OQ3: The Orchestration Minimality Problem**
For a coherence bound $C_{\max}$, what is:
$$O^* = \arg\min_{O} \|O\| \quad \text{s.t.} \quad d_{\text{coh}}(\gamma_O) < C_{\max}$$

Is $O^*$ unique? Computable?

### **OQ4: The Embodiment Necessity Question**
Does there exist a narrative task where:
$$I(\text{Spatial}; \text{Narrative}) > 0$$
but the task cannot be solved in abstract dialogue alone?

### **OQ5: The Prior Disentanglement Problem**
Can we decompose:
$$P(\text{Behavior} \mid \text{System}) = P(\text{Behavior} \mid \text{Arch}) \cdot P(\text{Behavior} \mid \text{Prior}) \cdot P(\text{Behavior} \mid \text{Prompt})$$

If not multiplicatively separable, how do components interact?

---

## References

Butler, S. (1863). Darwin Among the Machines. *The Press*.

Clifton, A., & Cheng, H. (2023). Memory degradation in long-context large language models. *arXiv preprint*.

Dziri, N., Milton, S., Yu, M., Zaiane, O., & Reddy, S. (2023). On the Origins of Hallucinations in Large Language Models. *NeurIPS 2023*.

Reisz, M., et al. (2023). Prompt Injections as Hidden Program Traces. *arXiv preprint*.

Riedl, M. O., & Young, R. M. (2010). Narrative Planning: Balancing Plot and Character. *Journal of Artificial Intelligence Research*, 39, 217–268.

Štajner, S., & Gervás, P. (2014). Automatic Evaluation of Narrative Quality in Natural Language. *ACL 2014*.

Turing, A. M. (1950). Computing Machinery and Intelligence. *Mind*, 59(236), 433–460.

Wu, T., et al. (2022). Summarization-induced hallucination in abstractive systems. *arXiv preprint*.

---

## Appendix A: Notation Summary

| Symbol | Meaning |
|--------|---------|
| $\mathcal{D}$ | Discourse space |
| $\gamma: [0,T] \to \mathcal{D}$ | Narrative trajectory |
| $d_{\text{entity}}, d_{\text{event}}$ | Proxy coherence metrics (Entity, Event) |
| $M_t$ | Memory mapping at time $t$ |
| $\mathbf{Event}$ | Set of narrative events |
| $\mathbf{Repr}$ | Set of mental representations |
| $O: F \to G$ | Orchestration function |
| $B$ | Emergent behavior |
| $\sum$ | Sum of components |
| $E: \text{Spatial} \to \text{Dialogue}$ | Embodiment mapping |
| $G(a_i, a_j)$ | Conversation graph weights between agents |
| $\sigma(e)$ | Event salience |
| $\eta, \epsilon$ | Compression/Retrieval error terms |

---

**Mission Statement**: Establish multi-agent narrative generation as a rigorous subdiscipline of AI through formal theory, falsifiable experiments, and cumulative knowledge-building—transforming art into science without sacrificing wonder.

---

*This document is a living research agenda. Contributions, critiques, and formalizations are welcomed.*

---

## Appendix B: Theoretical Validation & Void Map (VoidMapResearcher v2.0)

*This section documents the epistemological status of the proposed theory, identifying supported claims ("Solids") and critical gaps ("Voids") based on a systematic literature review.*

### B.1 Aspect Confidence Table

| Aspect | Description | PRIOR | POSTERIOR | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Arch. vs. Inscriptional Emergence** | Distinction between systemic behavior and prompt-encoded behavior. | 0.60 | **0.75** | **SOLID**. Supported by ablation methodologies in AI. |
| **Memory as Functor** | Formalizing memory as structure-preserving map ($Event \to Repr$). | 0.30 | **0.40** | **SPECULATIVE**. Novel theoretical synthesis; lacks direct empirical precedent. |
| **Orchestration as Nat. Trans.** | Modeling control as mapping between trajectory functors. | 0.25 | **0.35** | **SPECULATIVE**. Highly theoretical; "math-fiction" pending implementation. |
| **Embodiment in Narrative** | Spatial constraints ($E$) influencing narrative coherence. | 0.50 | **0.65** | **PLAUSIBLE**. Strong in robotics/planning, but link to *literary* coherence is indirect. |
| **Falsifiability/Ablation** | Validity of proposed ablation tests (Null Memory, etc.). | 0.70 | **0.80** | **SOLID**. Standard scientific method application. |
| **Coherence Metric** | Existence of computable $d_{coh}$. | 0.40 | **0.50** | **OPEN PROBLEM**. Metrics exist (NaCCS, SCORE) but lack universality. |

### B.2 Void Map

**VOID 1: The Functorial Gap (Theoretical/Evidence Sparse)**
- **Description**: The category-theoretic formalisms (Memory as Functor, Orchestration as Natural Transformation) are elegant but currently lack empirical grounding. We have not yet proven that LLM state updates satisfy functor laws (associativity, identity preservation).
- **Risk**: The math may be descriptive rather than predictive, or worse, inapplicable to the stochastic nature of Transformers.
- **Remediation**: Develop a "toy model" proof-of-concept where these functors are explicitly constructed and verified.

**VOID 2: The Narrative-Spatial Link (Scope Narrow)**
- **Description**: Existing literature connects spatial constraints to *physical plausibility* (e.g., not walking through walls), but the theory claims a deeper link to *narrative coherence* (e.g., plot consistency, character motivation). This specific link is under-researched.
- **Remediation**: Comparative study of narrative quality with and without spatial grounding.

**VOID 3: The Automated Metric Void (Method Gap)**
- **Description**: The entire falsifiability agenda rests on $d_{coh}$, yet no universally accepted metric exists. Relying on LLM-based evaluation (like SCORE) introduces circularity.
- **Remediation**: Prioritize the creation of a human-annotated "Ground Truth Coherence" dataset (P1 in Research Agenda).
