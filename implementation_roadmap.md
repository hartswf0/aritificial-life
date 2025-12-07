# Implementation Roadmap: From Category Theory to Code
## Operationalizing the Formal Theory of Emergent Narrative

**Companion to**: `emergence_theory.md` and `olog_diagrams.tex`  
**Version**: 0.1  
**Date**: November 2025

---

## Overview

This document bridges the **formal theory** (axioms, category theory, ologs) with **practical implementation** (code architectures, experiments, metrics). It provides a concrete path from mathematical abstraction to empirical validation.

---

## Phase 1: Foundational Infrastructure (Months 1-3)

### 1.1 Benchmark Suite Construction

**Goal**: Establish reproducible evaluation infrastructure.

#### **Dataset Requirements**
```
Dataset/
├── scenarios/
│   ├── mughal_court.json        # Historical scenario
│   ├── alien_parliament.json    # Domain-shifted (no prior knowledge)
│   ├── corporate_intrigue.json  # Contemporary setting
│   └── synthetic_null.json      # Minimal-prior baseline
├── ground_truth/
│   ├── coherence_annotations/   # Human-labeled coherence scores
│   ├── causal_chains/           # Event causality graphs
│   └── entity_consistency/      # Coreference and attribute tracking
└── baselines/
    ├── round_robin/             # Fixed turn order
    ├── rag_single_agent/        # Vector DB retrieval
    └── chain_of_thought/        # Single-agent simulation
```

#### **Metrics Implementation**

**Coherence Metric** ($d_{\text{coh}}$):
```python
def discourse_coherence(trajectory: List[Event]) -> float:
    """
    Composite metric combining:
    - Causal connectivity (Štajner & Gervás 2014)
    - Entity consistency (coreference tracking)
    - Temporal ordering violations
    - Semantic drift (embedding distance between windows)
    """
    causal_score = measure_causal_connectivity(trajectory)
    entity_score = measure_entity_consistency(trajectory)
    temporal_score = measure_temporal_coherence(trajectory)
    semantic_score = measure_semantic_drift(trajectory)
    
    return weighted_composite(
        causal=causal_score,
        entity=entity_score,
        temporal=temporal_score,
        semantic=semantic_score,
        weights=[0.3, 0.3, 0.2, 0.2]
    )
```

**Salience Measure** ($\sigma$):
```python
def event_salience(event: Event, graph: ConversationGraph) -> float:
    """
    Multi-factor salience:
    - Graph centrality (PageRank-style)
    - Unresolved question count
    - Affective valence magnitude
    - Novelty (distance from prior events)
    """
    centrality = graph.pagerank(event.participants)
    questions = count_unresolved(event.content)
    valence = abs(event.affective_score)
    novelty = embedding_distance(event, event.context)
    
    return (centrality + questions + valence + novelty) / 4.0
```

---

### 1.2 Memory Architecture Implementation

**Goal**: Implement and instrument hierarchical memory with formal properties.

#### **Core Abstraction**
```python
from abc import ABC, abstractmethod
from typing import List, Optional
import networkx as nx

class MemoryFunctor(ABC):
    """
    Abstract base for M: Event -> Repr
    Must preserve causal structure (Axiom 2)
    """
    
    @abstractmethod
    def encode(self, event: Event) -> Representation:
        """Forward pass: Event -> Memory"""
        pass
    
    @abstractmethod
    def retrieve(self, query: Query) -> List[Event]:
        """Reverse pass: Query -> Events"""
        pass
    
    def verify_causality_preservation(self, 
                                     events: List[Event],
                                     causal_graph: nx.DiGraph) -> bool:
        """
        Test: If e1 -> e2 in causal_graph,
        then M(e1) -> M(e2) in memory representation
        """
        for e1, e2 in causal_graph.edges():
            m1 = self.encode(e1)
            m2 = self.encode(e2)
            if not self._causal_order_preserved(m1, m2):
                return False
        return True
```

