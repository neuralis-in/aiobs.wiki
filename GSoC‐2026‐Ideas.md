aiobs is a lightweight Python library that adds **observability** to AI/LLM applications. Trace every call, capture inputs/outputs, measure latency, and debug failures—with just 3 lines of code.

We are participating in GSoC 2026 and welcome students who are interested in AI/LLM observability, evaluation frameworks, and developer tooling.

## Getting Involved

If you are interested in applying, please get in touch with us:

* **Zulip Chat**: https://aiobs.zulipchat.com/
* **GitHub Issues**: https://github.com/neuralis-in/aiobs/issues
* **Documentation**: https://neuralis-in.github.io/aiobs/

We will help answer questions and assist with finding and refining a project idea. You do not need prior experience with LLM observability—we will teach you. aiobs is written in Python and uses OpenTelemetry, Pydantic, and various LLM provider SDKs.

Feel free to propose any project idea that you like to improve aiobs, for example by browsing open issues or exploring areas listed below.

---

## Mentors

Potential mentors:

* Parth Mistry
* Harshita Kalani
* Aman Bhansali
* Pranav Goswami
* Jaysukh Makvana

---

# High Priority

These projects lie on the critical path for making aiobs a comprehensive LLM observability solution.

---

## 1. Additional LLM Provider Support

Currently, aiobs supports OpenAI, Google Gemini, and Anthropic. This project aims to extend support to additional popular LLM providers.

**Scope:**
- Implement instrumentation for new providers:
  - Mistral AI
  - Cohere
  - AWS Bedrock
  - Azure OpenAI
  - Together AI
  - Groq
  - Ollama (local models)
- Follow the existing provider architecture (`BaseProvider`)
- Add comprehensive tests for each new provider
- Document usage examples for each provider

**Expected outcomes:**
- aiobs supports at least 4 additional LLM providers
- Each provider has full instrumentation (request/response capture, timing, error handling)
- Documentation and examples for new providers

**Skills preferred:** Python, familiarity with REST APIs, understanding of LLM provider SDKs

**Difficulty:** Intermediate, 175-350 hours

**Mentors:** Pranav Goswami, Harshita Kalani

---

## 2. Advanced Evaluation Framework

Extend the existing evaluation framework (`aiobs.evals`) with new evaluators for comprehensive LLM output assessment.

**Scope:**
- Implement new evaluators:
  - **SemanticSimilarityEval**: Compare outputs using embedding-based similarity
  - **CoherenceEval**: Assess text coherence and fluency using LLM-as-judge
  - **MultiTurnConversationEval**: Evaluate multi-turn dialogue quality
  - **ToolCallingEval**: Validate function/tool calling accuracy
  - **ReasoningChainEval**: Evaluate chain-of-thought reasoning
  - **FactualConsistencyEval**: Check for internal contradictions
- Support async evaluation with concurrency control
- Implement composite evaluators that combine multiple evals
- Add evaluation aggregation and reporting

**Expected outcomes:**
- At least 5 new evaluators implemented and tested
- Comprehensive evaluation pipeline with aggregation
- Documentation with usage examples

**Skills preferred:** Python, understanding of NLP metrics, familiarity with evaluation methodologies

**Difficulty:** Intermediate/Hard, 350 hours

**Mentors:** Pranav Goswami, Jaysukh Makwana

---

## 3. Real-time Observability Dashboard

Build a web-based dashboard for visualizing traces, evaluations, and metrics in real-time.

**Scope:**
- Design and implement a lightweight web dashboard
- Features to include:
  - Live trace streaming and visualization
  - Trace tree visualization (parent-child relationships)
  - Session management and filtering by labels
  - Evaluation results display with pass/fail metrics
  - Latency charts and token usage graphs
  - Search and filter capabilities
- Backend API for serving trace data
- Support both local (file-based) and remote (server) modes

**Expected outcomes:**
- Functional web dashboard with core features
- Backend API for trace serving
- Documentation for dashboard setup and usage

**Skills preferred:** Python (FastAPI/Flask), JavaScript/TypeScript (React/Vue), basic frontend development

**Difficulty:** Intermediate/Hard, 350 hours

**Mentors:** Harshita Kalani, Jaysukh Makwana

---

## 4. Enhanced Prompt Engineering System

Implement the `enh_prompt` (enhanced prompt) system for automatic prompt optimization and management.

**Scope:**
- Build on the existing `enh_prompt` decorator flag
- Implement:
  - Automatic prompt optimization using collected traces
  - A/B testing framework for prompts
  - Prompt versioning and rollback
  - Performance comparison across prompt versions
  - Integration with trace data for prompt analysis
- Create a prompt registry for storing and managing prompts
- Support prompt templates with variable substitution

