# AI Edge APIs - Development Overview

## Project Purpose

**AI Edge On-Device APIs and SDKs** is a comprehensive toolkit for building end-to-end applications with Google AI Edge's Generative AI pipelines that run completely on-device. The repository provides two primary SDKs for Android developers:

1. **On-Device RAG (Retrieval Augmented Generation) SDK** - Components for constructing RAG pipelines on Android devices
2. **On-Device Function Calling SDK (FC SDK)** - Enables function calling with on-device LLMs, allowing models to call external tools and APIs

All AI inference runs on-device with no cloud connectivity required.

---

## Repository Structure

### Core SDKs
- **`local_agents/function_calling/`** - Function Calling SDK implementation (Java + C++/JNI)
  - `java/` - Java SDK public API
  - `core/` - C++ formatters and parsers for different model families
  - `jni/` - JNI bridges connecting Java to native code
  - `tool_simulation/` - Python library for evaluation and synthetic data generation

- **`local_agents/rag/`** - RAG SDK implementation (Java)
  - `java/` - Core RAG components (embedders, vector stores, chains, etc.)
  - `core/protos/` - Protocol buffer definitions

- **`local_agents/core/`** - Shared protocol buffers
  - `proto/` - `content.proto`, `generative_service.proto` (based on OpenAPI 3.0)

### Examples
- **`examples/function_calling/healthcare_form_demo/`** - Android demo app for function calling
  - Voice-driven form filling using Hammer 2.1 1.5B model
  - Multi-page medical registration form

- **`examples/rag/`** - RAG sample application
  - Configurable RAG pipeline with various backends
  - Targets high-end Android devices (Pixel 8/9, Samsung S23/S24)

### Tooling
- **`litert_tools/`** - Python tools for LiteRT language model management
  - Model downloading, tokenizer management, pipeline orchestration

### Build System
- **Bazel 8.1.1** - Primary build system
- Multi-platform support: Android arm64-v8a and x86_64
- Pre-compiled native binaries downloaded from GCS

---

## Technology Stack

**Languages:**
- Java (SDK implementation)
- C++ (native components)
- Kotlin (example apps)
- Python (tooling and evaluation)
- Protocol Buffers (data structures)

**Key Dependencies:**
- MediaPipe Tasks GenAI 0.10.23 (LLM inference)
- LiteRT 1.2.0 (TensorFlow Lite Runtime)
- Android NDK r28
- Abseil C++, Protobuf, RE2, Guava

**Supported Models:**
- Gemma, Gemma2, Gemma3
- Llama
- Hammer 2.1
- Gecko (embedding models)

---

## What's Been Done (Recent Work)

### Latest Releases & Commits
- **v0.1.0** (current version) - Major release with both SDKs stable
- Post-release version bump completed (commit 9a2f35b)

### Recent Development Work
1. **Healthcare Form Demo (FC SDK)** - Fully functional Android demo app
   - Voice-driven multi-turn conversations
   - Form field population via natural language
   - Uses Hammer 2.1 1.5B model
   - Published to Maven

