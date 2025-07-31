# API Reference

Complete API documentation for FACT across all supported languages and platforms.

## 📚 Table of Contents

- [Python API](#python-api)
- [Rust API](#rust-api)
- [JavaScript/WASM API](#javascriptwasm-api)
- [REST API](#rest-api)
- [Common Types](#common-types)
- [Error Handling](#error-handling)

## Python API

### Core Classes

#### `FACTDriver`

The main entry point for FACT operations.

```python
class FACTDriver:
    """Main FACT system driver"""
    
    def __init__(self, config: Optional[Config] = None):
        """
        Initialize FACT driver.
        
        Args:
            config: Optional configuration object
        """
    
    async def initialize(self) -> None:
        """Initialize all components (database, cache, tools)"""
    
    async def process_query(
        self,
        query: str,
        context: Optional[Dict[str, Any]] = None,
        use_cache: bool = True,
        timeout: Optional[float] = None
    ) -> str:
        """
        Process a natural language query.
        
        Args:
            query: Natural language query
            context: Optional context dictionary
            use_cache: Whether to use cache (default: True)
            timeout: Query timeout in seconds
            
        Returns:
            Processed response as string
            
        Raises:
            QueryError: If query processing fails
            TimeoutError: If query exceeds timeout
        """
    
    async def close(self) -> None:
        """Clean up resources"""
```

#### `Cache`

Cache management interface.

```python
class Cache:
    """Intelligent caching system"""
    
    def __init__(
        self,
        max_size: int = 10000,
        ttl: int = 3600,
        storage_path: Optional[str] = None
    ):
        """
        Initialize cache.
        
        Args:
            max_size: Maximum cache entries
            ttl: Default time-to-live in seconds
            storage_path: Optional disk storage path
        """
    
    async def get(
        self,
        key: str,
        default: Any = None
    ) -> Optional[Any]:
        """Get value from cache"""
    
    async def set(
        self,
        key: str,
        value: Any,
        ttl: Optional[int] = None
    ) -> None:
        """Set value in cache with optional TTL"""
    
    async def delete(self, key: str) -> bool:
        """Delete key from cache"""
    
    async def clear(self) -> None:
        """Clear all cache entries"""
    
    def stats(self) -> CacheStats:
        """Get cache statistics"""
```

#### `Tool`

Base class for custom tools.

```python
class Tool(ABC):
    """Abstract base class for tools"""
    
    @property
    @abstractmethod
    def name(self) -> str:
        """Tool name"""
    
    @property
    @abstractmethod
    def description(self) -> str:
        """Tool description"""
    
    @abstractmethod
    async def execute(
        self,
        params: Dict[str, Any]
    ) -> Dict[str, Any]:
        """
        Execute tool with parameters.
        
        Args:
            params: Tool parameters
            
        Returns:
            Execution result
            
        Raises:
            ToolError: If execution fails
        """
```

### Configuration

```python
@dataclass
class Config:
    """FACT configuration"""
    
    # API Configuration
    anthropic_api_key: str
    arcade_api_key: Optional[str] = None
    claude_model: str = "claude-3-sonnet-20240229"
    
    # Cache Configuration
    cache_enabled: bool = True
    cache_max_size: int = 10000
    cache_ttl: int = 3600
    cache_prefix: str = "fact_v1"
    
    # Database Configuration
    database_path: str = "fact.db"
    database_read_only: bool = True
    
    # Performance Configuration
    max_concurrent_queries: int = 10
    query_timeout: float = 30.0
    
    # Security Configuration
    enable_sql_sanitization: bool = True
    max_query_length: int = 10000
    allowed_sql_operations: List[str] = field(
        default_factory=lambda: ["SELECT"]
    )
```

### Exceptions

```python
class FACTError(Exception):
    """Base exception for FACT errors"""

class QueryError(FACTError):
    """Query processing error"""

class CacheError(FACTError):
    """Cache operation error"""

class ToolError(FACTError):
    """Tool execution error"""

class ConfigError(FACTError):
    """Configuration error"""

class SecurityError(FACTError):
    """Security violation error"""
```

### Usage Examples

```python
import asyncio
from src.core.driver import FACTDriver
from src.core.config import Config

async def main():
    # Configure FACT
    config = Config(
        anthropic_api_key="your-key",
        cache_max_size=5000,
        query_timeout=60.0
    )
    
    # Initialize driver
    driver = FACTDriver(config)
    await driver.initialize()
    
    try:
        # Process query
        response = await driver.process_query(
            "What is the total revenue for Q1 2025?",
            context={"user_id": "123", "session": "abc"},
            timeout=30.0
        )
        print(response)
        
        # Get cache stats
        stats = driver.cache.stats()
        print(f"Cache hit rate: {stats.hit_rate:.2%}")
        
    finally:
        await driver.close()

asyncio.run(main())
```

## Rust API

### Core Structs

#### `Fact`

Main FACT interface.

```rust
pub struct Fact {
    engine: Arc<FactEngine>,
    cache: Arc<Cache>,
    templates: Arc<TemplateRegistry>,
}

impl Fact {
    /// Create new FACT instance
    pub fn new() -> Self {
        Self::default()
    }
    
    /// Create with configuration
    pub fn with_config(config: Config) -> Result<Self> {
        // Implementation
    }
    
    /// Process data with template
    pub async fn process(
        &self,
        data: Value,
        template: &str
    ) -> Result<ProcessResult> {
        // Implementation
    }
    
    /// Get cache reference
    pub fn cache(&self) -> &Arc<Cache> {
        &self.cache
    }
    
    /// Get template registry
    pub fn templates(&self) -> &Arc<TemplateRegistry> {
        &self.templates
    }
}
```

#### `Cache`

Thread-safe caching system.

```rust
pub struct Cache {
    inner: Arc<Mutex<LruCache<String, CacheEntry>>>,
    stats: Arc<Mutex<CacheStats>>,
    config: CacheConfig,
}

impl Cache {
    /// Create new cache
    pub fn new(capacity: usize) -> Self {
        // Implementation
    }
    
    /// Get value from cache
    pub fn get(&self, key: &str) -> Option<Value> {
        // Implementation
    }
    
    /// Set value in cache
    pub fn set(
        &self,
        key: String,
        value: Value,
        ttl: Option<Duration>
    ) {
        // Implementation
    }
    
    /// Clear cache
    pub fn clear(&self) {
        // Implementation
    }
    
    /// Get statistics
    pub fn stats(&self) -> CacheStats {
        // Implementation
    }
}
```

#### `Template`

Cognitive template definition.

```rust
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Template {
    pub name: String,
    pub description: String,
    pub operations: Vec<Operation>,
    pub cache_hints: Option<CacheHints>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum Operation {
    Transform(TransformOp),
    Analyze(AnalyzeOp),
    Filter(FilterOp),
    Aggregate(AggregateOp),
}

impl Template {
    /// Create new template
    pub fn new(name: String) -> Self {
        // Implementation
    }
    
    /// Add operation
    pub fn add_operation(mut self, op: Operation) -> Self {
        self.operations.push(op);
        self
    }
    
    /// Execute template
    pub async fn execute(&self, data: Value) -> Result<Value> {
        // Implementation
    }
}
```

### Types and Traits

```rust
/// Result type alias
pub type Result<T> = std::result::Result<T, Error>;

/// Error types
#[derive(Debug, thiserror::Error)]
pub enum Error {
    #[error("Cache error: {0}")]
    Cache(String),
    
    #[error("Template error: {0}")]
    Template(String),
    
    #[error("Processing error: {0}")]
    Processing(String),
    
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),
    
    #[error("JSON error: {0}")]
    Json(#[from] serde_json::Error),
}

/// Process result
#[derive(Debug, Serialize, Deserialize)]
pub struct ProcessResult {
    pub data: Value,
    pub metadata: ProcessMetadata,
}

/// Process metadata
#[derive(Debug, Serialize, Deserialize)]
pub struct ProcessMetadata {
    pub processing_time_ms: u64,
    pub cache_hit: bool,
    pub template_used: String,
    pub operations_count: usize,
}

/// Cache statistics
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CacheStats {
    pub hits: u64,
    pub misses: u64,
    pub evictions: u64,
    pub current_size: usize,
    pub memory_usage_bytes: usize,
}
```

### Usage Examples

```rust
use fact_tools::{Fact, Template, Operation};
use serde_json::json;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Create FACT instance
    let fact = Fact::new();
    
    // Process with built-in template
    let data = json!({
        "values": vec![1, 2, 3, 4, 5],
        "operation": "analyze"
    });
    
    let result = fact.process(data, "analysis-basic").await?;
    println!("Result: {}", serde_json::to_string_pretty(&result)?);
    
    // Create custom template
    let template = Template::new("custom".to_string())
        .add_operation(Operation::Transform(TransformOp {
            field: "values".to_string(),
            transform_type: TransformType::Normalize,
        }))
        .add_operation(Operation::Analyze(AnalyzeOp {
            metrics: vec!["mean", "std_dev"],
        }));
    
    // Register and use custom template
    fact.templates().register(template)?;
    let custom_result = fact.process(data, "custom").await?;
    
    // Check cache stats
    let stats = fact.cache().stats();
    println!("Cache hit rate: {:.2}%", 
        stats.hits as f64 / (stats.hits + stats.misses) as f64 * 100.0
    );
    
    Ok(())
}
```

## JavaScript/WASM API

### Core Classes

#### `FastCache`

High-performance caching for JavaScript.

```typescript
export class FastCache {
    /**
     * Create new cache instance
     * @param maxSize - Maximum number of entries
     */
    constructor(maxSize: number);
    
    /**
     * Get value from cache
     * @param key - Cache key
     * @returns Cached value or null
     */
    get(key: string): string | null;
    
    /**
     * Set value in cache
     * @param key - Cache key
     * @param value - Value to cache
     * @param ttl - Time to live in seconds
     */
    set(key: string, value: string, ttl?: number): void;
    
    /**
     * Delete entry from cache
     * @param key - Cache key
     * @returns true if deleted
     */
    delete(key: string): boolean;
    
    /**
     * Clear all entries
     */
    clear(): void;
    
    /**
     * Get cache statistics
     * @returns Cache stats object
     */
    stats(): CacheStats;
    
    /**
     * Get current size
     * @returns Number of entries
     */
    size(): number;
}
```

#### `QueryProcessor`

Query processing interface.

```typescript
export class QueryProcessor {
    /**
     * Create new processor
     */
    constructor();
    
    /**
     * Process query
     * @param query - JSON query string
     * @returns Processed result as JSON string
     */
    process(query: string): string;
    
    /**
     * Analyze data
     * @param data - JSON data string
     * @returns Analysis result as JSON string
     */
    analyze(data: string): string;
    
    /**
     * Process with template
     * @param data - JSON data string
     * @param template - Template name
     * @returns Process result as JSON string
     */
    processWithTemplate(data: string, template: string): string;
}
```

#### `FACTManager`

High-level FACT interface.

```typescript
export class FACTManager {
    private cache: FastCache;
    private processor: QueryProcessor;
    
    /**
     * Initialize FACT manager
     * @param config - Configuration options
     */
    constructor(config?: FACTConfig);
    
    /**
     * Process data with caching
     * @param data - Input data
     * @param options - Processing options
     * @returns Promise with result
     */
    async process(
        data: any,
        options?: ProcessOptions
    ): Promise<ProcessResult>;
    
    /**
     * Analyze data patterns
     * @param data - Input data
     * @returns Promise with analysis
     */
    async analyze(data: any): Promise<AnalysisResult>;
    
    /**
     * Get cache statistics
     * @returns Cache stats
     */
    getCacheStats(): CacheStats;
    
    /**
     * Clear all caches
     */
    clearCache(): void;
}
```

### Types

```typescript
interface FACTConfig {
    cacheSize?: number;
    defaultTTL?: number;
    enableLogging?: boolean;
}

interface ProcessOptions {
    template?: string;
    useCache?: boolean;
    ttl?: number;
}

interface ProcessResult {
    data: any;
    metadata: {
        processingTime: number;
        cacheHit: boolean;
        template: string;
    };
}

interface AnalysisResult {
    summary: {
        count: number;
        sum?: number;
        average?: number;
        min?: number;
        max?: number;
    };
    patterns?: string[];
    confidence: number;
}

interface CacheStats {
    hits: number;
    misses: number;
    hitRate: number;
    size: number;
    evictions: number;
}
```

### Usage Examples

```typescript
import init, { FastCache, QueryProcessor, FACTManager } from 'fact-wasm';

// Initialize WASM
await init();

// Basic usage
const cache = new FastCache(1000);
cache.set('key1', 'value1', 300);
const value = cache.get('key1');

// Query processing
const processor = new QueryProcessor();
const result = processor.analyze(JSON.stringify({
    values: [1, 2, 3, 4, 5]
}));

// High-level API
const fact = new FACTManager({
    cacheSize: 5000,
    defaultTTL: 600,
    enableLogging: true
});

const analysis = await fact.analyze({
    sales: [1000, 1200, 980, 1500, 1800],
    dates: ['2025-01', '2025-02', '2025-03', '2025-04', '2025-05']
});

console.log('Trend:', analysis.patterns);
console.log('Growth rate:', analysis.summary.average);

// React integration
function DataProcessor() {
    const [result, setResult] = useState(null);
    const fact = useRef(new FACTManager());
    
    const processData = async (data) => {
        const processed = await fact.current.process(data, {
            template: 'financial-analysis',
            useCache: true
        });
        setResult(processed);
    };
    
    return (
        <div>
            <button onClick={() => processData(inputData)}>
                Process
            </button>
            {result && <ResultDisplay data={result} />}
        </div>
    );
}
```

## REST API

### Endpoints

#### `POST /api/query`

Process a natural language query.

**Request:**
```json
{
    "query": "What is the total revenue for Q1 2025?",
    "context": {
        "user_id": "123",
        "session": "abc"
    },
    "options": {
        "use_cache": true,
        "timeout": 30
    }
}
```

**Response:**
```json
{
    "status": "success",
    "data": {
        "answer": "The total revenue for Q1 2025 is $15.3 billion",
        "details": {
            "companies": 45,
            "sectors": ["tech", "healthcare", "finance"]
        }
    },
    "metadata": {
        "processing_time_ms": 85,
        "cache_hit": true,
        "query_id": "q_123456"
    }
}
```

#### `GET /api/cache/stats`

Get cache statistics.

**Response:**
```json
{
    "hits": 8523,
    "misses": 1477,
    "hit_rate": 0.852,
    "size": 4523,
    "max_size": 10000,
    "memory_usage_mb": 45.2,
    "evictions": 234
}
```

#### `DELETE /api/cache`

Clear cache.

**Response:**
```json
{
    "status": "success",
    "cleared_entries": 4523
}
```

#### `GET /api/health`

Health check endpoint.

**Response:**
```json
{
    "status": "healthy",
    "version": "1.0.0",
    "uptime_seconds": 3600,
    "components": {
        "cache": "healthy",
        "database": "healthy",
        "api": "healthy"
    }
}
```

### Authentication

```http
Authorization: Bearer <api-key>
Content-Type: application/json
```

### Rate Limiting

- 100 requests per minute per API key
- 1000 requests per hour per API key
- Burst limit: 10 requests per second

### Error Responses

```json
{
    "error": {
        "code": "RATE_LIMIT_EXCEEDED",
        "message": "Rate limit exceeded. Try again in 60 seconds.",
        "details": {
            "limit": 100,
            "window": "1m",
            "retry_after": 60
        }
    }
}
```

## Common Types

### Error Codes

| Code | Description |
|------|-------------|
| `INVALID_REQUEST` | Malformed request |
| `AUTHENTICATION_FAILED` | Invalid API key |
| `RATE_LIMIT_EXCEEDED` | Too many requests |
| `QUERY_TIMEOUT` | Query exceeded timeout |
| `CACHE_ERROR` | Cache operation failed |
| `DATABASE_ERROR` | Database operation failed |
| `INTERNAL_ERROR` | Internal server error |

### Status Codes

- `200 OK` - Success
- `400 Bad Request` - Invalid request
- `401 Unauthorized` - Authentication required
- `429 Too Many Requests` - Rate limited
- `500 Internal Server Error` - Server error

## Error Handling

### Python

```python
from fact.exceptions import FACTError, QueryError, CacheError

try:
    result = await driver.process_query(query)
except QueryError as e:
    logger.error(f"Query failed: {e}")
    # Handle query error
except CacheError as e:
    logger.warning(f"Cache error: {e}")
    # Fallback to direct processing
except FACTError as e:
    logger.error(f"FACT error: {e}")
    # General error handling
```

### Rust

```rust
match fact.process(data, template).await {
    Ok(result) => {
        // Handle success
    }
    Err(Error::Cache(msg)) => {
        // Handle cache error
    }
    Err(Error::Template(msg)) => {
        // Handle template error
    }
    Err(e) => {
        // Handle other errors
    }
}
```

### JavaScript

```javascript
try {
    const result = await fact.process(data);
} catch (error) {
    if (error.name === 'CacheError') {
        // Handle cache error
    } else if (error.name === 'ProcessingError') {
        // Handle processing error
    } else {
        // Handle general error
    }
}
```

---

For more examples and integration patterns, see the [Examples](Examples) page.