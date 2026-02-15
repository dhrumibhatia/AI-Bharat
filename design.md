# Design Document: AWS RAG Pension Assistant

## Overview

This design describes a Python-based Retrieval-Augmented Generation (RAG) system built on AWS services to assist widows in Gujarat with pension scheme applications. The system provides voice-first interactions in Gujarati and English, document processing capabilities, and accurate information retrieval using semantic search.

The architecture leverages AWS managed services to minimize operational overhead while ensuring scalability, security, and cost-effectiveness. The core RAG pipeline combines AWS Bedrock for embeddings and text generation, a vector database for semantic search, AWS Transcribe for speech-to-text, AWS Polly for text-to-speech, and AWS Textract for document analysis.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    Client[React Frontend]
    
    subgraph "API Layer"
        APIGW[API Gateway]
        Auth[Cognito]
    end
    
    subgraph "Compute Layer"
        QueryLambda[Query Lambda]
        VoiceLambda[Voice Lambda]
        DocLambda[Document Lambda]
        IngestLambda[Ingestion Lambda]
    end
    
    subgraph "AI/ML Services"
        Bedrock[AWS Bedrock]
        Transcribe[AWS Transcribe]
        Polly[AWS Polly]
        Textract[AWS Textract]
    end
    
    subgraph "Storage Layer"
        S3[S3 Bucket]
        VectorDB[Vector Database<br/>OpenSearch Serverless]
        DynamoDB[DynamoDB<br/>Session Store]
    end
    
    subgraph "Monitoring"
        CloudWatch[CloudWatch Logs & Metrics]
        Alarms[CloudWatch Alarms]
    end
    
    Client -->|HTTPS| APIGW
    APIGW -->|Authenticate| Auth
    APIGW --> QueryLambda
    APIGW --> VoiceLambda
    APIGW --> DocLambda
    
    S3 -->|Trigger| IngestLambda
    
    QueryLambda --> Bedrock
    QueryLambda --> VectorDB
    QueryLambda --> DynamoDB
    
    VoiceLambda --> Transcribe
    VoiceLambda --> Polly
    VoiceLambda --> S3
    VoiceLambda --> QueryLambda
    
    DocLambda --> Textract
    DocLambda --> S3
    DocLambda --> Bedrock
    
    IngestLambda --> Bedrock
    IngestLambda --> VectorDB
    IngestLambda --> S3
    
    QueryLambda --> CloudWatch
    VoiceLambda --> CloudWatch
    DocLambda --> CloudWatch
    IngestLambda --> CloudWatch
    
    CloudWatch --> Alarms