2. **UI/UX Improvements**
   - Fixed button state issue on second page of demo (PR #22)
   - Fixed rendering issues on demo Colab notebooks
   - Added .gitignore for examples directory

3. **Documentation**
   - Added comprehensive README for healthcare_form_demo
   - Updated main repository README
   - Added SQLite database path configuration comments (issue #12)

4. **SDK Updates**
   - Updated Function Calling SDK to use latest release version in example apps
   - Published to Maven (`com.google.ai.edge.localagents:localagents-fc:0.1.0-alpha`)

5. **Python Tooling**
   - Tool Simulation library for synthetic data generation and model evaluation
   - Support for Gemma and Llama prompt formatting
   - Function call parsing and validation

### Module Stability
✅ **Function Calling SDK** - Stable, released on Maven
✅ **RAG SDK** - Stable, released on Maven
✅ **Example Apps** - Both fully functional
✅ **Python Tools** - PyPI package available

---

## What's Worked Well

### Successful Implementations
1. **Hybrid Java/C++ Architecture** - Clean JNI bridge pattern allows performance-critical formatters to run in native code while maintaining Java API simplicity

2. **Model-Agnostic Design** - Abstract `ModelFormatter` and `InferenceBackend` interfaces enable easy addition of new models (Gemma, Llama, Hammer all supported)

3. **Constrained Decoding** - Successfully implemented for Gemma models, guarantees valid function call outputs (no hallucination of invalid function names/parameters)

4. **Modular Pipeline Architecture** - RAG SDK's composable components (chains, retrievers, embedders) provide flexibility for different use cases

5. **Example Applications** - Healthcare form demo successfully demonstrates real-world function calling capabilities with voice input

6. **Multi-turn Conversation Support** - ChatSession with KV-cache management works well for long conversations

7. **Cross-Platform Build System** - Bazel handles complex multi-platform builds (Android arm64, x86_64) with pre-compiled binary distribution

8. **Protocol Buffer Design** - All data structures use protobufs, providing type safety and cross-language compatibility

---

## What Hasn't Worked Well / Known Limitations

### SDK Limitations
1. **Android Emulator Incompatibility** - Healthcare form demo (and likely RAG demo) doesn't run on Android emulators; requires physical devices
   - Reason: TFLite model inference requires actual hardware
   - Impact: Development/testing requires connected Android devices

2. **Device Hardware Requirements** - RAG sample app requires high-end devices (Pixel 8/9, Samsung S23/S24)
   - Reason: Large embedding models and LLM inference are computationally intensive
   - Impact: Limits user base to flagship devices

3. **Limited Model Support** - Only Gemma, Llama, and Hammer models currently have formatters
   - New models require implementing `ModelFormatter` interface
   - Impact: Adding support for new LLMs requires native code development

4. **RAG Backend Configuration** - Documentation mentions "active development" with limited backend options
   - GeckoEmbeddingModel works locally but has performance considerations
   - GeminiEmbedder requires cloud API key and internet connectivity
   - Impact: Cloud dependency for embeddings in default configuration

5. **Constrained Decoding Limited** - Only Gemma and Gemini models support constrained decoding
   - Llama and Hammer models can still produce invalid function calls
   - Impact: Error handling required for unsupported models

### Documentation Issues
1. **RAG Sample App README has formatting error** - Missing closing bracket in link (line 30: `[Gemma3]https://...` should be `[Gemma3](https://...)`)

2. **Implementation Details Scattered** - Key architectural decisions documented only in code comments and scattered READMEs

### Infrastructure/Build
1. **Complex Bazel Configuration** - Heavy use of pre-compiled binaries and external HTTP downloads can be fragile

2. **Python Tool Simulation Not Well Integrated** - Tool simulation library separate from main SDKs; integration with evaluation pipeline unclear

---

## What's Next (Recommended Priorities)

### High Priority (Critical for Production Use)
1. **Documentation Completion**
   - [ ] Fix RAG sample app README markdown formatting error
   - [ ] Create comprehensive architecture documentation
   - [ ] Document error handling patterns and best practices
   - [ ] Add troubleshooting guide for common issues
   - [ ] Create CHANGELOG documenting v0.1.0 features and known issues

2. **Device Support Expansion**
   - [ ] Publish minimum device requirements documentation
   - [ ] Test and document on mid-range devices (Pixel 7, Galaxy A series)
   - [ ] Profile performance on different device classes
   - [ ] Provide guidance for model selection by device capability

3. **Error Handling & Robustness**
   - [ ] Comprehensive error handling guide for function calling
   - [ ] Add validation utilities for invalid function calls
   - [ ] Improve error messages in FC SDK
   - [ ] Document handling of malformed model outputs

4. **Evaluation & Testing**
   - [ ] Integrate tool_simulation library into evaluation framework
   - [ ] Create benchmark suite for model formatters
   - [ ] Document testing procedures for new models
   - [ ] Add performance profiling tools

### Medium Priority (Enhancement & Polish)
1. **Model Support Expansion**
   - [ ] Add support for additional model families (future LLMs from partners)
   - [ ] Document `ModelFormatter` interface for external contributors
   - [ ] Create template/boilerplate for adding new models
   - [ ] Consider lightweight constrained decoding for Llama/Hammer

2. **RAG SDK Improvements**
   - [ ] Add pure on-device embedding option as default (remove cloud dependency)
   - [ ] Improve Gecko embedding model performance
   - [ ] Add support for additional vector store backends
   - [ ] Document memory usage and optimization strategies

3. **Developer Experience**
   - [ ] Create starter template projects for both SDKs
   - [ ] Add Gradle plugin for model management
   - [ ] Create video tutorials for FC and RAG SDKs
   - [ ] Improve error messages and add debug logging

4. **Example Applications**
   - [ ] Create additional example apps demonstrating different use cases
   - [ ] Add RAG example with local embeddings (no cloud API)
   - [ ] Build multi-turn conversation example for FC SDK
   - [ ] Create edge case/error handling example

### Lower Priority (Future Enhancement)
1. **Platform Expansion**
   - [ ] iOS support (if planned)
   - [ ] Web/JavaScript SDK
   - [ ] Cross-platform unified SDK

2. **Advanced Features**
   - [ ] Fine-tuning guidance for custom models
   - [ ] On-device model optimization tools
   - [ ] Privacy/security audit and hardening
   - [ ] Multi-modal support (vision + language)

3. **Community & Ecosystem**
   - [ ] Create contribution guidelines for new model support
   - [ ] Establish model compatibility matrix
   - [ ] Build community forum/Discord
   - [ ] Publish research papers on implementation approaches

---

## Development Branch

Currently working on: `claude/add-project-documentation-01CPAVEhxQU3PzrwdoK3zT2J`

This branch is for creating comprehensive project documentation including:
- Updated CLAUDE.md file
- Repository synopsis
- Architecture overview
- Known issues and limitations
- Roadmap for future development

---

## Key Files & Locations

### Main SDK Code
- Function Calling Java API: `local_agents/function_calling/java/com/google/ai/edge/localagents/fc/`
- RAG Java API: `local_agents/rag/java/com/google/ai/edge/localagents/rag/`
- Core Protos: `local_agents/core/proto/`
- C++ Formatters: `local_agents/function_calling/core/`

### Examples
- Healthcare Demo: `examples/function_calling/healthcare_form_demo/`
- RAG Sample: `examples/rag/`

### Configuration
- Build config: `MODULE.bazel`
- Python tools: `local_agents/function_calling/tool_simulation/`
- LiteRT tools: `litert_tools/`

---

## Version Information

- **Current Version:** 0.1.0
- **Maven Central:** `com.google.ai.edge.localagents:localagents-fc:0.1.0-alpha`
- **Python (tool_simulation):** Published on PyPI
- **License:** Apache 2.0

---

## Known Issues & Workarounds

1. **Issue #12** - SQLite Database path documentation
   - Fixed by adding configuration comments in RAG SDK
   - Workaround: See SQLiteVectorStore implementation comments

2. **Emulator Incompatibility** - Healthcare form demo fails on Android emulator
   - Workaround: Use physical Android device (Android 12+)
   - Status: By design (requires GPU/NPU acceleration)

3. **RAG README Markdown** - Formatting error in sample app README
   - Workaround: None needed; documentation only issue
   - Status: Should be fixed for next release

---

## Contributing Guidelines

When adding new features:

1. **New Models:** Implement `ModelFormatter` interface; provide C++ formatter implementation
2. **New Components:** Extend abstract interfaces (`InferenceBackend`, `Embedder`, `VectorStore`)
3. **Tests:** Add to appropriate test suite; test on physical devices
4. **Documentation:** Update relevant README and add code comments
5. **Examples:** Create example app or extend existing demo if applicable

---

## Getting Started

### For Users
- **FC SDK Quick Start:** See `local_agents/function_calling/README.md`
- **RAG SDK Quick Start:** See `local_agents/rag/README.md`
- **Example Apps:** See respective README files in `examples/` directory

### For Contributors
- Review architecture in function calling and RAG SDKs
- Check `MODULE.bazel` for build dependencies
- Look at existing `ModelFormatter` implementations as templates
- Test on physical Android devices (API 30+, preferably API 31+)

---

## Summary

The AI Edge APIs repository is a mature, production-ready toolkit for on-device AI on Android. The Function Calling and RAG SDKs are both stable and released. The main opportunities for improvement are documentation, device support expansion, and additional model support. The codebase demonstrates excellent architecture with clean separation between Java API and native implementation, model-agnostic design patterns, and comprehensive examples.
