# Design Document: ExplainMate AI

## Overview

ExplainMate AI is a web-based learning assistant that leverages Large Language Models (LLMs) to provide personalized educational support. The system follows a client-server architecture with a React frontend, Node.js REST API backend, and integration with an LLM service (such as OpenAI GPT, Anthropic Claude, or similar).

The design emphasizes simplicity, performance, and educational effectiveness. The system processes student queries through carefully engineered prompts that ensure age-appropriate, accurate, and pedagogically sound responses.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    Student[Student Browser]
    Frontend[React Frontend]
    Backend[Node.js REST API]
    LLM[LLM Service]
    
    Student -->|HTTPS| Frontend
    Frontend -->|REST API| Backend
    Backend -->|API Calls| LLM
    Backend -->|Prompt Engineering| Backend
    Backend -->|Response Validation| Backend
```

### Component Layers

1. **Presentation Layer**: React-based UI with responsive design
2. **API Layer**: Express.js REST endpoints with request validation
3. **Business Logic Layer**: Prompt engineering, response processing, and content validation
4. **Integration Layer**: LLM service client with retry logic and error handling
5. **Security Layer**: Input sanitization, rate limiting, and HTTPS enforcement

### Technology Stack

- **Frontend**: React 18+, Axios for HTTP requests, CSS for responsive design
- **Backend**: Node.js with Express.js framework
- **LLM Integration**: OpenAI API, Anthropic API, or similar (configurable)
- **Deployment**: Cloud platform (AWS, Vercel, or similar)
- **Security**: Helmet.js, express-rate-limit, input validation libraries

## Components and Interfaces

### Frontend Components

#### 1. TopicInputComponent
**Responsibility**: Capture student's topic query

**Interface**:
```typescript
interface TopicInputProps {
  onSubmit: (topic: string) => void;
  isLoading: boolean;
}
```

**Behavior**:
- Validates non-empty input
- Displays loading state during API calls
- Clears input after successful submission (optional)

#### 2. DifficultySelector
**Responsibility**: Allow difficulty level selection

**Interface**:
```typescript
interface DifficultySelectorProps {
  selectedLevel: 'easy' | 'medium' | 'hard';
  onChange: (level: 'easy' | 'medium' | 'hard') => void;
}
```

**Behavior**:
- Defaults to 'medium'
- Persists selection across requests
- Provides visual feedback for selected level

#### 3. ExplanationDisplay
**Responsibility**: Render explanations and simple explanations

**Interface**:
```typescript
interface ExplanationDisplayProps {
  explanation: string;
  isSimplified: boolean;
  onRequestSimpler: () => void;
}
```

**Behavior**:
- Formats text with proper line breaks and paragraphs
- Shows "Explain Simpler" button when displaying initial explanation
- Indicates when showing simplified version

#### 4. PracticeQuestionsDisplay
**Responsibility**: Display practice questions and answers

**Interface**:
```typescript
interface PracticeQuestionsDisplayProps {
  questions: Question[];
  onRequestAnswers: () => void;
  showAnswers: boolean;
}

interface Question {
  id: number;
  question: string;
  answer?: StepByStepAnswer;
}

interface StepByStepAnswer {
  steps: string[];
}
```

**Behavior**:
- Displays 3 questions in numbered format
- Shows "Show Answers" button
- Renders step-by-step answers when requested

#### 5. ErrorDisplay
**Responsibility**: Show user-friendly error messages

**Interface**:
```typescript
interface ErrorDisplayProps {
  error: ErrorMessage | null;
  onDismiss: () => void;
}

interface ErrorMessage {
  type: 'network' | 'timeout' | 'rate_limit' | 'general';
  message: string;
}
```

### Backend Components

#### 1. API Router
**Responsibility**: Define REST endpoints and route requests

**Endpoints**:
```
POST /api/explain
  Body: { topic: string, difficulty: string }
  Response: { explanation: string }

POST /api/explain-simpler
  Body: { topic: string, previousExplanation: string, difficulty: string }
  Response: { simpleExplanation: string }