**Expected outcomes:**
- Working prompt optimization pipeline
- A/B testing framework with statistical significance testing
- Prompt registry with versioning
- Documentation and examples

**Skills preferred:** Python, understanding of prompt engineering, statistical analysis

**Difficulty:** Hard, 350 hours

**Mentors:** Aman Bhansali, Parth Mistry

---

## 5. RAG Evaluation Suite

Build a specialized evaluation suite for Retrieval-Augmented Generation (RAG) systems.

**Scope:**
- Implement RAG-specific evaluators:
  - **ContextRelevanceEval**: Measure how relevant retrieved contexts are to the query
  - **AnswerFaithfulnessEval**: Check if answers are grounded in provided context
  - **ContextUtilizationEval**: Assess how well the model uses retrieved information
  - **RetrievalPrecisionEval**: Evaluate retrieval quality
  - **ChunkOverlapEval**: Detect redundancy in retrieved chunks
- Support for common RAG frameworks (LangChain, LlamaIndex)
- End-to-end RAG pipeline evaluation

**Expected outcomes:**
- Complete RAG evaluation suite with 5+ evaluators
- Integration examples with LangChain and LlamaIndex
- Benchmarking tools for RAG pipelines
- Documentation and tutorials

**Skills preferred:** Python, understanding of RAG systems, familiarity with vector databases

**Difficulty:** Intermediate/Hard, 350 hours

**Mentors:** Pranav Goswami, Parth Mistry

---

# Medium Priority

---

## 6. Multi-Agent System Observability

Add comprehensive support for tracing and evaluating multi-agent AI systems.

**Scope:**
- Extend tracing to support agent communication patterns
- Implement:
  - Agent-to-agent message tracking
  - Task delegation and completion tracking
  - Agent coordination analysis
  - Parallel agent execution tracing
- Add multi-agent specific evaluators:
  - Coordination efficiency
  - Task completion rate
  - Communication overhead
- Support popular multi-agent frameworks (AutoGen, CrewAI, etc.)

**Expected outcomes:**
- Multi-agent tracing support
- Agent-specific evaluators
- Integration with at least one multi-agent framework
- Documentation and examples

**Skills preferred:** Python, understanding of multi-agent systems, distributed tracing concepts

**Difficulty:** Hard, 350 hours

**Mentors:** Pranav Goswami, Jaysukh Makwana

---

## 7. Cost and Token Usage Tracking

Implement comprehensive cost tracking across all supported LLM providers.

**Scope:**
- Build a cost tracking system that:
  - Captures token usage for all API calls
  - Calculates costs based on provider pricing
  - Supports custom pricing configurations
  - Tracks costs across sessions and over time
- Implement:
  - Real-time cost alerts and budgets
  - Cost breakdown by model, function, and label
  - Historical cost analysis and trends
  - Cost optimization recommendations
- Add pricing data management (auto-update from providers)

**Expected outcomes:**
- Cost tracking integrated into core collector
- Cost breakdown and reporting
- Budget alerting system
- Documentation and examples

**Skills preferred:** Python, understanding of cloud pricing models

**Difficulty:** Intermediate, 175 hours

**Mentors:** Parth Mistry, Pranav Goswami

---

## 8. Additional Export Destinations

Extend the exporter system with support for more destinations.

**Scope:**
- Implement new exporters:
  - **S3Exporter**: Amazon S3 storage
  - **AzureBlobExporter**: Azure Blob Storage
  - **PostgreSQLExporter**: Relational database storage
  - **SQLiteExporter**: Local database storage
  - **PrometheusExporter**: Metrics for Prometheus/Grafana
  - **DataDogExporter**: DataDog integration
  - **LangfuseExporter**: Langfuse observability platform
- Add exporter configuration validation
- Support for batched and streaming exports

**Expected outcomes:**
- At least 5 new exporters implemented
- Comprehensive tests for each exporter
- Documentation with setup guides

**Skills preferred:** Python, experience with cloud storage and databases

**Difficulty:** Intermediate, 175-350 hours

**Mentors:** Jaysukh Makwana, Pranav Goswami

---

## 9. Streaming Response Support

Add comprehensive support for streaming LLM responses.

**Scope:**
- Implement streaming instrumentation for:
  - OpenAI streaming completions
  - Gemini streaming responses
  - Anthropic streaming
- Features:
  - Token-by-token capture
  - Streaming latency metrics (time-to-first-token, inter-token latency)
  - Partial response reconstruction
  - Streaming error handling
- Add streaming-specific evaluators

**Expected outcomes:**
- Full streaming support for all major providers
- Streaming metrics capture
- Documentation and examples

**Skills preferred:** Python, async programming, understanding of streaming protocols

**Difficulty:** Intermediate, 175 hours

**Mentors:** Harshita Kalani, Parth Mistry