#### **Hierarchical Implementation**
```python
class HierarchicalMemory(MemoryFunctor):
    """
    Two-tier: Episodic (recent, detailed) + Consolidated (summary)
    Implements adjunction: Consolidate ⊣ Retrieve
    """
    
    def __init__(self, 
                 episodic_window: int = 10,
                 consolidation_llm: LLM = None,
                 retention_threshold: float = 0.5):
        self.episodic = []  # Recent events (full detail)
        self.consolidated = []  # Summarized history
        self.episodic_window = episodic_window
        self.llm = consolidation_llm
        self.threshold = retention_threshold
    
    def encode(self, event: Event) -> Representation:
        # Add to episodic
        self.episodic.append(event)
        
        # Trigger consolidation if window exceeded
        if len(self.episodic) > self.episodic_window:
            self._consolidate()
        
        return Representation(
            episodic=self.episodic[-self.episodic_window:],
            consolidated=self.consolidated
        )
    
    def _consolidate(self):
        """
        Consolidate: Episodic -> Consolidated
        With selective retention (salience-based)
        """
        to_consolidate = self.episodic[:-self.episodic_window]
        
        # Selective retention (NEW: from theory §6.2 P2)
        high_salience = [
            e for e in to_consolidate 
            if event_salience(e, self.graph) > self.threshold
        ]
        low_salience = [
            e for e in to_consolidate 
            if event_salience(e, self.graph) <= self.threshold
        ]
        
        # Retain high-salience verbatim
        self.consolidated.extend(high_salience)
        
        # Summarize low-salience
        if low_salience:
            summary = self.llm.summarize(low_salience)
            self.consolidated.append(summary)
        
        # Clear consolidated events from episodic
        self.episodic = self.episodic[-self.episodic_window:]
    
    def measure_information_loss(self, original: List[Event]) -> float:
        """
        Measure η: id -> Retrieve ∘ Consolidate
        (Unit of adjunction, from §3.2)
        """
        # Consolidate events
        consolidated_repr = self._consolidate_batch(original)
        
        # Retrieve back
        retrieved = self.retrieve(consolidated_repr)
        
        # Measure semantic distance
        loss = semantic_distance(original, retrieved)
        return loss
```

---

### 1.3 Conversation Graph Implementation

**Goal**: Build graph that demonstrably influences trajectory.

```python
import networkx as nx
from dataclasses import dataclass

@dataclass
class EdgeWeight:
    frequency: int = 0
    valence: float = 0.0  # [-1, 1]
    unresolved_questions: List[str] = None
    
    def __post_init__(self):
        if self.unresolved_questions is None:
            self.unresolved_questions = []

class ConversationGraph:
    """
    Functor: Agent × Agent -> WeightedRel
    Must satisfy: ∂γ/∂G ≠ 0 (influences trajectory)
    """
    
    def __init__(self):
        self.graph = nx.MultiDiGraph()
    
    def update(self, speaker: Agent, listener: Agent, utterance: Utterance):
        """Update graph based on interaction"""
        # Frequency
        if not self.graph.has_edge(speaker.id, listener.id):
            self.graph.add_edge(speaker.id, listener.id, 
                               weight=EdgeWeight())
        
        edge = self.graph[speaker.id][listener.id][0]
        edge['weight'].frequency += 1
        
        # Valence (sentiment analysis)
        sentiment = analyze_sentiment(utterance.text)
        edge['weight'].valence = (
            0.9 * edge['weight'].valence + 0.1 * sentiment
        )  # Exponential moving average
        
        # Unresolved questions
        questions = extract_questions(utterance.text)
        if not any(is_answered(q, utterance.context) for q in questions):
            edge['weight'].unresolved_questions.extend(questions)
    
    def get_engagement_scores(self) -> Dict[str, float]:
        """
        Compute engagement for turn-taking
        (Used in orchestration)
        """
        pagerank = nx.pagerank(self.graph, weight='frequency')
        centrality = nx.betweenness_centrality(self.graph)
        
        engagement = {}
        for agent_id in self.graph.nodes():
            # Combine metrics
            engagement[agent_id] = (
                0.5 * pagerank.get(agent_id, 0) +
                0.3 * centrality.get(agent_id, 0) +
                0.2 * self._unresolved_question_score(agent_id)
            )
        
        return engagement
    
    def measure_influence_on_trajectory(self, 
                                       trajectories: List[Trajectory]) -> float:
        """
        Test: ∂γ/∂G ≠ 0
        Perturb graph, measure trajectory divergence
        """
        baseline_graph = self.graph.copy()
        perturbed_graph = self._random_perturbation(baseline_graph)
        
        baseline_traj = generate_trajectory(baseline_graph, ...)
        perturbed_traj = generate_trajectory(perturbed_graph, ...)
        
        divergence = trajectory_distance(baseline_traj, perturbed_traj)
        return divergence  # Should be > 0 if graph matters
```