POST /api/practice-questions
  Body: { topic: string, difficulty: string, explanation?: string }
  Response: { questions: Question[] }

POST /api/show-answers
  Body: { questions: Question[], topic: string }
  Response: { questionsWithAnswers: Question[] }
```

#### 2. PromptEngineer
**Responsibility**: Generate optimized prompts for the LLM

**Interface**:
```typescript
class PromptEngineer {
  generateExplanationPrompt(topic: string, difficulty: string): string;
  generateSimpleExplanationPrompt(topic: string, previousExplanation: string, difficulty: string): string;
  generatePracticeQuestionsPrompt(topic: string, difficulty: string, explanation?: string): string;
  generateAnswersPrompt(questions: Question[], topic: string): string;
}
```

**Behavior**:
- Includes system instructions for educational appropriateness
- Adjusts language complexity based on difficulty level
- Specifies output format requirements
- Includes safety guidelines to prevent inappropriate content

#### 3. LLMClient
**Responsibility**: Communicate with the LLM service

**Interface**:
```typescript
class LLMClient {
  async generateCompletion(prompt: string, maxTokens: number, temperature: number): Promise<string>;
  async generateCompletionWithRetry(prompt: string, maxRetries: number): Promise<string>;
}
```

**Behavior**:
- Handles API authentication
- Implements retry logic with exponential backoff
- Enforces timeout limits (5 seconds)
- Throws specific error types for different failure modes

#### 4. ResponseValidator
**Responsibility**: Validate and sanitize LLM responses

**Interface**:
```typescript
class ResponseValidator {
  validateExplanation(response: string): ValidationResult;
  validateQuestions(response: string): ValidationResult;
  validateAnswers(response: string): ValidationResult;
  sanitizeContent(content: string): string;
}

interface ValidationResult {
  isValid: boolean;
  sanitizedContent?: string;
  error?: string;
}
```

**Behavior**:
- Checks for inappropriate content
- Validates response format
- Ensures content relevance
- Sanitizes HTML/script tags

#### 5. RateLimiter
**Responsibility**: Prevent API abuse

**Interface**:
```typescript
class RateLimiter {
  checkLimit(identifier: string): boolean;
  incrementCount(identifier: string): void;
}
```

**Behavior**:
- Limits requests per IP address
- Configurable time windows and thresholds
- Returns 429 status when limit exceeded

## Data Models

### Request Models

```typescript
interface ExplainRequest {
  topic: string;           // 1-500 characters
  difficulty: 'easy' | 'medium' | 'hard';
}

interface SimplifyRequest {
  topic: string;
  previousExplanation: string;
  difficulty: 'easy' | 'medium' | 'hard';
}

interface PracticeQuestionsRequest {
  topic: string;
  difficulty: 'easy' | 'medium' | 'hard';
  explanation?: string;    // Optional context
}

interface ShowAnswersRequest {
  questions: Question[];
  topic: string;
}
```

### Response Models

```typescript
interface ExplanationResponse {
  explanation: string;
  timestamp: string;
}

interface SimpleExplanationResponse {
  simpleExplanation: string;
  timestamp: string;
}

interface PracticeQuestionsResponse {
  questions: Question[];
  timestamp: string;
}

interface Question {
  id: number;              // 1, 2, or 3
  question: string;
  answer?: StepByStepAnswer;
}

interface StepByStepAnswer {
  steps: string[];         // Array of sequential steps
}

