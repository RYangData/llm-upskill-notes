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

## What is not here, and why

- **Course notebooks and slides.** I worked through the courses' own notebooks too, but those are the course providers' material, so they stay out of this repo. That includes DeepLearning.AI's *Building Agentic RAG with LlamaIndex*. The diagrams and slide screenshots in my notes came from the courses and videos as well, so each one is replaced by a placeholder. Follow the course links below to see them.
- **No model calls.** Nothing in this repo calls an LLM, so there are no keys to set.

## Credits

- CodeEmporium (Ajay Halthor), *Transformers from scratch* video series and its companion code, which the transformer notebook follows: https://www.youtube.com/@CodeEmporium
- DeepLearning.AI and LangChain, *AI Agents in LangGraph*: https://www.deeplearning.ai/short-courses/ai-agents-in-langgraph/
- DeepLearning.AI and crewAI, *Multi AI Agent Systems with crewAI*: https://www.deeplearning.ai/short-courses/multi-ai-agent-systems-with-crewai/

My own notes and code are MIT-licensed (see `LICENSE`). Course content belongs to its authors.