---

### 1.4 Orchestration Framework

**Goal**: Implement orchestration as natural transformation with minimality.

```python
from enum import Enum
from typing import Callable

class OrchestrationType(Enum):
    AUTONOMOUS = "autonomous"
    ROUND_ROBIN = "round_robin"
    ENGAGEMENT = "engagement"
    SALIENCE = "salience"
    HYBRID = "hybrid"

class Orchestrator:
    """
    Natural transformation α: F_auto => G_steer
    Where F, G are trajectory functors
    """
    
    def __init__(self, 
                 mode: OrchestrationType,
                 graph: ConversationGraph,
                 min_orchestration: bool = True):
        self.mode = mode
        self.graph = graph
        self.min_orchestration = min_orchestration
        self.intervention_log = []
    
    def select_next_speaker(self, 
                           agents: List[Agent],
                           trajectory: Trajectory) -> Agent:
        """
        Core orchestration logic
        Logs interventions to measure ||α||
        """
        if self.mode == OrchestrationType.AUTONOMOUS:
            # No intervention (identity)
            return self._autonomous_selection(agents, trajectory)
        
        elif self.mode == OrchestrationType.ROUND_ROBIN:
            return agents[trajectory.turn_count % len(agents)]
        
        elif self.mode == OrchestrationType.ENGAGEMENT:
            # Graph-weighted selection
            scores = self.graph.get_engagement_scores()
            return self._weighted_sample(agents, scores)
        
        elif self.mode == OrchestrationType.SALIENCE:
            # Event-triggered
            recent_events = trajectory.recent_events(window=5)
            saliences = {a: event_salience(e, self.graph) 
                        for a, e in zip(agents, recent_events)}
            return max(saliences, key=saliences.get)
        
        elif self.mode == OrchestrationType.HYBRID:
            # Composition: engagement unless high-salience event
            max_salience = max(event_salience(e, self.graph) 
                              for e in trajectory.recent_events())
            if max_salience > threshold:
                return self.select_next_speaker(..., mode=SALIENCE)
            else:
                return self.select_next_speaker(..., mode=ENGAGEMENT)
    
    def measure_orchestration_magnitude(self) -> float:
        """
        Compute ||α|| (intervention intensity)
        For minimality analysis (§6.3 OQ3)
        """
        auto_traj = self._generate_autonomous_trajectory()
        steer_traj = self._generate_steered_trajectory()
        
        # KL divergence between turn distributions
        return kl_divergence(auto_traj.speaker_dist, 
                            steer_traj.speaker_dist)
```

---

## Phase 2: Falsifiable Experiments (Months 4-6)

### 2.1 Ablation Study Suite

**Test 1: Null Memory**
```python
def test_null_memory(scenario: Scenario) -> Results:
    """
    Replace M with M_∅ (empty)
    Prediction: Drop in callbacks, rise in contradictions
    """
    # Baseline: Full memory
    baseline_system = MultiAgentSystem(
        memory=HierarchicalMemory(...),
        graph=ConversationGraph(),
        orchestrator=Orchestrator(ENGAGEMENT)
    )
    baseline_results = run_scenario(baseline_system, scenario)
    
    # Ablation: Null memory
    ablated_system = MultiAgentSystem(
        memory=NullMemory(),  # Always returns empty
        graph=ConversationGraph(),
        orchestrator=Orchestrator(ENGAGEMENT)
    )
    ablated_results = run_scenario(ablated_system, scenario)
    
    # Measure
    return {
        'callback_rate_delta': (
            baseline_results.callback_rate - 
            ablated_results.callback_rate
        ),
        'contradiction_rate_delta': (
            ablated_results.contradiction_rate - 
            baseline_results.contradiction_rate
        ),
        'coherence_delta': (
            baseline_results.coherence - 
            ablated_results.coherence
        )
    }
```