interface ErrorResponse {
  error: string;
  code: string;
  timestamp: string;
}
```

### Configuration Model

```typescript
interface AppConfig {
  llm: {
    provider: 'openai' | 'anthropic' | 'other';
    apiKey: string;
    model: string;
    maxTokens: number;
    temperature: number;
  };
  rateLimit: {
    windowMs: number;
    maxRequests: number;
  };
  timeout: {
    requestTimeout: number;  // 5000ms
  };
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Response Time Performance
*For any* valid request type (explanation, simple explanation, practice questions, or answers), the system should return a response within 5 seconds.

**Validates: Requirements 1.1, 2.3, 3.4, 4.3, 7.1**

### Property 2: Difficulty Level Affects Complexity
*For any* topic, when generating explanations or practice questions at different difficulty levels, the output complexity should vary measurably (easy < medium < hard) based on metrics such as average word length, sentence length, or vocabulary complexity.

**Validates: Requirements 1.2, 3.2**

### Property 3: Empty Input Rejection
*For any* string composed entirely of whitespace or empty characters, submitting it as a topic should be rejected with validation error, and no LLM request should be made.

**Validates: Requirements 1.5**

### Property 4: Simplified Explanations Are Simpler
*For any* topic and its explanation, when requesting a simplified explanation, the simplified version should have measurably lower complexity (shorter average word length, simpler sentence structure) than the original explanation.

**Validates: Requirements 2.1**

### Property 5: Multiple Re-Explanation Requests Succeed
*For any* topic, making multiple consecutive simplification requests should all succeed without errors or blocking.

**Validates: Requirements 2.4**

### Property 6: Practice Questions Count
*For any* topic, requesting practice questions should return exactly 3 questions.

**Validates: Requirements 3.1**

### Property 7: Answer Count Matches Question Count
*For any* set of 3 practice questions, requesting answers should return exactly 3 step-by-step answers, one for each question.

**Validates: Requirements 4.1**

### Property 8: Step-by-Step Answer Structure
*For any* generated answer, the step-by-step answer should contain at least 2 sequential steps, each clearly numbered or marked.

**Validates: Requirements 4.2**

### Property 9: Difficulty Level Persistence
*For any* difficulty level selection, all subsequent requests (explanations and practice questions) should use the selected difficulty level until explicitly changed.

**Validates: Requirements 5.2, 5.4**

### Property 10: Loading Indicators During Async Operations
*For any* API request in progress, the UI should display a loading indicator until the response is received or an error occurs.

**Validates: Requirements 6.5**

### Property 11: Input Validation and Sanitization
*For any* user input containing special characters, HTML tags, or script tags, the system should sanitize the input before processing and reject inputs that are malicious or invalid.

**Validates: Requirements 8.2, 8.5**

### Property 12: User-Friendly Error Messages
*For any* error condition, the displayed error message should be user-friendly (no stack traces, no technical jargon, no internal error codes exposed to users).

**Validates: Requirements 9.1, 9.5**

## Error Handling

### Error Categories

1. **Network Errors**
   - Connection timeout
   - DNS resolution failure
   - Network unavailable
   - Response: "Unable to connect. Please check your internet connection."

2. **Timeout Errors**
   - Request exceeds 5 seconds
   - Response: "Request timed out. Please try again."

3. **Rate Limit Errors**
   - Too many requests from same IP
   - Response: "Too many requests. Please wait a moment and try again."

4. **Validation Errors**
   - Empty topic input
   - Invalid difficulty level
   - Malformed request
   - Response: "Invalid input. Please check your entry and try again."

5. **LLM Service Errors**
   - API authentication failure
   - Service unavailable
   - Invalid response format
   - Response: "Service temporarily unavailable. Please try again later."

6. **Content Filtering Errors**
   - Inappropriate content detected
   - Off-topic response
   - Response: "Unable to generate appropriate content. Please try rephrasing your topic."

### Error Handling Strategy

**Frontend Error Handling**:
- Display errors in a dedicated ErrorDisplay component
- Provide dismiss functionality for error messages
- Maintain application state after errors (don't reset form)
- Log errors to browser console for debugging

**Backend Error Handling**:
- Catch all exceptions and convert to appropriate HTTP status codes
- Log detailed error information server-side
- Return sanitized error messages to client
- Implement circuit breaker pattern for LLM service failures

**Retry Logic**:
- Automatic retry for transient LLM service errors (max 3 attempts)
- Exponential backoff between retries (1s, 2s, 4s)
- No automatic retry for validation or rate limit errors
- User-initiated retry for timeout errors

## Testing Strategy

### Dual Testing Approach

The system will employ both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests**: Focus on specific examples, edge cases, and error conditions
- Specific topic examples (e.g., "photosynthesis", "quadratic equations")
- Edge cases (empty input, very long input, special characters)
- Error conditions (network failures, timeout scenarios, rate limit exceeded)
- Integration points between components
- Mock LLM responses for predictable testing

**Property-Based Tests**: Verify universal properties across all inputs
- Generate random topics, difficulty levels, and input combinations
- Test properties that should hold for all valid inputs
- Minimum 100 iterations per property test
- Each property test references its design document property

### Property-Based Testing Configuration

**Testing Library**: Use `fast-check` for JavaScript/TypeScript property-based testing

**Test Configuration**:
- Minimum 100 iterations per property test
- Seed-based randomization for reproducibility
- Shrinking enabled to find minimal failing cases

**Test Tagging Format**:
Each property test must include a comment tag:
```javascript
// Feature: explainmate-ai, Property 1: Response Time Performance
```

### Testing Coverage

**Frontend Testing**:
- Component rendering tests
- User interaction tests (button clicks, input changes)
- State management tests
- Error display tests
- Loading indicator tests
- Responsive design tests (manual)

**Backend Testing**:
- API endpoint tests (request/response validation)
- Prompt engineering tests (verify prompt structure)
- LLM client tests (with mocked LLM service)
- Response validation tests
- Rate limiting tests
- Input sanitization tests
- Error handling tests

**Integration Testing**:
- End-to-end flow tests (topic → explanation → questions → answers)
- Difficulty level persistence across requests
- Error recovery flows
- Timeout handling

**Performance Testing**:
- Response time measurements
- Load testing (concurrent requests)
- Rate limit threshold validation

### Test Data Generators

For property-based testing, implement generators for:
- Random topics (various lengths, languages, special characters)
- Random difficulty levels
- Random question sets
- Invalid inputs (empty, whitespace-only, malicious content)
- Edge case inputs (very long strings, unicode characters)

### Mocking Strategy

**LLM Service Mocking**:
- Mock successful responses with realistic content
- Mock error responses (timeout, service unavailable, invalid format)
- Mock inappropriate content for filtering tests
- Configurable response delays for timeout testing

**Network Mocking**:
- Mock network failures
- Mock slow connections
- Mock intermittent connectivity

## Deployment Considerations

### Environment Configuration

**Development Environment**:
- Local Node.js server
- Mock LLM service for testing
- Hot reload enabled
- Detailed error logging

**Production Environment**:
- Cloud hosting (AWS Lambda, Vercel, or similar)
- Real LLM service integration
- HTTPS enforced
- Minimal error exposure
- Performance monitoring

### Security Measures

1. **API Key Management**: Store LLM API keys in environment variables, never in code
2. **HTTPS Enforcement**: Redirect all HTTP traffic to HTTPS
3. **Input Sanitization**: Remove HTML tags, script tags, and SQL injection attempts
4. **Rate Limiting**: Implement per-IP rate limiting (e.g., 20 requests per minute)
5. **CORS Configuration**: Restrict API access to authorized domains
6. **Content Security Policy**: Implement CSP headers to prevent XSS attacks

### Monitoring and Logging

**Metrics to Track**:
- Request count by endpoint
- Average response time
- Error rate by error type
- Rate limit violations
- LLM API usage and costs

**Logging Strategy**:
- Log all API requests (timestamp, endpoint, IP, response time)
- Log all errors with full stack traces (server-side only)
- Log LLM API calls and token usage
- Rotate logs daily
- Retain logs for 30 days

### Scalability Considerations

**Current Design**: Suitable for small to medium user base (hundreds of concurrent users)

**Future Scalability Options**:
- Implement caching for common topics
- Add database for storing popular explanations
- Use CDN for frontend assets
- Implement request queuing for high load
- Add horizontal scaling with load balancer
- Consider serverless architecture for auto-scaling
