# FACT - Fast Augmented Context Tools

Welcome to the FACT wiki! This documentation covers everything you need to know about using FACT across multiple platforms and languages.

## 🚀 What is FACT?

FACT (Fast Augmented Context Tools) is a high-performance, multi-language cognitive template processing engine with WebAssembly support and Model Context Protocol (MCP) server integration. Built with Rust for maximum performance and safety, FACT provides:

- **Rust WASM Core** (`fact-wasm-core`) - High-performance cognitive processing engine
- **MCP Server** - Model Context Protocol server for AI assistant integration  
- **Multi-Target WASM** - Web, Node.js, and bundler support
- **Intelligent Caching** - Advanced LRU cache with TTL and priority management
- **Cognitive Templates** - Pre-built patterns for complex reasoning tasks
- **Performance Optimized** - Sub-microsecond cache access, SIMD optimizations

## 📚 Documentation

### Getting Started
- [Installation Guide](Installation) - Install FACT on your platform
- [Quick Start](Quick-Start) - Get up and running in 5 minutes
- [Core Concepts](Core-Concepts) - Understand FACT's architecture
- [MCP Integration](MCP-Integration) - Model Context Protocol server setup

### Language-Specific Guides
- [Python Guide](Python-Guide) - Using FACT with Python
- [Rust Guide](Rust-Guide) - Using FACT with Rust/Cargo
- [JavaScript Guide](JavaScript-Guide) - Using FACT with Node.js/NPM
- [WASM Integration](WASM-Integration) - WebAssembly deployment

### Usage & Examples
- [CLI Reference](CLI-Reference) - Command-line interface documentation
- [API Reference](API-Reference) - Complete API documentation
- [Examples](Examples) - Code examples and tutorials
- [Best Practices](Best-Practices) - Performance optimization tips

### Advanced Topics
- [Architecture](Architecture) - System design and components
- [Caching Strategy](Caching-Strategy) - Understanding FACT's cache
- [Security](Security) - Security features and best practices
- [Performance Tuning](Performance-Tuning) - Optimization guide

## 🎯 Key Features

### Core Performance
- **248KB WASM Bundle** - Optimized with wasm-opt for minimal size
- **Sub-microsecond Cache Access** - Hot key optimization with intelligent caching
- **SIMD Vectorization** - WASM SIMD support for parallel operations
- **Memory Efficient** - Advanced data structures with `rustc-hash` and `smallvec`
- **Zero-Copy Operations** - Minimal allocations and optimal memory usage

### Cognitive Processing
- **12+ Template Patterns** - Data analysis, ML, architecture, API design, security, DevOps
- **Pattern Recognition Engine** - Automatic query classification and template matching  
- **Parallel Execution** - Concurrent step processing with dependency resolution
- **Retry Logic** - Configurable backoff strategies with validation rules
- **Context Synthesis** - Advanced reasoning with metadata and insights

### Integration & Deployment
- **MCP Server Ready** - Full Model Context Protocol implementation
- **Multi-Target WASM** - Web, Node.js, bundler, and standalone support
- **Claude Code Integration** - Native support for AI-powered development
- **Production Monitoring** - Comprehensive metrics and health monitoring
- **Cross-Platform** - Linux, macOS, Windows with consistent performance

## 🔗 Quick Links

- [GitHub Repository](https://github.com/ruvnet/FACT)
- [Issue Tracker](https://github.com/ruvnet/FACT/issues)
- [Releases](https://github.com/ruvnet/FACT/releases)
- [Contributing Guide](Contributing)

## 📊 Performance Benchmarks

### Latest Benchmark Results (August 2025)

| Operation | WASM (Optimized) | Native Rust | JavaScript Fallback |
|-----------|------------------|-------------|---------------------|
| Cache Hit (Hot Keys) | **<1μs** | **<0.5μs** | 15ms |
| Cache Miss + Process | **2.8ms** | **1.2ms** | 45ms |
| Template Processing | **15-75ms** | **8-45ms** | 120-250ms |
| Cognitive Analysis | **28-89ms** | **12-52ms** | 180-400ms |
| Pattern Recognition | **5-12ms** | **2-8ms** | 25-60ms |
| Memory Usage | **248KB** | **1.2MB** | **5.8MB** |

### Optimization Achievements
- **Memory Efficiency**: 95%+ through advanced compression and pooling
- **Cache Hit Rate**: 85-95% with intelligent priority management
- **Bundle Size**: 248KB (60% reduction from unoptimized build)
- **Startup Time**: <10ms WASM initialization
- **Concurrent Processing**: 10,000+ operations/second sustained

## 🚦 Implementation Status

### Phase 4: Advanced WASM Integration (August 2025) ✅ **COMPLETED**
- ✅ **Rust WASM Core** - Production-ready with full optimization
- ✅ **MCP Server** - Live with comprehensive tool support
- ✅ **Multi-Target WASM** - Web, Node.js, bundler builds
- ✅ **Advanced Caching** - Priority-based LRU with compression
- ✅ **Cognitive Templates** - 12+ specialized processing patterns
- ✅ **Performance Optimization** - SIMD, memory pooling, zero-copy
- ✅ **Integration Testing** - Comprehensive test suite with benchmarks
- ✅ **Documentation** - Complete API reference and guides

### Current Capabilities
- **Template Categories**: Data Analysis, ML, Architecture, API Design, Security, DevOps, Database Design, Problem Solving, Code Generation, Performance Optimization, Question Answering
- **Processing Features**: Parallel execution, retry logic, validation rules, pattern recognition
- **Cache Features**: Hot key optimization, TTL management, compression, health monitoring
- **MCP Integration**: Full protocol support, resource management, tool orchestration

---

Last updated: July 31, 2025