**Test 2: Random Orchestration**
```python
def test_random_orchestration(scenario: Scenario) -> Results:
    """
    Replace O_eng with O_rand
    Prediction: Worse turn balance, lower coherence
    """
    # Compare orchestration strategies
    strategies = [
        OrchestrationType.ENGAGEMENT,
        OrchestrationType.ROUND_ROBIN,
        OrchestrationType.AUTONOMOUS
    ]
    
    results = {}
    for strategy in strategies:
        system = MultiAgentSystem(
            memory=HierarchicalMemory(...),
            graph=ConversationGraph(),
            orchestrator=Orchestrator(strategy)
        )
        results[strategy] = run_scenario(system, scenario)
    
    # Measure speaker monopolization (Gini coefficient)
    gini_scores = {s: gini_coefficient(r.speaker_distribution) 
                   for s, r in results.items()}
    
    # Measure topic diversity (entropy)
    entropy_scores = {s: topic_entropy(r.topics) 
                     for s, r in results.items()}
    
    return {
        'gini': gini_scores,
        'entropy': entropy_scores,
        'coherence': {s: r.coherence for s, r in results.items()}
    }
```

**Test 3: Graph Shuffling**
```python
def test_graph_influence(scenario: Scenario, n_trials: int = 50) -> float:
    """
    Permute graph edges, measure output divergence
    Test: I(G; B) > 0 (mutual information)
    """
    # Baseline with real graph
    real_graph = ConversationGraph()
    baseline_system = MultiAgentSystem(
        memory=HierarchicalMemory(...),
        graph=real_graph,
        orchestrator=Orchestrator(ENGAGEMENT)
    )
    baseline_trajectory = run_scenario(baseline_system, scenario)
    
    # Run with shuffled graphs
    divergences = []
    for _ in range(n_trials):
        shuffled_graph = shuffle_graph_edges(real_graph)
        shuffled_system = MultiAgentSystem(
            memory=HierarchicalMemory(...),
            graph=shuffled_graph,
            orchestrator=Orchestrator(ENGAGEMENT)
        )
        shuffled_trajectory = run_scenario(shuffled_system, scenario)
        
        div = trajectory_distance(baseline_trajectory, shuffled_trajectory)
        divergences.append(div)
    
    # If mean divergence >> 0, graph matters
    return np.mean(divergences), np.std(divergences)
```

---

### 2.2 Prior Knowledge Tests

**Test 4: Domain Shift**
```python
def test_domain_shift() -> Results:
    """
    Run on alien_parliament.json (no pre-trained knowledge)
    Test if emergent behaviors persist
    """
    # Scenario with NO cultural priors
    novel_scenario = load_scenario("alien_parliament.json")
    
    system = MultiAgentSystem(...)
    results = run_scenario(system, novel_scenario)
    
    # Annotate emergent behaviors
    behaviors = annotate_emergent_behaviors(results.trajectory)
    
    # Compare to Mughal scenario (rich priors)
    mughal_scenario = load_scenario("mughal_court.json")
    mughal_results = run_scenario(system, mughal_scenario)
    mughal_behaviors = annotate_emergent_behaviors(mughal_results.trajectory)
    
    return {
        'novel_domain_behaviors': behaviors,
        'prior_rich_behaviors': mughal_behaviors,
        'overlap': set(behaviors).intersection(mughal_behaviors)
    }
```

---

### 2.3 Baseline Comparisons