```

### Component Responsibilities

1. **API Gateway**: Entry point for all client requests, handles routing, throttling, and CORS
2. **Lambda Functions**: Serverless compute for business logic, isolated by functionality
3. **AWS Bedrock**: Foundation models for embeddings (Titan Embeddings) and text generation (Claude 3 or Titan)
4. **OpenSearch Serverless**: Vector database for semantic search with k-NN capabilities
5. **S3**: Object storage for documents, audio files, and processed artifacts
6. **DynamoDB**: Session management and conversation history storage
7. **AWS Transcribe**: Speech-to-text with Gujarati language support
8. **AWS Polly**: Text-to-speech with Gujarati voice (Aditi)
9. **AWS Textract**: Document text extraction and analysis
10. **CloudWatch**: Centralized logging, metrics, and alerting

## Components and Interfaces

### 1. Query Lambda Function

**Purpose**: Handles text-based queries through the RAG pipeline

**Input Interface**:
```python
{
    "query": str,              # User query text
    "session_id": str,         # Session identifier for context
    "language": str,           # "gu" or "en"
    "filters": {               # Optional filters
        "document_type": str,
        "date_range": {
            "start": str,
            "end": str
        }
    },
    "top_k": int              # Number of chunks to retrieve (default: 5)
}
```

**Output Interface**:
```python
{
    "response": str,           # Generated answer
    "sources": [               # Source citations
        {
            "document": str,
            "page": int,
            "relevance_score": float,
            "excerpt": str
        }
    ],
    "session_id": str,
    "language": str,
    "timestamp": str
}
```

**Key Functions**:
- `handle_query(event, context)`: Main Lambda handler
- `retrieve_context(query_embedding, filters, top_k)`: Semantic search
- `generate_response(query, context, conversation_history, language)`: LLM generation
- `manage_session(session_id, query, response)`: Session state management

### 2. Voice Lambda Function

**Purpose**: Handles voice input/output processing

**Input Interface (Voice Query)**:
```python
{
    "audio_url": str,          # S3 URL or base64 encoded audio
    "session_id": str,
    "output_format": str       # "text" or "audio"
}
```

**Output Interface**:
```python
{
    "transcription": str,      # Transcribed text
    "response_text": str,      # Generated response
    "response_audio_url": str, # S3 presigned URL (if audio output)
    "language": str,           # Detected language
    "session_id": str
}
```

**Key Functions**:
- `handle_voice_query(event, context)`: Main Lambda handler
- `transcribe_audio(audio_url)`: Speech-to-text conversion
- `detect_language(transcription)`: Language detection
- `synthesize_speech(text, language)`: Text-to-speech conversion
- `generate_presigned_url(s3_key, expiration)`: Temporary URL generation

### 3. Document Lambda Function

**Purpose**: Processes uploaded documents and analyzes eligibility

**Input Interface**:
```python
{
    "document_url": str,       # S3 URL or base64 encoded image
    "document_type": str,      # "aadhaar", "income_cert", "bank_passbook", etc.
    "user_id": str,
    "analyze_eligibility": bool
}
```

**Output Interface**:
```python
{
    "document_id": str,
    "extracted_fields": {      # Structured data
        "name": str,
        "date_of_birth": str,
        "income": float,
        # ... other fields
    },
    "missing_fields": [str],   # Required fields not found
    "eligibility": {
        "eligible": bool,
        "scheme": str,
        "reasons": [str],
        "confidence": float
    },
    "document_url": str        # Processed document URL
}
```

**Key Functions**:
- `handle_document_upload(event, context)`: Main Lambda handler
- `extract_text(document_url)`: OCR using Textract
- `identify_document_type(extracted_text)`: Document classification
- `validate_fields(extracted_fields, document_type)`: Field validation
- `check_eligibility(extracted_fields)`: Eligibility assessment using RAG

### 4. Ingestion Lambda Function

**Purpose**: Processes scheme documents and populates knowledge base

**Trigger**: S3 event when documents are uploaded to ingestion bucket

**Processing Flow**:
1. Extract text from document (PDF/DOCX)
2. Split into chunks (500 tokens, 50 token overlap)
3. Generate embeddings using Bedrock Titan Embeddings
4. Store in OpenSearch with metadata
5. Update ingestion status in DynamoDB

**Key Functions**:
- `handle_s3_event(event, context)`: Main Lambda handler
- `extract_document_text(s3_key)`: Text extraction
- `chunk_text(text, chunk_size, overlap)`: Text chunking
- `generate_embeddings(chunks)`: Batch embedding generation
- `index_chunks(chunks, embeddings, metadata)`: Vector DB indexing

### 5. RAG Core Module

**Purpose**: Reusable RAG pipeline logic shared across Lambda functions

**Key Classes**:

```python
class EmbeddingService:
    """Handles embedding generation using AWS Bedrock"""
    def embed_text(self, text: str) -> List[float]
    def embed_batch(self, texts: List[str]) -> List[List[float]]

class VectorStore:
    """Interface to OpenSearch vector database"""
    def search(self, query_embedding: List[float], top_k: int, filters: dict) -> List[Document]
    def index(self, documents: List[Document], embeddings: List[List[float]]) -> bool
    def delete(self, document_ids: List[str]) -> bool

class LLMService:
    """Handles text generation using AWS Bedrock"""
    def generate(self, prompt: str, max_tokens: int, temperature: float) -> str
    def generate_with_context(self, query: str, context: List[Document], 
                             conversation_history: List[dict], language: str) -> str

class SessionManager:
    """Manages conversation sessions in DynamoDB"""
    def create_session(self, user_id: str) -> str
    def get_session(self, session_id: str) -> dict
    def update_session(self, session_id: str, query: str, response: str) -> bool
    def expire_session(self, session_id: str) -> bool

class DocumentChunker:
    """Splits documents into semantic chunks"""
    def chunk_by_tokens(self, text: str, chunk_size: int, overlap: int) -> List[str]
    def chunk_by_sentences(self, text: str, max_sentences: int) -> List[str]
