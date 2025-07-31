# Examples

Comprehensive code examples and tutorials for using FACT across all platforms and use cases.

## 📚 Table of Contents

- [Python Examples](#python-examples)
- [Rust Examples](#rust-examples)
- [JavaScript Examples](#javascript-examples)
- [WASM Examples](#wasm-examples)
- [Integration Examples](#integration-examples)
- [Real-World Applications](#real-world-applications)
- [Performance Examples](#performance-examples)

## Python Examples

### Basic Query Processing

```python
import asyncio
from src.core.driver import get_driver

async def basic_example():
    """Basic FACT usage example"""
    # Initialize FACT driver
    driver = await get_driver()
    
    # Process simple queries
    queries = [
        "What companies are in the technology sector?",
        "Show me total revenue for Q1 2025",
        "Calculate average profit margin by sector"
    ]
    
    for query in queries:
        print(f"\n🔍 Query: {query}")
        response = await driver.process_query(query)
        print(f"📊 Response: {response}")
    
    await driver.close()

# Run the example
asyncio.run(basic_example())
```

### Financial Data Analysis

```python
import asyncio
import json
from datetime import datetime
from src.core.driver import get_driver
from src.core.config import get_config

class FinancialAnalyzer:
    """Complete financial analysis system"""
    
    def __init__(self):
        self.driver = None
        self.cache_stats = {}
    
    async def initialize(self):
        """Initialize the analyzer"""
        config = get_config()
        self.driver = await get_driver(config)
        print("✅ Financial Analyzer initialized")
    
    async def quarterly_analysis(self, year: int, quarter: str):
        """Analyze quarterly performance"""
        query = f"""
        Analyze financial performance for {quarter} {year}:
        - Total revenue by sector
        - Growth rates compared to previous quarter
        - Top performing companies
        - Risk indicators
        """
        
        start_time = datetime.now()
        result = await self.driver.process_query(query)
        processing_time = (datetime.now() - start_time).total_seconds()
        
        return {
            'analysis': result,
            'metadata': {
                'quarter': f"{quarter} {year}",
                'processing_time_ms': processing_time * 1000,
                'timestamp': datetime.now().isoformat()
            }
        }
    
    async def sector_comparison(self, sectors: list):
        """Compare multiple sectors"""
        results = {}
        
        for sector in sectors:
            query = f"""
            Provide comprehensive analysis for {sector} sector:
            - Market capitalization
            - Revenue trends
            - Key players
            - Growth projections
            """
            
            print(f"🔍 Analyzing {sector} sector...")
            results[sector] = await self.driver.process_query(query)
        
        # Generate comparative summary
        summary_query = f"""
        Compare these sectors: {', '.join(sectors)}
        Provide:
        - Performance ranking
        - Investment recommendations
        - Risk assessment
        """
        
        results['comparative_summary'] = await self.driver.process_query(summary_query)
        return results
    
    async def cache_performance_report(self):
        """Generate cache performance report"""
        stats = self.driver.cache.stats()
        return {
            'hit_rate': f"{stats.hit_rate:.2%}",
            'total_queries': stats.hits + stats.misses,
            'cache_size': stats.size,
            'memory_usage_mb': stats.memory_usage / (1024 * 1024),
            'recommendations': self._get_cache_recommendations(stats)
        }
    
    def _get_cache_recommendations(self, stats):
        """Get cache optimization recommendations"""
        recs = []
        if stats.hit_rate < 0.8:
            recs.append("Consider increasing cache size for better hit rate")
        if stats.size > 8000:
            recs.append("Cache size is large - monitor memory usage")
        if stats.evictions > 100:
            recs.append("High eviction rate - consider increasing TTL")
        return recs
    
    async def run_comprehensive_analysis(self):
        """Run complete analysis workflow"""
        print("🚀 Starting comprehensive financial analysis...")
        
        # Initialize
        await self.initialize()
        
        try:
            # Quarterly analysis
            q1_analysis = await self.quarterly_analysis(2025, "Q1")
            print(f"✅ Q1 Analysis complete ({q1_analysis['metadata']['processing_time_ms']:.1f}ms)")
            
            # Sector comparison
            sectors = ["technology", "healthcare", "finance", "energy"]
            sector_analysis = await self.sector_comparison(sectors)
            print(f"✅ Sector comparison complete for {len(sectors)} sectors")
            
            # Performance report
            cache_report = await self.cache_performance_report()
            print(f"✅ Cache performance: {cache_report['hit_rate']} hit rate")
            
            # Save results
            results = {
                'quarterly': q1_analysis,
                'sectors': sector_analysis,
                'performance': cache_report,
                'generated_at': datetime.now().isoformat()
            }
            
            with open('financial_analysis_report.json', 'w') as f:
                json.dump(results, f, indent=2)
            
            print("📊 Complete analysis saved to financial_analysis_report.json")
            return results
            
        finally:
            await self.driver.close()

# Usage example
async def main():
    analyzer = FinancialAnalyzer()
    results = await analyzer.run_comprehensive_analysis()
    
    # Print summary
    print("\n📈 Analysis Summary:")
    print(f"- Quarterly analysis: ✅")
    print(f"- Sector comparison: ✅ ({len(results['sectors'])-1} sectors)")
    print(f"- Cache hit rate: {results['performance']['hit_rate']}")

asyncio.run(main())
```

### Async Batch Processing

```python
import asyncio
import aiofiles
from typing import List, Dict
from src.core.driver import get_driver

class BatchProcessor:
    """High-performance batch processing"""
    
    def __init__(self, max_concurrent: int = 10):
        self.max_concurrent = max_concurrent
        self.semaphore = asyncio.Semaphore(max_concurrent)
        self.driver = None
    
    async def initialize(self):
        self.driver = await get_driver()
    
    async def process_query_with_limit(self, query: str) -> Dict:
        """Process single query with concurrency limit"""
        async with self.semaphore:
            try:
                result = await self.driver.process_query(query)
                return {
                    'query': query,
                    'result': result,
                    'status': 'success'
                }
            except Exception as e:
                return {
                    'query': query,
                    'error': str(e),
                    'status': 'error'
                }
    
    async def process_batch(self, queries: List[str]) -> List[Dict]:
        """Process multiple queries concurrently"""
        print(f"🔄 Processing {len(queries)} queries with max {self.max_concurrent} concurrent...")
        
        tasks = [
            self.process_query_with_limit(query)
            for query in queries
        ]
        
        # Process with progress updates
        results = []
        for i, task in enumerate(asyncio.as_completed(tasks)):
            result = await task
            results.append(result)
            
            if (i + 1) % 10 == 0:
                print(f"✅ Processed {i + 1}/{len(queries)} queries")
        
        return results
    
    async def process_file(self, filename: str) -> Dict:
        """Process queries from file"""
        # Read queries from file
        async with aiofiles.open(filename, 'r') as f:
            content = await f.read()
            queries = [line.strip() for line in content.split('\n') if line.strip()]
        
        print(f"📁 Loaded {len(queries)} queries from {filename}")
        
        # Process batch
        results = await self.process_batch(queries)
        
        # Generate summary
        successful = sum(1 for r in results if r['status'] == 'success')
        failed = len(results) - successful
        
        summary = {
            'total_queries': len(queries),
            'successful': successful,
            'failed': failed,
            'success_rate': successful / len(queries) if queries else 0,
            'results': results
        }
        
        return summary

# Example usage
async def batch_processing_example():
    """Example of batch processing"""
    
    # Sample queries
    queries = [
        "What is the revenue for TechCorp?",
        "List all healthcare companies",
        "Calculate profit margins for finance sector",
        "Show Q1 2025 growth rates",
        "Analyze technology sector trends",
        "Compare performance across sectors",
        "What are the top 10 companies by revenue?",
        "Show companies with highest profit margins",
        "List all companies founded after 2010",
        "Calculate average employee count by sector"
    ]
    
    # Initialize processor
    processor = BatchProcessor(max_concurrent=5)
    await processor.initialize()
    
    try:
        # Process batch
        results = await processor.process_batch(queries)
        
        # Display results
        print(f"\n📊 Batch Processing Results:")
        print(f"✅ Successful: {sum(1 for r in results if r['status'] == 'success')}")
        print(f"❌ Failed: {sum(1 for r in results if r['status'] == 'error')}")
        
        # Show sample results
        for result in results[:3]:
            if result['status'] == 'success':
                print(f"\n🔍 Query: {result['query'][:50]}...")
                print(f"📊 Result: {result['result'][:100]}...")
    
    finally:
        await processor.driver.close()

asyncio.run(batch_processing_example())
```

## Rust Examples

### Basic Template Usage

```rust
use fact_tools::{Fact, Template, Operation};
use serde_json::json;
use tokio;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create FACT instance
    let fact = Fact::new();
    
    // Sample financial data
    let data = json!({
        "revenues": [1000000, 1200000, 980000, 1500000, 1800000],
        "quarters": ["Q1", "Q2", "Q3", "Q4", "Q1"],
        "years": [2024, 2024, 2024, 2024, 2025],
        "company": "TechCorp",
        "sector": "technology"
    });
    
    // Process with different templates
    let templates = ["analysis-basic", "pattern-detection", "data-aggregation"];
    
    for template in &templates {
        println!("🔍 Processing with template: {}", template);
        
        let start = std::time::Instant::now();
        let result = fact.process(data.clone(), template).await?;
        let duration = start.elapsed();
        
        println!("✅ Result: {}", serde_json::to_string_pretty(&result.data)?);
        println!("⚡ Processing time: {:?}", duration);
        println!("💾 Cache hit: {}", result.metadata.cache_hit);
        println!("---");
    }
    
    // Check cache statistics
    let stats = fact.cache().stats();
    println!("📊 Cache Statistics:");
    println!("  Hits: {}", stats.hits);
    println!("  Misses: {}", stats.misses);
    println!("  Hit Rate: {:.2}%", stats.hits as f64 / (stats.hits + stats.misses) as f64 * 100.0);
    
    Ok(())
}
```

### Custom Template Creation

```rust
use fact_tools::{Template, Operation, TransformOp, AnalyzeOp, AggregateOp};
use serde_json::Value;

fn create_financial_analysis_template() -> Template {
    Template::new("financial-analysis".to_string())
        .add_operation(Operation::Transform(TransformOp {
            field: "revenues".to_string(),
            transform_type: TransformType::Normalize,
        }))
        .add_operation(Operation::Analyze(AnalyzeOp {
            metrics: vec!["growth_rate".to_string(), "volatility".to_string()],
        }))
        .add_operation(Operation::Aggregate(AggregateOp {
            group_by: vec!["quarter".to_string()],
            calculations: vec!["sum".to_string(), "average".to_string()],
        }))
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let fact = Fact::new();
    
    // Register custom template
    let custom_template = create_financial_analysis_template();
    fact.templates().register(custom_template)?;
    
    // Use custom template
    let data = json!({
        "revenues": [1000, 1200, 980, 1500],
        "quarters": ["Q1", "Q2", "Q3", "Q4"]
    });
    
    let result = fact.process(data, "financial-analysis").await?;
    println!("Custom analysis result: {}", serde_json::to_string_pretty(&result)?);
    
    Ok(())
}
```

### High-Performance Processing

```rust
use fact_tools::Fact;
use serde_json::json;
use tokio;
use std::sync::Arc;
use futures::stream::{self, StreamExt};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let fact = Arc::new(Fact::new());
    
    // Generate test data
    let datasets: Vec<_> = (0..1000).map(|i| {
        json!({
            "id": i,
            "values": vec![i * 10, i * 15, i * 12, i * 20],
            "category": format!("category_{}", i % 10)
        })
    }).collect();
    
    println!("🚀 Processing {} datasets...", datasets.len());
    
    let start = std::time::Instant::now();
    
    // Process in parallel with controlled concurrency
    let results: Vec<_> = stream::iter(datasets)
        .map(|data| {
            let fact = fact.clone();
            async move {
                fact.process(data, "analysis-basic").await
            }
        })
        .buffer_unordered(20) // Process 20 items concurrently
        .collect()
        .await;
    
    let duration = start.elapsed();
    let successful = results.iter().filter(|r| r.is_ok()).count();
    
    println!("✅ Processed {} datasets in {:?}", datasets.len(), duration);
    println!("📊 Success rate: {}/{} ({:.1}%)", successful, results.len(), 
             successful as f64 / results.len() as f64 * 100.0);
    println!("⚡ Average per item: {:?}", duration / datasets.len() as u32);
    
    // Cache performance
    let stats = fact.cache().stats();
    println!("💾 Cache hit rate: {:.2}%", 
             stats.hits as f64 / (stats.hits + stats.misses) as f64 * 100.0);
    
    Ok(())
}
```

### CLI Integration Example

```rust
use clap::{App, Arg, SubCommand};
use fact_tools::{Fact, Config};
use serde_json::{json, Value};
use std::fs;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let matches = App::new("FACT CLI Example")
        .version("1.0")
        .about("Example CLI using FACT")
        .subcommand(
            SubCommand::with_name("process")
                .about("Process data file")
                .arg(Arg::with_name("input")
                    .short("i")
                    .long("input")
                    .value_name("FILE")
                    .help("Input JSON file")
                    .required(true))
                .arg(Arg::with_name("template")
                    .short("t")
                    .long("template")
                    .value_name("TEMPLATE")
                    .help("Processing template")
                    .default_value("analysis-basic"))
                .arg(Arg::with_name("output")
                    .short("o")
                    .long("output")
                    .value_name("FILE")
                    .help("Output file"))
        )
        .subcommand(
            SubCommand::with_name("benchmark")
                .about("Run benchmarks")
                .arg(Arg::with_name("iterations")
                    .short("n")
                    .long("iterations")
                    .value_name("N")
                    .help("Number of iterations")
                    .default_value("100"))
        )
        .get_matches();

    let fact = Fact::new();

    match matches.subcommand() {
        ("process", Some(sub_matches)) => {
            let input_file = sub_matches.value_of("input").unwrap();
            let template = sub_matches.value_of("template").unwrap();
            let output_file = sub_matches.value_of("output");

            // Read input data
            let data_str = fs::read_to_string(input_file)?;
            let data: Value = serde_json::from_str(&data_str)?;

            println!("🔍 Processing {} with template '{}'", input_file, template);

            // Process data
            let start = std::time::Instant::now();
            let result = fact.process(data, template).await?;
            let duration = start.elapsed();

            println!("✅ Processing complete in {:?}", duration);
            println!("💾 Cache hit: {}", result.metadata.cache_hit);

            // Output results
            let output = serde_json::to_string_pretty(&result)?;
            
            if let Some(output_file) = output_file {
                fs::write(output_file, &output)?;
                println!("📁 Results saved to {}", output_file);
            } else {
                println!("📊 Results:\n{}", output);
            }
        }

        ("benchmark", Some(sub_matches)) => {
            let iterations: usize = sub_matches.value_of("iterations").unwrap().parse()?;
            
            println!("🏃 Running {} benchmark iterations...", iterations);
            
            let test_data = json!({
                "values": vec![1, 2, 3, 4, 5],
                "operation": "analyze"
            });

            let mut durations = Vec::new();
            
            for i in 0..iterations {
                let start = std::time::Instant::now();
                let _ = fact.process(test_data.clone(), "analysis-basic").await?;
                durations.push(start.elapsed());
                
                if (i + 1) % 10 == 0 {
                    println!("  Completed {}/{} iterations", i + 1, iterations);
                }
            }

            // Calculate statistics
            let total: std::time::Duration = durations.iter().sum();
            let avg = total / iterations as u32;
            durations.sort();
            let median = durations[iterations / 2];
            let p95 = durations[iterations * 95 / 100];

            println!("📈 Benchmark Results:");
            println!("  Total time: {:?}", total);
            println!("  Average: {:?}", avg);
            println!("  Median: {:?}", median);
            println!("  P95: {:?}", p95);
            println!("  Operations/sec: {:.1}", iterations as f64 / total.as_secs_f64());

            let stats = fact.cache().stats();
            println!("💾 Cache hit rate: {:.2}%", 
                     stats.hits as f64 / (stats.hits + stats.misses) as f64 * 100.0);
        }

        _ => {
            println!("Use --help for usage information");
        }
    }

    Ok(())
}
```

## JavaScript Examples

### Node.js Server

```javascript
const express = require('express');
const { FACTManager } = require('fact-wasm');

class FACTServer {
    constructor() {
        this.app = express();
        this.fact = new FACTManager({
            cacheSize: 5000,
            defaultTTL: 600
        });
        
        this.setupMiddleware();
        this.setupRoutes();
    }
    
    setupMiddleware() {
        this.app.use(express.json());
        this.app.use(express.static('public'));
        
        // Request logging
        this.app.use((req, res, next) => {
            console.log(`${new Date().toISOString()} ${req.method} ${req.path}`);
            next();
        });
    }
    
    setupRoutes() {
        // Health check
        this.app.get('/health', (req, res) => {
            const stats = this.fact.getCacheStats();
            res.json({
                status: 'healthy',
                uptime: process.uptime(),
                cache: {
                    hitRate: stats.hitRate,
                    size: stats.size
                }
            });
        });
        
        // Process data
        this.app.post('/api/process', async (req, res) => {
            try {
                const { data, template, options } = req.body;
                
                const result = await this.fact.process(data, {
                    template: template || 'analysis-basic',
                    useCache: options?.useCache !== false,
                    ttl: options?.ttl || 300
                });
                
                res.json({
                    success: true,
                    data: result.data,
                    metadata: result.metadata
                });
                
            } catch (error) {
                res.status(500).json({
                    success: false,
                    error: error.message
                });
            }
        });
        
        // Batch processing
        this.app.post('/api/batch', async (req, res) => {
            try {
                const { items, template } = req.body;
                
                if (!Array.isArray(items)) {
                    return res.status(400).json({
                        success: false,
                        error: 'Items must be an array'
                    });
                }
                
                const results = await Promise.all(
                    items.map(item => 
                        this.fact.process(item, { template })
                    )
                );
                
                res.json({
                    success: true,
                    results: results.map(r => r.data),
                    processed: results.length
                });
                
            } catch (error) {
                res.status(500).json({
                    success: false,
                    error: error.message
                });
            }
        });
        
        // Cache management
        this.app.get('/api/cache/stats', (req, res) => {
            const stats = this.fact.getCacheStats();
            res.json(stats);
        });
        
        this.app.delete('/api/cache', (req, res) => {
            this.fact.clearCache();
            res.json({ success: true, message: 'Cache cleared' });
        });
    }
    
    start(port = 3000) {
        this.app.listen(port, () => {
            console.log(`🚀 FACT Server running on port ${port}`);
            console.log(`📊 Health check: http://localhost:${port}/health`);
        });
    }
}

// Start server
const server = new FACTServer();
server.start();
```

### React Dashboard

```jsx
import React, { useState, useEffect, useRef } from 'react';
import init, { FACTManager } from 'fact-wasm';
import './Dashboard.css';

const Dashboard = () => {
    const [initialized, setInitialized] = useState(false);
    const [data, setData] = useState(null);
    const [processing, setProcessing] = useState(false);
    const [stats, setStats] = useState(null);
    const factRef = useRef(null);
    
    // Initialize FACT
    useEffect(() => {
        const initFACT = async () => {
            try {
                await init();
                factRef.current = new FACTManager({
                    cacheSize: 2000,
                    enableLogging: process.env.NODE_ENV === 'development'
                });
                setInitialized(true);
                console.log('FACT initialized successfully');
            } catch (error) {
                console.error('FACT initialization failed:', error);
            }
        };
        
        initFACT();
    }, []);
    
    // Update stats periodically
    useEffect(() => {
        if (!initialized) return;
        
        const updateStats = () => {
            const cacheStats = factRef.current.getCacheStats();
            setStats(cacheStats);
        };
        
        updateStats();
        const interval = setInterval(updateStats, 5000);
        
        return () => clearInterval(interval);
    }, [initialized]);
    
    const processData = async (inputData, template = 'analysis-basic') => {
        if (!initialized || !factRef.current) return;
        
        setProcessing(true);
        try {
            const result = await factRef.current.process(inputData, {
                template,
                useCache: true
            });
            
            setData({
                input: inputData,
                output: result.data,
                metadata: result.metadata
            });
            
        } catch (error) {
            console.error('Processing failed:', error);
            alert(`Error: ${error.message}`);
        } finally {
            setProcessing(false);
        }
    };
    
    const sampleDatasets = {
        financial: {
            revenues: [1000000, 1200000, 980000, 1500000],
            quarters: ['Q1', 'Q2', 'Q3', 'Q4'],
            company: 'TechCorp'
        },
        sales: {
            sales: [150, 200, 175, 300, 250],
            months: ['Jan', 'Feb', 'Mar', 'Apr', 'May'],
            product: 'Widget Pro'
        },
        performance: {
            metrics: [95, 87, 92, 98, 89],
            dates: ['2025-01', '2025-02', '2025-03', '2025-04', '2025-05'],
            system: 'Production'
        }
    };
    
    if (!initialized) {
        return (
            <div className="dashboard loading">
                <h1>FACT Dashboard</h1>
                <div className="loading-indicator">
                    <div className="spinner"></div>
                    <p>Initializing FACT WASM...</p>
                </div>
            </div>
        );
    }
    
    return (
        <div className="dashboard">
            <header>
                <h1>FACT Analytics Dashboard</h1>
                {stats && (
                    <div className="stats-bar">
                        <span>Cache Hit Rate: {(stats.hitRate * 100).toFixed(1)}%</span>
                        <span>Cache Size: {stats.size}</span>
                        <span>Total Hits: {stats.hits}</span>
                    </div>
                )}
            </header>
            
            <div className="content">
                <div className="controls">
                    <h2>Sample Datasets</h2>
                    <div className="dataset-buttons">
                        {Object.entries(sampleDatasets).map(([name, dataset]) => (
                            <button
                                key={name}
                                onClick={() => processData(dataset)}
                                disabled={processing}
                                className="dataset-btn"
                            >
                                {name.charAt(0).toUpperCase() + name.slice(1)} Data
                            </button>
                        ))}
                    </div>
                    
                    <div className="template-selector">
                        <h3>Processing Templates</h3>
                        <select 
                            onChange={(e) => {
                                if (data) {
                                    processData(data.input, e.target.value);
                                }
                            }}
                            disabled={processing || !data}
                        >
                            <option value="analysis-basic">Basic Analysis</option>
                            <option value="pattern-detection">Pattern Detection</option>
                            <option value="data-aggregation">Data Aggregation</option>
                        </select>
                    </div>
                    
                    <button 
                        onClick={() => factRef.current.clearCache()}
                        className="clear-cache-btn"
                    >
                        Clear Cache
                    </button>
                </div>
                
                <div className="results">
                    {processing && (
                        <div className="processing">
                            <div className="spinner"></div>
                            <p>Processing data...</p>
                        </div>
                    )}
                    
                    {data && !processing && (
                        <div className="result-panels">
                            <div className="panel">
                                <h3>Input Data</h3>
                                <pre>{JSON.stringify(data.input, null, 2)}</pre>
                            </div>
                            
                            <div className="panel">
                                <h3>Analysis Results</h3>
                                <pre>{JSON.stringify(data.output, null, 2)}</pre>
                            </div>
                            
                            <div className="panel">
                                <h3>Metadata</h3>
                                <div className="metadata">
                                    <p>Processing Time: {data.metadata.processingTime}ms</p>
                                    <p>Cache Hit: {data.metadata.cacheHit ? '✅' : '❌'}</p>
                                    <p>Template: {data.metadata.template}</p>
                                </div>
                            </div>
                        </div>
                    )}
                </div>
            </div>
        </div>
    );
};

export default Dashboard;
```

## WASM Examples

### Browser Integration

```html
<!DOCTYPE html>
<html>
<head>
    <title>FACT WASM Demo</title>
    <style>
        body { font-family: Arial, sans-serif; max-width: 1200px; margin: 0 auto; padding: 20px; }
        .container { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        .panel { border: 1px solid #ddd; padding: 15px; border-radius: 5px; }
        textarea { width: 100%; height: 200px; font-family: monospace; }
        button { padding: 10px 20px; margin: 5px; background: #007acc; color: white; border: none; border-radius: 3px; cursor: pointer; }
        button:disabled { background: #ccc; cursor: not-allowed; }
        .stats { background: #f5f5f5; padding: 10px; border-radius: 3px; font-family: monospace; }
        .error { color: red; background: #ffe6e6; padding: 10px; border-radius: 3px; }
        .success { color: green; background: #e6ffe6; padding: 10px; border-radius: 3px; }
    </style>
</head>
<body>
    <h1>FACT WASM Browser Demo</h1>
    
    <div class="container">
        <div class="panel">
            <h2>Input Data</h2>
            <textarea id="inputData" placeholder="Enter JSON data...">
{
  "values": [100, 150, 120, 200, 180],
  "labels": ["Jan", "Feb", "Mar", "Apr", "May"],
  "category": "sales"
}
            </textarea>
            <div>
                <button id="analyzeBtn">Analyze Data</button>
                <button id="processBtn">Process with Template</button>
                <button id="clearCacheBtn">Clear Cache</button>
            </div>
            <div id="status"></div>
        </div>
        
        <div class="panel">
            <h2>Results</h2>
            <pre id="results"></pre>
            
            <h3>Cache Statistics</h3>
            <div id="cacheStats" class="stats"></div>
        </div>
    </div>
    
    <script type="module">
        import init, { FastCache, QueryProcessor, FACTManager } from './fact_wasm.js';
        
        class FACTDemo {
            constructor() {
                this.cache = null;
                this.processor = null;
                this.fact = null;
                this.initialized = false;
            }
            
            async initialize() {
                try {
                    document.getElementById('status').innerHTML = 
                        '<div class="success">Initializing FACT WASM...</div>';
                    
                    // Initialize WASM
                    await init();
                    
                    // Create FACT instances
                    this.cache = new FastCache(1000);
                    this.processor = new QueryProcessor();
                    this.fact = new FACTManager({
                        cacheSize: 2000,
                        defaultTTL: 300
                    });
                    
                    this.initialized = true;
                    this.updateUI();
                    this.updateCacheStats();
                    
                    document.getElementById('status').innerHTML = 
                        '<div class="success">✅ FACT WASM initialized successfully!</div>';
                    
                } catch (error) {
                    document.getElementById('status').innerHTML = 
                        `<div class="error">❌ Initialization failed: ${error.message}</div>`;
                }
            }
            
            updateUI() {
                const buttons = ['analyzeBtn', 'processBtn', 'clearCacheBtn'];
                buttons.forEach(id => {
                    document.getElementById(id).disabled = !this.initialized;
                });
            }
            
            updateCacheStats() {
                if (!this.initialized) return;
                
                const stats = this.cache.stats();
                document.getElementById('cacheStats').innerHTML = `
                    Hits: ${stats.hits}<br>
                    Misses: ${stats.misses}<br>
                    Hit Rate: ${(stats.hitRate * 100).toFixed(1)}%<br>
                    Size: ${stats.size}<br>
                    Evictions: ${stats.evictions}
                `;
            }
            
            async analyzeData() {
                try {
                    const inputText = document.getElementById('inputData').value;
                    const data = JSON.parse(inputText);
                    
                    document.getElementById('status').innerHTML = 
                        '<div class="success">Analyzing data...</div>';
                    
                    const start = performance.now();
                    const result = await this.fact.analyze(data);
                    const duration = performance.now() - start;
                    
                    document.getElementById('results').textContent = 
                        JSON.stringify(result, null, 2);
                    
                    document.getElementById('status').innerHTML = 
                        `<div class="success">✅ Analysis complete (${duration.toFixed(1)}ms)</div>`;
                    
                    this.updateCacheStats();
                    
                } catch (error) {
                    document.getElementById('status').innerHTML = 
                        `<div class="error">❌ Analysis failed: ${error.message}</div>`;
                }
            }
            
            async processData() {
                try {
                    const inputText = document.getElementById('inputData').value;
                    const data = JSON.parse(inputText);
                    
                    document.getElementById('status').innerHTML = 
                        '<div class="success">Processing with template...</div>';
                    
                    const start = performance.now();
                    const result = await this.fact.process(data, {
                        template: 'analysis-basic',
                        useCache: true
                    });
                    const duration = performance.now() - start;
                    
                    document.getElementById('results').textContent = 
                        JSON.stringify({
                            data: result.data,
                            metadata: result.metadata,
                            processingTime: `${duration.toFixed(1)}ms`
                        }, null, 2);
                    
                    document.getElementById('status').innerHTML = 
                        `<div class="success">✅ Processing complete (${duration.toFixed(1)}ms)</div>`;
                    
                    this.updateCacheStats();
                    
                } catch (error) {
                    document.getElementById('status').innerHTML = 
                        `<div class="error">❌ Processing failed: ${error.message}</div>`;
                }
            }
            
            clearCache() {
                if (!this.initialized) return;
                
                this.cache.clear();
                this.fact.clearCache();
                this.updateCacheStats();
                
                document.getElementById('status').innerHTML = 
                    '<div class="success">✅ Cache cleared</div>';
            }
            
            setupEventListeners() {
                document.getElementById('analyzeBtn').addEventListener('click', 
                    () => this.analyzeData());
                
                document.getElementById('processBtn').addEventListener('click', 
                    () => this.processData());
                
                document.getElementById('clearCacheBtn').addEventListener('click', 
                    () => this.clearCache());
            }
        }
        
        // Initialize demo
        const demo = new FACTDemo();
        demo.setupEventListeners();
        demo.initialize();
    </script>
</body>
</html>
```

## Integration Examples

### FastAPI + FACT

```python
from fastapi import FastAPI, HTTPException, BackgroundTasks
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from typing import Dict, Any, Optional, List
import asyncio
from src.core.driver import get_driver

app = FastAPI(title="FACT API", version="1.0.0")

# Enable CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Global FACT driver
fact_driver = None

@app.on_event("startup")
async def startup_event():
    global fact_driver
    fact_driver = await get_driver()
    print("✅ FACT driver initialized")

@app.on_event("shutdown")
async def shutdown_event():
    global fact_driver
    if fact_driver:
        await fact_driver.close()
    print("🔒 FACT driver closed")

# Request models
class QueryRequest(BaseModel):
    query: str
    context: Optional[Dict[str, Any]] = None
    use_cache: bool = True

class BatchQueryRequest(BaseModel):
    queries: List[str]
    context: Optional[Dict[str, Any]] = None
    use_cache: bool = True

# Response models
class QueryResponse(BaseModel):
    result: str
    processing_time_ms: float
    cache_hit: bool

class BatchQueryResponse(BaseModel):
    results: List[QueryResponse]
    total_processing_time_ms: float
    success_count: int

# API endpoints
@app.post("/api/query", response_model=QueryResponse)
async def process_query(request: QueryRequest):
    """Process a single query"""
    try:
        import time
        start_time = time.time()
        
        result = await fact_driver.process_query(
            request.query,
            context=request.context,
            use_cache=request.use_cache
        )
        
        processing_time = (time.time() - start_time) * 1000
        
        return QueryResponse(
            result=result,
            processing_time_ms=processing_time,
            cache_hit=True  # TODO: Get actual cache hit info
        )
        
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/api/batch", response_model=BatchQueryResponse)
async def process_batch_queries(request: BatchQueryRequest):
    """Process multiple queries in parallel"""
    try:
        import time
        start_time = time.time()
        
        # Process queries concurrently
        tasks = [
            fact_driver.process_query(
                query,
                context=request.context,
                use_cache=request.use_cache
            )
            for query in request.queries
        ]
        
        results = await asyncio.gather(*tasks, return_exceptions=True)
        
        # Build response
        query_responses = []
        success_count = 0
        
        for i, result in enumerate(results):
            if isinstance(result, Exception):
                query_responses.append(QueryResponse(
                    result=f"Error: {str(result)}",
                    processing_time_ms=0,
                    cache_hit=False
                ))
            else:
                query_responses.append(QueryResponse(
                    result=result,
                    processing_time_ms=0,  # Individual timing not available
                    cache_hit=True
                ))
                success_count += 1
        
        total_time = (time.time() - start_time) * 1000
        
        return BatchQueryResponse(
            results=query_responses,
            total_processing_time_ms=total_time,
            success_count=success_count
        )
        
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.get("/api/health")
async def health_check():
    """Health check endpoint"""
    try:
        stats = fact_driver.cache.stats()
        return {
            "status": "healthy",
            "cache": {
                "hit_rate": f"{stats.hit_rate:.2%}",
                "size": stats.size,
                "memory_usage_mb": stats.memory_usage / (1024 * 1024)
            }
        }
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.delete("/api/cache")
async def clear_cache():
    """Clear the cache"""
    try:
        await fact_driver.cache.clear()
        return {"message": "Cache cleared successfully"}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

## Real-World Applications

### Financial Data Pipeline

```python
import asyncio
import pandas as pd
from datetime import datetime, timedelta
from typing import List, Dict
from src.core.driver import get_driver

class FinancialDataPipeline:
    """Production financial data processing pipeline"""
    
    def __init__(self):
        self.driver = None
        self.processed_companies = []
        self.failed_companies = []
        
    async def initialize(self):
        """Initialize the pipeline"""
        self.driver = await get_driver()
        print("🏭 Financial Data Pipeline initialized")
    
    async def process_company_data(self, company_data: Dict) -> Dict:
        """Process individual company data"""
        try:
            company_name = company_data.get('name', 'Unknown')
            
            # Build comprehensive query
            query = f"""
            Analyze financial performance for {company_name}:
            - Revenue: {company_data.get('revenue', [])}
            - Profit margins: {company_data.get('margins', [])}
            - Sector: {company_data.get('sector', 'Unknown')}
            - Employee count: {company_data.get('employees', 0)}
            
            Provide:
            1. Financial health score (1-100)
            2. Growth trajectory analysis
            3. Risk assessment
            4. Investment recommendation
            5. Peer comparison within sector
            """
            
            result = await self.driver.process_query(query)
            
            return {
                'company': company_name,
                'analysis': result,
                'status': 'success',
                'processed_at': datetime.now().isoformat()
            }
            
        except Exception as e:
            return {
                'company': company_data.get('name', 'Unknown'),
                'error': str(e),
                'status': 'failed',
                'processed_at': datetime.now().isoformat()
            }
    
    async def process_sector_comparison(self, sector: str, companies: List[Dict]) -> Dict:
        """Generate sector-wide analysis"""
        company_names = [c.get('name', 'Unknown') for c in companies]
        
        query = f"""
        Perform sector analysis for {sector} with companies: {', '.join(company_names)}
        
        Provide:
        1. Sector performance overview
        2. Market leaders identification
        3. Emerging trends analysis
        4. Investment opportunities
        5. Risk factors
        6. Regulatory considerations
        """
        
        result = await self.driver.process_query(query)
        
        return {
            'sector': sector,
            'companies_analyzed': len(companies),
            'analysis': result,
            'generated_at': datetime.now().isoformat()
        }
    
    async def run_pipeline(self, data_file: str) -> Dict:
        """Run the complete pipeline"""
        print(f"🚀 Starting pipeline for {data_file}")
        
        # Load data
        df = pd.read_csv(data_file)
        companies = df.to_dict('records')
        
        print(f"📊 Loaded {len(companies)} companies")
        
        # Process companies in batches
        batch_size = 10
        results = []
        
        for i in range(0, len(companies), batch_size):
            batch = companies[i:i + batch_size]
            print(f"🔄 Processing batch {i//batch_size + 1} ({len(batch)} companies)")
            
            # Process batch concurrently
            batch_tasks = [
                self.process_company_data(company) 
                for company in batch
            ]
            
            batch_results = await asyncio.gather(*batch_tasks)
            results.extend(batch_results)
            
            # Track success/failure
            for result in batch_results:
                if result['status'] == 'success':
                    self.processed_companies.append(result['company'])
                else:
                    self.failed_companies.append(result['company'])
        
        # Generate sector analyses
        sectors = df['sector'].unique()
        sector_analyses = {}
        
        for sector in sectors:
            sector_companies = df[df['sector'] == sector].to_dict('records')
            sector_analysis = await self.process_sector_comparison(sector, sector_companies)
            sector_analyses[sector] = sector_analysis
        
        # Generate summary
        cache_stats = self.driver.cache.stats()
        
        summary = {
            'pipeline_summary': {
                'total_companies': len(companies),
                'successful': len(self.processed_companies),
                'failed': len(self.failed_companies),
                'success_rate': len(self.processed_companies) / len(companies),
                'sectors_analyzed': len(sectors)
            },
            'company_results': results,
            'sector_analyses': sector_analyses,
            'performance_metrics': {
                'cache_hit_rate': cache_stats.hit_rate,
                'total_queries': cache_stats.hits + cache_stats.misses,
                'cache_size': cache_stats.size
            },
            'completed_at': datetime.now().isoformat()
        }
        
        return summary

# Usage example
async def main():
    pipeline = FinancialDataPipeline()
    await pipeline.initialize()
    
    try:
        # Run pipeline
        results = await pipeline.run_pipeline('financial_data.csv')
        
        # Save results
        import json
        with open('pipeline_results.json', 'w') as f:
            json.dump(results, f, indent=2)
        
        # Print summary
        summary = results['pipeline_summary']
        print(f"\n📈 Pipeline Complete!")
        print(f"✅ Successfully processed: {summary['successful']}/{summary['total_companies']}")
        print(f"📊 Success rate: {summary['success_rate']:.1%}")
        print(f"🏢 Sectors analyzed: {summary['sectors_analyzed']}")
        print(f"💾 Cache hit rate: {results['performance_metrics']['cache_hit_rate']:.1%}")
        
    finally:
        await pipeline.driver.close()

# Run pipeline
if __name__ == "__main__":
    asyncio.run(main())
```

---

This comprehensive examples page demonstrates FACT usage across all platforms with real-world scenarios. Each example includes error handling, performance monitoring, and best practices for production use.