---

## 10. Memory System Enhancement

Extend the drop-in memory system with advanced features.

**Scope:**
- Integrate with popular vector stores:
  - Pinecone
  - Weaviate
  - Chroma
  - Qdrant
  - pgvector
- Implement:
  - Conversation history management
  - Memory pruning and compression
  - Semantic memory search
  - Memory persistence across sessions
  - Memory sharing between agents
- Add memory-aware evaluators

**Expected outcomes:**
- Vector store integrations
- Enhanced memory management features
- Documentation and examples

**Skills preferred:** Python, understanding of vector databases and embeddings

**Difficulty:** Intermediate/Hard, 350 hours

**Mentors:** Jaysukh Makwana, Pranav Goswami

---

# Nice to Have

---

## 11. CLI Tool for aiobs

Build a command-line interface for common aiobs operations.

**Scope:**
- Implement CLI commands for:
  - `aiobs trace` - View and search traces
  - `aiobs eval` - Run evaluations on captured traces
  - `aiobs export` - Export traces to various destinations
  - `aiobs stats` - Display usage statistics
  - `aiobs config` - Manage configuration
- Add interactive mode for trace exploration
- Support for piping and scripting

**Expected outcomes:**
- Functional CLI with core commands
- Documentation and examples
- Shell completion support

**Skills preferred:** Python (Click/Typer), CLI design

**Difficulty:** Intermediate, 175 hours

**Mentors:** Harshita Kalani, Pranav Goswami

---

## 12. Privacy-Preserving Observability

Implement data anonymization and privacy features for sensitive deployments.

**Scope:**
- Implement:
  - Automatic PII redaction before storage
  - Configurable masking rules
  - Data retention policies
  - Encryption at rest for traces
  - Audit logging
- Support compliance requirements (GDPR, HIPAA)
- Add privacy-focused export modes

**Expected outcomes:**
- Privacy-preserving trace capture
- Configurable data masking
- Compliance documentation

**Skills preferred:** Python, understanding of data privacy requirements

**Difficulty:** Intermediate, 175 hours

**Mentors:** Aman Bhansali, Parth Mistry, Pranav Goswami

---

## 13. Framework Integrations

Build integrations with popular AI/LLM frameworks.

**Scope:**
- Create integration packages for:
  - LangChain
  - LlamaIndex
  - Haystack
  - Semantic Kernel
  - DSPy
- Provide:
  - Automatic instrumentation
  - Framework-specific callbacks/hooks
  - Documentation and examples

**Expected outcomes:**
- Integration packages for at least 3 frameworks
- Comprehensive documentation
- Example applications

**Skills preferred:** Python, experience with AI frameworks

**Difficulty:** Intermediate, 175-350 hours

**Mentors:** Parth Mistry, Jaysukh Makwana

---

## 14. Benchmark Suite

Create a benchmark suite for LLM observability overhead measurement.

**Scope:**
- Build benchmarking tools to measure:
  - Instrumentation overhead (latency impact)
  - Memory usage
  - CPU utilization
  - Throughput impact
- Create reproducible benchmark scenarios
- Generate benchmark reports
- Compare with other observability solutions

**Expected outcomes:**
- Comprehensive benchmark suite
- Performance optimization based on findings
- Published benchmark results

**Skills preferred:** Python, performance testing, profiling

**Difficulty:** Intermediate, 175 hours

**Mentors:** Parth Mistry

---

## 15. Test Coverage and Documentation Improvement

Improve overall test coverage and documentation quality.

**Scope:**
- Increase test coverage to >90%
- Add integration tests for all providers
- Create comprehensive API documentation
- Build tutorial series:
  - Getting started guide
  - Provider-specific guides
  - Evaluation best practices
  - Production deployment guide
- Create video tutorials

**Expected outcomes:**
- Test coverage >90%
- Complete API documentation
- Tutorial series (written + video)

**Skills preferred:** Python, technical writing, testing methodologies

**Difficulty:** Easy/Intermediate, 175 hours

**Mentors:** Pranav Goswami

---

## How to Apply

1. **Explore the codebase**: Clone the repository and run the examples
2. **Join the community**: Introduce yourself on Zulip
3. **Make a contribution**: Fix a bug, add a feature, or improve documentation
4. **Discuss your idea**: Talk to mentors about your proposed project
5. **Write your proposal**: Include:
   - Project goals and scope
   - Implementation plan with timeline
   - Your relevant experience
   - Why you're interested in this project

---

## Resources

- **Repository**: https://github.com/neuralis-in/aiobs
- **Documentation**: https://neuralis-in.github.io/aiobs/
- **Examples**: `example/` directory in the repository
- **Zulip Chat**: https://aiobs.zulipchat.com/

---

*Last updated: February 2026*