```

## Data Models

### Document Chunk (OpenSearch)

```python
{
    "chunk_id": str,           # Unique identifier
    "document_id": str,        # Source document ID
    "document_name": str,      # Source document name
    "document_type": str,      # "scheme_info", "faq", "eligibility", "procedure"
    "chunk_text": str,         # Actual text content
    "embedding": List[float],  # 1536-dimensional vector (Titan Embeddings)
    "metadata": {
        "page_number": int,
        "section": str,
        "language": str,       # "gu" or "en"
        "upload_date": str,
        "scheme_name": str
    },
    "created_at": str,
    "updated_at": str
}
```

### Session (DynamoDB)

```python
{
    "session_id": str,         # Partition key
    "user_id": str,
    "conversation_history": [
        {
            "role": str,       # "user" or "assistant"
            "content": str,
            "timestamp": str
        }
    ],
    "language": str,
    "created_at": str,
    "last_activity": str,
    "ttl": int                 # DynamoDB TTL for auto-expiration
}
```

### Document Metadata (DynamoDB)

```python
{
    "document_id": str,        # Partition key
    "user_id": str,
    "document_type": str,
    "s3_key": str,
    "extracted_fields": dict,
    "processing_status": str,  # "pending", "completed", "failed"
    "upload_date": str,
    "expiry_date": str,        # Auto-delete after 7 days
    "ttl": int
}
```

### API Response Envelope

```python
{
    "success": bool,
    "data": dict,              # Response payload
    "error": {                 # Present only if success=false
        "code": str,
        "message": str,
        "details": dict
    },
    "metadata": {
        "request_id": str,
        "timestamp": str,
        "latency_ms": int
    }
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property Reflection

After analyzing all acceptance criteria, I've identified several areas where properties can be consolidated:

1. **Storage properties (1.1, 4.1, 6.1)**: All test that files are stored in S3. Can be combined into one property about S3 storage.

2. **Embedding properties (1.3, 2.1)**: Both test embedding generation. Can be combined to verify consistent embedding dimensions.

3. **Metadata preservation (1.4, 2.4)**: Both test that metadata is preserved. Can be combined into one comprehensive property.

4. **Format support (1.5, 4.5)**: Both test multiple format support. Keep separate as they test different types (documents vs audio).

5. **Language consistency (3.3, 5.2, 9.3)**: All test language preservation/selection. Can be combined into one property about language handling.

6. **API response format (8.5, 6.6)**: Both test structured output format. Can be combined into one property about response schema.

7. **Session management (7.1, 7.5, 7.6)**: All test session lifecycle. Can be combined into comprehensive session properties.

8. **Logging properties (9.1, 9.2, 9.6)**: All test logging behavior. Can be combined into one property about comprehensive logging.

### Core Properties

**Property 1: Document Ingestion Round Trip**
*For any* valid scheme document (PDF, DOCX, or text), when ingested into the system, extracting text, chunking, generating embeddings, and storing in the Knowledge_Base should preserve the document's content and metadata such that retrieval returns semantically equivalent information.
**Validates: Requirements 1.1, 1.2, 1.3, 1.4**

**Property 2: Chunk Size Constraints**
*For any* text input and chunking parameters (size, overlap), all generated chunks should respect the maximum size constraint and consecutive chunks should have the specified overlap.
**Validates: Requirements 1.2**

**Property 3: Duplicate Detection Idempotence**
*For any* scheme document, ingesting it multiple times should result in the same Knowledge_Base state as ingesting it once (no duplicate entries).
**Validates: Requirements 1.6**

**Property 4: Embedding Dimension Consistency**
*For any* text input (query or document chunk), the generated embedding should have the same dimensionality (1536 for Titan Embeddings) regardless of input length or language.
**Validates: Requirements 1.3, 2.1**

**Property 5: Semantic Search Ordering**
*For any* query embedding and Knowledge_Base state, retrieved chunks should be ordered by descending similarity score, and all scores should be within [0, 1].
**Validates: Requirements 2.2**

**Property 6: Top-K Retrieval Constraint**
*For any* query and top-k parameter, the number of retrieved chunks should equal min(k, total_matching_chunks), and all chunks should meet the similarity threshold.
**Validates: Requirements 2.3, 2.6**

**Property 7: Metadata Preservation**
*For any* document chunk stored in Knowledge_Base, retrieving it should return all associated metadata fields (document_id, page_number, document_type, language) unchanged.
**Validates: Requirements 1.4, 2.4**

**Property 8: Filter Compliance**
*For any* query with filters (document_type, date_range, scheme_category), all retrieved chunks should match the filter criteria.
**Validates: Requirements 2.5**

**Property 9: Prompt Construction Completeness**
*For any* query and retrieved context chunks, the constructed prompt should contain both the original query text and all retrieved chunk texts.
**Validates: Requirements 3.1**

**Property 10: Language Preservation**
*For any* input (text query or audio) in a specific language (Gujarati or English), the system should detect the language correctly and generate responses in the same language, using the appropriate voice for TTS.
**Validates: Requirements 3.3, 4.3, 5.2, 9.3, 12.2, 12.6**

**Property 11: Source Citation Inclusion**
*For any* generated response, the output should include citations with document names and page numbers for all context chunks used in generation.
**Validates: Requirements 3.4**

**Property 12: Audio Processing Pipeline**
*For any* valid audio file (MP3, WAV, OGG), the Voice_Interface should store it in S3, transcribe it to text, and pass the transcription to the Query_Engine.
**Validates: Requirements 4.1, 4.2, 4.4, 4.5**

**Property 13: TTS Round Trip Storage**
*For any* text response, synthesizing speech should produce an audio file stored in S3 with a presigned URL that expires after the configured time period.
**Validates: Requirements 5.1, 5.3**

**Property 14: Speech Parameter Variation**
*For any* text input, generating speech with different rate or volume parameters should produce different audio outputs (different file sizes or durations).
**Validates: Requirements 5.5**

**Property 15: Document Storage and Extraction**
*For any* uploaded document image, the Document_Processor should store it in S3 and extract text using Textract.
**Validates: Requirements 6.1, 6.2**

**Property 16: Document Type Classification**
*For any* document with extracted text, the system should classify it into one of the known document types (Aadhaar, income certificate, bank passbook, etc.) or return "unknown".
**Validates: Requirements 6.3**

**Property 17: Field Validation Completeness**
*For any* document type and extracted fields, validation should check all required fields for that document type and return a list of missing fields.
**Validates: Requirements 6.4**

**Property 18: Eligibility Report Structure**
*For any* document analysis, the returned report should contain all required fields: extracted_fields, missing_fields, eligibility status, and confidence score.
**Validates: Requirements 6.6**

**Property 19: Session ID Uniqueness**
*For any* two session creation requests, the generated session IDs should be unique.
**Validates: Requirements 7.1**

**Property 20: Conversation History Accumulation**
*For any* session, after N queries and responses, the conversation history should contain exactly 2N entries (N user messages and N assistant messages) in chronological order.
**Validates: Requirements 7.2**

**Property 21: Context Inclusion in Follow-ups**
*For any* follow-up query in an active session, the prompt sent to the LLM should include the previous conversation history.
**Validates: Requirements 7.3**

**Property 22: Session Termination Cleanup**
*For any* session, after explicit termination or expiration, attempting to retrieve the session should return an error or empty result.
**Validates: Requirements 7.5, 7.6**

**Property 23: Authentication Token Validation**
*For any* API request with an authentication token, the system should validate it and reject requests with invalid or expired tokens with HTTP 401.
**Validates: Requirements 8.4**

**Property 24: Response Schema Consistency**
*For any* API response (success or error), it should conform to the standard response envelope schema with success, data/error, and metadata fields.
**Validates: Requirements 8.5, 6.6**

**Property 25: Comprehensive Logging**
*For any* API request or error, the system should create log entries in CloudWatch containing timestamp, request_id, user_id, operation, and outcome.
**Validates: Requirements 9.1, 9.2, 9.6**

**Property 26: Error Status Code Correctness**
*For any* error condition, the system should return the appropriate HTTP status code: 400 for client errors, 401 for authentication failures, 429 for rate limits, 500 for server errors, 503 for retriable errors.
**Validates: Requirements 9.4, 8.6**

**Property 27: PII Anonymization**
*For any* conversation history containing personally identifiable information (names, phone numbers, addresses), the stored version should have PII fields anonymized or redacted.
**Validates: Requirements 11.3**

**Property 28: Document TTL Configuration**
*For any* uploaded user document, the S3 object and DynamoDB record should have TTL set to 7 days from upload time.
**Validates: Requirements 11.4**

**Property 29: Gujarati Unicode Handling**
*For any* text input containing Gujarati Unicode characters (U+0A80 to U+0AFF), the system should process, store, and retrieve it without corruption or mojibake.
**Validates: Requirements 12.2**

**Property 30: Gujarati Voice Selection**
*For any* text in Gujarati language, the TTS system should use the Gujarati voice (Aditi) rather than English voices.
**Validates: Requirements 12.5**

## Error Handling

### Error Categories

1. **Client Errors (4xx)**
   - Invalid input format
   - Missing required fields
   - Authentication failures
   - Rate limit exceeded

2. **Server Errors (5xx)**
   - AWS service unavailable
   - Database connection failures
   - Timeout errors
   - Internal processing errors

3. **Retriable Errors**
   - Temporary AWS service throttling
   - Network timeouts
   - Database connection timeouts

4. **Non-Retriable Errors**
   - Invalid authentication credentials
   - Malformed requests
   - Unsupported file formats

### Error Response Format

All errors follow the standard response envelope:

```python
{
    "success": false,
    "error": {
        "code": "ERROR_CODE",
        "message": "User-friendly message in appropriate language",
        "details": {
            "field": "specific_field",
            "reason": "detailed_reason"
        }
    },
    "metadata": {
        "request_id": "uuid",
        "timestamp": "ISO8601",
        "latency_ms": 123
    }
}
```

### Error Handling Strategies

1. **Graceful Degradation**
   - If TTS fails, return text response
   - If embeddings fail, use keyword search fallback
   - If session retrieval fails, create new session

2. **Retry Logic**
   - Exponential backoff for AWS service calls
   - Maximum 3 retries for retriable errors
   - Circuit breaker for repeated failures

3. **User Feedback**
   - Clear error messages in user's language
   - Actionable suggestions for resolution
   - Support contact information for critical errors

4. **Logging and Monitoring**
   - All errors logged to CloudWatch
   - Critical errors trigger alarms
   - Error rate metrics tracked per endpoint

### Specific Error Scenarios

**Document Processing Errors**:
- Unsupported format → 400 with supported formats list
- File too large → 413 with size limit
- OCR failure → 500 with retry suggestion
- No text extracted → 422 with guidance

**Voice Processing Errors**:
- Audio format unsupported → 400 with supported formats
- Transcription failure → 500 with audio quality tips
- Language detection failure → Use default language (Gujarati)
- TTS failure → Return text response as fallback

**RAG Pipeline Errors**:
- No relevant documents found → 200 with empty results and suggestions
- Embedding generation failure → 503 with retry
- LLM generation timeout → 504 with retry
- Context too large → Truncate and log warning

**Session Errors**:
- Session not found → 404 with new session creation option
- Session expired → 410 with new session creation
- Invalid session ID → 400 with format requirements

## Testing Strategy

### Dual Testing Approach

The system requires both unit tests and property-based tests for comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and integration points
- Specific document formats (sample PDF, DOCX)
- Known query-response pairs
- Error conditions (invalid tokens, malformed requests)
- Edge cases (empty documents, very long text, special characters)
- Integration between components (Lambda to Bedrock, Lambda to S3)

**Property-Based Tests**: Verify universal properties across all inputs
- Generate random documents, queries, and parameters
- Test properties hold for 100+ randomized inputs per test
- Catch edge cases not anticipated in unit tests
- Verify invariants and consistency across the system

### Property-Based Testing Configuration

**Framework**: Use `hypothesis` library for Python property-based testing

**Configuration**:
- Minimum 100 iterations per property test
- Each test tagged with feature name and property number
- Tag format: `# Feature: aws-rag-pension-assistant, Property N: [property text]`

**Test Organization**:
```
tests/
├── unit/
│   ├── test_document_processor.py
│   ├── test_voice_interface.py
│   ├── test_query_engine.py
│   └── test_session_manager.py
├── property/
│   ├── test_ingestion_properties.py      # Properties 1-4
│   ├── test_retrieval_properties.py      # Properties 5-8
│   ├── test_generation_properties.py     # Properties 9-11
│   ├── test_voice_properties.py          # Properties 12-14
│   ├── test_document_properties.py       # Properties 15-18
│   ├── test_session_properties.py        # Properties 19-22
│   ├── test_api_properties.py            # Properties 23-26
│   └── test_security_properties.py       # Properties 27-30
└── integration/
    ├── test_end_to_end_query.py
    ├── test_voice_pipeline.py
    └── test_document_pipeline.py
```

### Testing AWS Services

**Mocking Strategy**:
- Use `moto` library for mocking AWS services in unit tests
- Use `boto3` stubber for specific AWS API responses
- Property tests use mocked AWS services with realistic behavior
- Integration tests use LocalStack for local AWS simulation

**Test Data**:
- Sample pension scheme documents in Gujarati and English
- Audio files with known transcriptions
- Document images with known text content
- Pre-computed embeddings for consistency testing

### Coverage Goals

- Unit test coverage: >80% of code
- Property test coverage: All 30 correctness properties
- Integration test coverage: All major user flows
- Edge case coverage: All identified edge cases from prework

### Continuous Testing

- Run unit tests on every commit
- Run property tests on pull requests
- Run integration tests nightly
- Performance tests weekly
- Load tests before major releases