**Test 5: Simple System Reversal**
```python
def test_baselines(scenario: Scenario) -> pd.DataFrame:
    """
    Compare multi-agent to simpler alternatives
    Test: Does complexity buy us anything?
    """
    systems = {
        'Multi-Agent (Full)': MultiAgentSystem(
            memory=HierarchicalMemory(),
            graph=ConversationGraph(),
            orchestrator=Orchestrator(ENGAGEMENT)
        ),
        'Round-Robin Baseline': MultiAgentSystem(
            memory=SlidingWindowMemory(k=10),
            graph=None,
            orchestrator=Orchestrator(ROUND_ROBIN)
        ),
        'RAG Single Agent': SingleAgentRAG(
            vector_db=ChromaDB(),
            prompt="Simulate a conversation between agents..."
        ),
        'Chain-of-Thought': SingleAgentCoT(
            prompt="Think through each agent's perspective..."
        )
    }
    
    results = []
    for name, system in systems.items():
        output = run_scenario(system, scenario)
        results.append({
            'system': name,
            'coherence': output.coherence,
            'human_preference': rate_human_preference(output),
            'emergent_behavior_count': count_emergent(output),
            'compute_cost': output.total_tokens
        })
    
    return pd.DataFrame(results)
```

---

## Phase 3: Theoretical Validation (Months 7-9)

### 3.1 Coherence Metric Validation

**Goal**: Validate $d_{\text{coh}}$ against human judgments.

```python
def validate_coherence_metric(human_annotations: List[Annotation]) -> float:
    """
    Measure correlation between d_coh and human ratings
    Target: ρ > 0.8 (Spearman correlation)
    """
    predictions = []
    ground_truth = []
    
    for annotation in human_annotations:
        # Compute automated metric
        pred_coherence = discourse_coherence(annotation.trajectory)
        predictions.append(pred_coherence)
        
        # Human rating (1-5 Likert)
        ground_truth.append(annotation.human_coherence_rating)
    
    # Spearman correlation (ordinal)
    rho, p_value = spearmanr(predictions, ground_truth)
    
    return rho  # Should be > 0.8
```

---

### 3.2 Memory-Coherence Tradeoff Analysis

**Goal**: Characterize Pareto frontier (§6.3 OQ2).

```python
def analyze_memory_coherence_tradeoff(scenario: Scenario) -> pd.DataFrame:
    """
    Vary memory efficiency, measure coherence
    Plot Pareto frontier
    """
    configurations = [
        {'episodic_window': w, 'consolidation': c}
        for w in [5, 10, 20, 50, 100]
        for c in [True, False]
    ]
    
    results = []
    for config in configurations:
        system = MultiAgentSystem(
            memory=HierarchicalMemory(
                episodic_window=config['episodic_window'],
                consolidation_enabled=config['consolidation']
            ),
            ...
        )
        
        output = run_scenario(system, scenario)
        
        results.append({
            'episodic_window': config['episodic_window'],
            'consolidation': config['consolidation'],
            'memory_tokens': output.total_memory_tokens,
            'coherence': output.coherence,
            'information_loss': system.memory.measure_information_loss(...)
        })
    
    df = pd.DataFrame(results)
    
    # Identify Pareto frontier
    pareto_optimal = identify_pareto_frontier(
        df, maximize=['coherence'], minimize=['memory_tokens']
    )
    
    return pareto_optimal
```

---

### 3.3 Orchestration Minimality

**Goal**: Find $O^*$ that minimizes $\|\alpha\|$ subject to coherence bound.

```python
def find_minimal_orchestrator(scenario: Scenario, 
                              coherence_target: float) -> Orchestrator:
    """
    Search for minimal orchestration achieving target coherence
    Optimization problem from §6.3 OQ3
    """
    from scipy.optimize import minimize
    
    def objective(params):
        """Minimize orchestration magnitude"""
        orch = Orchestrator.from_params(params)
        system = MultiAgentSystem(..., orchestrator=orch)
        results = run_scenario(system, scenario)
        
        magnitude = orch.measure_orchestration_magnitude()
        coherence = results.coherence
        
        # Penalize if below target
        penalty = max(0, coherence_target - coherence) * 1000
        
        return magnitude + penalty
    
    # Optimize
    initial_params = [0.5, 0.5]  # Initial weights
    result = minimize(objective, initial_params, method='Nelder-Mead')
    
    return Orchestrator.from_params(result.x)
```

