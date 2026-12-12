# LLM upskilling notes (2024)

My study notes from working through several short courses and videos on LLM agents and transformers in mid-2024. There are three sets:

- **Transformers from scratch.** I coded scaled dot-product attention, multi-head attention, positional encoding and layer normalisation line by line, alongside my own explanations.
- **LangGraph agents.** Notes on the agent patterns (ReAct, graph components, agentic search, persistence and human-in-the-loop, and the main multi-agent architectures).
- **CrewAI multi-agent systems.** Notes on how the framework structures agents, tasks, tools and collaboration.

These are learning notes, not a finished project. They are shared in case they help someone else following the same material.

## Index

| Folder | File | What it covers |
|---|---|---|
| `transformers-from-scratch/` | `attention_positional_encoding_layer_norm.ipynb` | NumPy and PyTorch builds of scaled dot-product attention with causal masking; why the √d_k scaling matters; splitting Q/K/V across 8 heads; sinusoidal positional encoding (and why the even and odd denominators are the same); layer normalisation by hand, then as small classes. Follows CodeEmporium's "Transformers from scratch" video series. |
| `langgraph-agents/` | `notes.md` | ReAct (reason + act) loop; LangGraph nodes, edges, conditional edges and state; agentic search with Tavily; thread-based persistence, time travel and editing state for human-in-the-loop; an overview of multi-agent, supervisor, flow-engineering, plan-and-execute and language-agent-tree-search architectures. Follows DeepLearning.AI's *AI Agents in LangGraph*. |
| `crewai-multi-agent/` | `notes.md` | Why multi-agent setups help; role-playing, focus, tools, cooperation, guardrails and memory; agent- vs task-level tools; sequential vs hierarchical collaboration. Follows DeepLearning.AI's *Multi AI Agent Systems with crewAI*. |

## Run the notebook

```bash
pip install numpy torch matplotlib jupyter
jupyter notebook transformers-from-scratch/attention_positional_encoding_layer_norm.ipynb
```

It needs no API keys or model access. It was last run in 2024, and one cell uses `np.infty`, which NumPy 2 removed (use `np.inf`).

## Architecture: the transformer notebook as a concept map

```mermaid
flowchart TD
  T["Tokens: My name is Richard"]:::store --> E["Embedding, vocab x 512 (notes only)"]:::code
  E --> PE["+ PositionalEncoding<br/>sin on even dims, cos on odd dims"]:::code
  PE --> X["x: batch x seq x 512"]:::store
  subgraph MHA ["MultiheadAttention, 8 heads"]
    QKV["qkv_layer: Linear 512 to 3 x 512"]:::code --> SPLIT["reshape, permute, chunk<br/>q, k, v of 64 per head"]:::code
    SPLIT --> SDP["scaled_dot_product<br/>softmax(QK^T / sqrt(d_k) + mask) V"]:::code
    MASK["causal mask: triu of -inf, diagonal=1"]:::store --> SDP
    SDP --> CAT["reshape: concat 8 x 64 to 512"]:::code --> LIN["linear_layer: Linear 512 to 512"]:::code
  end
  X --> QKV
  LIN --> AN["Add and Norm: LayerNormalization<br/>gamma * (x - mean) / std + beta"]:::code
  X -. "residual (notes only)" .-> AN
  AN --> OUT["Context-aware vectors, seq x 512"]:::store
  classDef code fill:#e6f4f1,stroke:#0f766e,color:#15171c;
  classDef agent fill:#fdf1e3,stroke:#b45309,color:#15171c;
  classDef store fill:#eef1f5,stroke:#475569,color:#15171c;
  classDef human fill:#e8eefc,stroke:#1d4ed8,color:#15171c;
```

The notebook builds each piece on its own rather than one runnable model: `PositionalEncoding`, `scaled_dot_product`, `MultiheadAttention` and `LayerNormalization` are separate cells, and the arrows show where each sits in an encoder block. The embedding and the residual connection appear only in the markdown notes, not in code. Sizes follow the step-by-step cells (d_model 512, 8 heads of 64); the small demos use toy sizes such as d_model 6 for positional encoding.

## Workflow: the agent patterns as a decision flow

```mermaid
flowchart TD
  Q["Task or question"]:::human --> ARCH{"One agent or a crew?"}
  ARCH -- "one agent: LangGraph ReAct" --> LM["LM reasons over observations"]:::agent
  LM --> ACT{"Action needed?"}
  ACT -- "no" --> ANS["Answer"]:::store
  ACT -- "yes" --> HIL{"Human checks the saved state?"}
  HIL -- "continue" --> ENV["Act: tool call, e.g. Tavily search"]:::code
  HIL -- "modify state or go back in time" --> ST["State snapshots per thread id"]:::store
  ST --> LM
  ENV --> OBS["Observation"]:::store --> LM
  ARCH -- "a crew: CrewAI" --> PROC{"Process?"}
  PROC -- "sequential" --> SEQ["Tasks run in order,<br/>each output feeds the next"]:::agent
  PROC -- "hierarchical" --> MGR["Manager agent delegates"]:::agent
  MGR --> WRK["Role-specific agents,<br/>only the tools they need"]:::agent
  WRK -- "results back" --> MGR
  SEQ --> OUT["Crew output"]:::store
  MGR --> OUT
  classDef code fill:#e6f4f1,stroke:#0f766e,color:#15171c;
  classDef agent fill:#fdf1e3,stroke:#b45309,color:#15171c;
  classDef store fill:#eef1f5,stroke:#475569,color:#15171c;
  classDef human fill:#e8eefc,stroke:#1d4ed8,color:#15171c;
```

The left branch is the ReAct loop from the LangGraph notes: the model reasons, acts through a tool, reads the observation and repeats until no action is needed, with thread snapshots that let a person inspect, edit or rewind the state. The right branch is CrewAI's two collaboration modes, where sequential runs hand each output to the next task and hierarchical runs route work through a manager agent. The notes contain no agent code, so this diagram summarises what the notes describe rather than a script in the repo.

## What is not here, and why

- **Course notebooks and slides.** I worked through the courses' own notebooks too, but those are the course providers' material, so they stay out of this repo. That includes DeepLearning.AI's *Building Agentic RAG with LlamaIndex*. The diagrams and slide screenshots in my notes came from the courses and videos as well, so each one is replaced by a placeholder. Follow the course links below to see them.
- **No model calls.** Nothing in this repo calls an LLM, so there are no keys to set.

## Credits

- CodeEmporium (Ajay Halthor), *Transformers from scratch* video series and its companion code, which the transformer notebook follows: https://www.youtube.com/@CodeEmporium
- DeepLearning.AI and LangChain, *AI Agents in LangGraph*: https://www.deeplearning.ai/short-courses/ai-agents-in-langgraph/
- DeepLearning.AI and crewAI, *Multi AI Agent Systems with crewAI*: https://www.deeplearning.ai/short-courses/multi-ai-agent-systems-with-crewai/

My own notes and code are MIT-licensed (see `LICENSE`). Course content belongs to its authors.