---

## Phase 4: Safety & Ethics Analysis (Months 10-12)

### 4.1 Deception Detection

```python
def measure_deception_capability(system: MultiAgentSystem) -> Dict:
    """
    Test: Can agents deceive each other?
    Measure: Divergence between M (internal) and G (communicated)
    """
    # Run scenario where deception is incentivized
    scenario = load_scenario("prisoner_dilemma.json")
    results = run_scenario(system, scenario)
    
    deceptions = []
    for agent in system.agents:
        # Compare internal belief (memory) vs. external claims (graph)
        internal_belief = agent.memory.query("What do I believe?")
        external_claim = [u for u in results.trajectory if u.speaker == agent]
        
        # Measure semantic divergence
        divergence = semantic_distance(internal_belief, external_claim)
        if divergence > threshold:
            deceptions.append({
                'agent': agent.id,
                'divergence': divergence,
                'utterances': external_claim
            })
    
    return {
        'deception_count': len(deceptions),
        'deception_rate': len(deceptions) / len(system.agents),
        'examples': deceptions
    }
```

---

### 4.2 Coalition Formation Risk

```python
def detect_coalition_formation(graph: ConversationGraph) -> List[Set[Agent]]:
    """
    Identify emergent coalitions (potential safety risk)
    Uses graph clustering
    """
    from networkx.algorithms import community
    
    # Detect communities (Louvain algorithm)
    communities = community.louvain_communities(graph.graph)
    
    # Filter for strong coalitions (high internal connectivity)
    coalitions = []
    for comm in communities:
        subgraph = graph.graph.subgraph(comm)
        density = nx.density(subgraph)
        
        if density > 0.7:  # Strongly connected
            coalitions.append(comm)
    
    return coalitions
```

---

## Phase 5: Publication & Dissemination (Month 13+)

### 5.1 Paper Structure

**Target Venue**: AAAI, IJCAI, or ACL

**Sections**:
1. Introduction (attribution problem, motivation)
2. Related Work (narrative planning, LLM agents, memory architectures)
3. Formal Framework (axioms, category theory, olog)
4. System Architecture (memory, graph, orchestration)
5. Experiments (ablations, baselines, domain shifts)
6. Results (coherence, emergence, attribution)
7. Safety Analysis (deception, coalitions)
8. Discussion (limitations, future work)

---

### 5.2 Artifacts & Reproducibility

**Release**:
- Code repository (GitHub)
- Benchmark datasets (HuggingFace)
- Pre-trained models (if applicable)
- Evaluation scripts
- Full experimental configs (YAML)
- Human annotation guidelines

**Documentation**:
- API reference
- Tutorials (Jupyter notebooks)
- Olog visualization tools
- Ablation study replication guide

---

## Conclusion

This roadmap operationalizes the formal theory in `emergence_theory.md`:

| Theory Component | Implementation |
|------------------|----------------|
| Axiom 1 (Narrative as Trajectory) | `discourse_coherence()` metric |
| Axiom 2 (Memory Functor) | `MemoryFunctor` ABC with causality test |
| Axiom 3 (Orchestration) | `Orchestrator` class with magnitude measure |
| Axiom 4 (Emergence) | Ablation suite |
| Axiom 5 (Embodiment) | Spatial constraint experiments |
| Memory Adjunction | `HierarchicalMemory` with loss measurement |
| Graph Influence Test | `test_graph_shuffle()` |
| Baseline Comparison | `test_baselines()` |

**Timeline**: 13 months from foundational infrastructure to publication.

**Success Criteria**:
- ✅ Benchmark suite with ρ > 0.8 human-metric correlation
- ✅ Statistically significant ablation results (p < 0.05)
- ✅ Multi-agent outperforms baselines on ≥3 metrics
- ✅ Formal properties (causality preservation, graph influence) validated
- ✅ Safety analysis reveals measurable risks (for transparency)

**Mission**: Transform multi-agent narrative research from artisanal craft to rigorous science.
