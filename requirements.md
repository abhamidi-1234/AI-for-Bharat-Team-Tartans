# Requirements Document: VyaparMitra AI

## Introduction

VyaparMitra AI is a WhatsApp-based, multilingual AI assistant designed to bridge the digital divide for India's 12 million+ Kirana stores. The system enables shopkeepers to digitize their inventory, gain hyper-local pricing intelligence and list products on ONDC using voice notes and smartphone photos, eliminating the need for complex software or technical expertise.

## The Problem

India's Kirana stores face significant barriers to digital transformation:
- **Digital Literacy Gap**: Most shopkeepers lack computer skills and cannot use traditional inventory management software
- **Language Barriers**: English-only interfaces exclude the majority of shopkeepers who operate in regional languages
- **Manual Operations**: Inventory tracking, pricing decisions, and order management remain paper-based and error-prone
- **Market Isolation**: Limited visibility into local market trends leads to suboptimal pricing and lost revenue
- **ONDC Complexity**: The Open Network for Digital Commerce requires technical expertise to onboard and maintain product catalogs

## The Users

**Primary User: Kirana Store Owner**
- Age: 25-60 years
- Education: Varies from basic literacy to graduate level
- Digital Comfort: Familiar with WhatsApp, limited exposure to other apps
- Languages: Hindi, Tamil, Telugu, and other regional languages
- Pain Points: Time-consuming manual inventory, pricing uncertainty, missed online sales opportunities

**Secondary User: Store Staff**
- Age: 18-40 years
- Role: Assist with inventory management and customer service
- Digital Skills: Basic smartphone usage, WhatsApp proficiency

## The AI Edge

VyaparMitra AI leverages advanced AI capabilities to create an accessible, intelligent assistant:

1. **Multimodal Understanding**: Amazon Bedrock processes both images and text to extract inventory from photos of shelves, invoices, and product packaging
2. **Voice-First Interaction**: Amazon Transcribe enables natural voice-based commands in multiple Indian languages
3. **Intelligent Categorization**: AI automatically maps local product names to standardized ONDC taxonomy
4. **Contextual Pricing**: Amazon Personalize and Amzon Forecast analyzes local market trends to recommend optimal pricing
5. **Natural Language Generation**: Amazon Bedrock generates responses in the user's preferred language with culturally appropriate phrasing

## The Success Metric

**Primary Metrics:**
- **Adoption Rate**: 10,000+ active Kirana stores within 6 months
- **Inventory Digitization**: 80%+ of store inventory digitized within first month of use
- **ONDC Listings**: 50%+ of users successfully list products on ONDC
- **User Retention**: 70%+ monthly active user rate after 3 months

**Secondary Metrics:**
- **Response Time**: 95% of queries processed within 10 seconds
- **Accuracy**: 90%+ accuracy in product extraction from images
- **Language Coverage**: Support for 4+ Indian languages at launch
- **User Satisfaction**: 4+ star average rating from users

## The Features

### Feature 1: Multimodal Inventory Digitization
Shopkeepers can photograph their shelves, invoices, or individual products to automatically extract and digitize inventory information.

### Feature 2: Vernacular Voice-First Interface
Natural voice interaction in Hindi, Tamil, Telugu and other regional languages for all system operations, eliminating the need for typing.

### Feature 3: Dynamic Pricing Intelligence
AI-powered pricing recommendations based on local market trends, competitor analysis, and demand patterns.

### Feature 4: Zero-Click ONDC Integration
Automatic product catalog creation and synchronization with ONDC, enabling online sales without manual data entry.

### Feature 5: Conversational Inventory Management
Natural language commands for checking stock levels, updating quantities, and receiving low-stock alerts.

## Requirements

### Requirement 1: WhatsApp Message Ingestion

**User Story:** As a shopkeeper, I want to send messages to VyaparMitra via WhatsApp, so that I can interact with the system using my familiar messaging app.

#### Acceptance Criteria

1. WHEN a shopkeeper sends a message to the VyaparMitra WhatsApp number, THEN THE VyaparMitra_System SHALL receive the message within 2 seconds
2. WHEN Meta's webhook delivers a message, THEN THE VyaparMitra_System SHALL validate the webhook signature and authenticate the request
3. WHEN an authenticated message is received, THEN THE VyaparMitra_System SHALL enqueue it to SQS for processing
4. IF webhook authentication fails, THEN THE VyaparMitra_System SHALL reject the request and log the security event
5. WHEN the message is enqueued, THEN THE VyaparMitra_System SHALL return a 200 OK response to Meta within 5 seconds

### Requirement 2: Multimodal Content Processing

**User Story:** As a shopkeeper, I want to send photos of my shelves or invoices, so that the system can automatically extract product information without manual typing.

#### Acceptance Criteria

1. WHEN a shopkeeper sends an image via WhatsApp, THEN THE VyaparMitra_System SHALL download and store the image in S3 within 5 seconds
2. WHEN an image is stored in S3, THEN THE VyaparMitra_System SHALL trigger a Lambda function or Step Functions workflow for processing
3. WHEN the image contains printed text (invoice), THEN THE VyaparMitra_System SHALL use Textract to extract structured data
4. WHEN the image contains products on shelves, THEN THE VyaparMitra_System SHALL use Amazon Bedrock to identify products and extract attributes
5. WHEN product extraction is complete, THEN THE VyaparMitra_System SHALL return a structured JSON containing product names, quantities, and visible prices
6. WHEN extraction accuracy is uncertain, THEN THE VyaparMitra_System SHALL flag items for user confirmation
7. WHEN processing fails, THEN THE VyaparMitra_System SHALL send an error message in the user's language requesting a clearer photo

### Requirement 3: Voice-First Vernacular Interface

**User Story:** As a shopkeeper who prefers speaking in my regional language, I want to send voice notes to VyaparMitra, so that I can interact naturally without typing.

#### Acceptance Criteria

1. WHEN a shopkeeper sends a voice note in Hindi, Tamil, Telugu or other regional languages, THEN THE VyaparMitra_System SHALL transcribe it using Amazon Transcribe
2. WHEN transcription is complete, THEN THE VyaparMitra_System SHALL identify the language and intent within 3 seconds
3. WHEN the intent is identified, THEN THE VyaparMitra_System SHALL process the command and execute the requested action
4. WHEN generating a response, THEN THE VyaparMitra_System SHALL use Amazon Bedrock to create natural language output in the same language as the input
5. WHEN the response is ready, THEN THE VyaparMitra_System SHALL send it as a text message via WhatsApp within 10 seconds of receiving the voice note
6. IF transcription confidence is below 70%, THEN THE VyaparMitra_System SHALL ask for clarification in the user's language

### Requirement 4: Inventory Database Management

**User Story:** As a shopkeeper, I want my inventory to be automatically saved and updated, so that I always have an accurate record of my stock.

#### Acceptance Criteria

1. WHEN products are extracted from an image or voice command, THEN THE VyaparMitra_System SHALL store each Inventory_Item in DynamoDB with attributes: product_id, name, quantity, price, category, last_updated, and store_id
2. WHEN a duplicate product is detected, THEN THE VyaparMitra_System SHALL update the existing record rather than create a new entry
3. WHEN inventory is updated, THEN THE VyaparMitra_System SHALL timestamp the change and maintain version history
4. WHEN a shopkeeper queries their inventory, THEN THE VyaparMitra_System SHALL retrieve and return the current stock levels within 2 seconds
5. WHEN stock quantity falls below a configurable threshold, THEN THE VyaparMitra_System SHALL send a proactive low-stock alert via WhatsApp
6. WHEN inventory data is written, THEN THE VyaparMitra_System SHALL ensure ACID properties for all database transactions

### Requirement 5: ONDC Product Taxonomy Mapping

**User Story:** As a shopkeeper, I want my products to be automatically categorized for ONDC, so that I can sell online without understanding complex categorization systems.

#### Acceptance Criteria

1. WHEN a new Inventory_Item is added, THEN THE VyaparMitra_System SHALL search OpenSearch Serverless for matching ONDC categories
2. WHEN multiple category matches are found, THEN THE VyaparMitra_System SHALL use Bedrock to select the most appropriate category based on product attributes
3. WHEN a category is assigned, THEN THE VyaparMitra_System SHALL store the ONDC category code with the Inventory_Item
4. WHEN no confident match is found, THEN THE VyaparMitra_System SHALL ask the shopkeeper for clarification with suggested categories
5. WHEN the shopkeeper confirms a category, THEN THE VyaparMitra_System SHALL update the mapping and use it for similar products in the future
6. WHEN category mappings are updated, THEN THE VyaparMitra_System SHALL sync the changes to the ONDC catalog within 5 minutes

### Requirement 6: Dynamic Pricing Intelligence

**User Story:** As a shopkeeper, I want pricing recommendations based on local market trends, so that I can price my products competitively and maximize profit.

#### Acceptance Criteria

1. WHEN a shopkeeper requests pricing guidance for a product, THEN THE VyaparMitra_System SHALL query historical pricing data from Aurora PostgreSQL for the local geographic area
2. WHEN sufficient market data exists, THEN THE VyaparMitra_System SHALL use Amazon Personalize and Amazon Forecast to generate a recommended price range
3. WHEN generating recommendations, THEN THE VyaparMitra_System SHALL consider factors including: current market price, demand trends, seasonality, and competitor pricing
4. WHEN the recommendation is ready, THEN THE VyaparMitra_System SHALL present it with an explanation in the shopkeeper's language
5. WHEN market data is insufficient, THEN THE VyaparMitra_System SHALL provide a national average price with a disclaimer
6. WHEN a shopkeeper sets a price, THEN THE VyaparMitra_System SHALL store it as a data point for future market analysis

### Requirement 7: ONDC Catalog Synchronization

**User Story:** As a shopkeeper, I want my inventory to be automatically listed on ONDC, so that I can receive online orders without manual catalog management.

#### Acceptance Criteria

1. WHEN a shopkeeper enables ONDC integration, THEN THE VyaparMitra_System SHALL create an ONDC seller account using the store's registration details
2. WHEN inventory items have ONDC categories assigned, THEN THE VyaparMitra_System SHALL format them according to ONDC API specifications
3. WHEN the catalog is ready, THEN THE VyaparMitra_System SHALL publish products to ONDC via their API within 10 minutes
4. WHEN inventory quantities change, THEN THE VyaparMitra_System SHALL sync the updates to ONDC within 5 minutes
5. WHEN an ONDC order is received, THEN THE VyaparMitra_System SHALL notify the shopkeeper via WhatsApp with order details
6. WHEN ONDC API calls fail, THEN THE VyaparMitra_System SHALL retry with exponential backoff and alert the shopkeeper if the issue persists

### Requirement 8: Conversational Inventory Queries

**User Story:** As a shopkeeper, I want to ask questions about my inventory in natural language, so that I can quickly find information without navigating complex menus.

#### Acceptance Criteria

1. WHEN a shopkeeper asks "How many packets of Maggi do I have?" in any supported language, THEN THE VyaparMitra_System SHALL parse the query using Bedrock
2. WHEN the query is parsed, THEN THE VyaparMitra_System SHALL extract the product name and query type (quantity check)
3. WHEN the product is found in the Inventory_Database, THEN THE VyaparMitra_System SHALL retrieve the current quantity
4. WHEN generating the response, THEN THE VyaparMitra_System SHALL use Bedrock to create a natural language answer in the shopkeeper's language
5. WHEN the product is not found, THEN THE VyaparMitra_System SHALL suggest similar products from the inventory
6. WHEN the query is ambiguous, THEN THE VyaparMitra_System SHALL ask clarifying questions before responding

### Requirement 9: Multi-Language Support

**User Story:** As a shopkeeper who speaks a regional language, I want to interact with VyaparMitra in my preferred language, so that I can use the system comfortably.

#### Acceptance Criteria

1. WHEN a shopkeeper first interacts with the system, THEN THE VyaparMitra_System SHALL detect the language from the message content
2. WHEN the language is detected, THEN THE VyaparMitra_System SHALL store it as the user's preference in DynamoDB
3. WHEN generating responses, THEN THE VyaparMitra_System SHALL use Amazon Translate or Bedrock to produce output in the stored language preference
4. WHEN a shopkeeper explicitly requests a language change, THEN THE VyaparMitra_System SHALL update the preference and confirm in the new language
5. WHEN translating technical terms (product names, ONDC categories), THEN THE VyaparMitra_System SHALL preserve the original term and provide a transliterated version
6. WHEN language detection confidence is below 80%, THEN THE VyaparMitra_System SHALL ask the user to confirm their preferred language

### Requirement 10: Security and Authentication

**User Story:** As a shopkeeper, I want my inventory data to be secure and accessible only to me, so that my business information remains confidential.

#### Acceptance Criteria

1. WHEN a message is received from Meta, THEN THE VyaparMitra_System SHALL verify the webhook signature using the app secret
2. WHEN a shopkeeper first registers, THEN THE VyaparMitra_System SHALL create a unique store_id linked to their WhatsApp phone number
3. WHEN accessing inventory data, THEN THE VyaparMitra_System SHALL verify that the requesting phone number matches the store_id owner
4. WHEN storing sensitive data, THEN THE VyaparMitra_System SHALL encrypt it at rest using AWS KMS
5. WHEN transmitting data, THEN THE VyaparMitra_System SHALL use TLS 1.2 or higher for all API communications
6. WHEN suspicious activity is detected, THEN THE VyaparMitra_System SHALL temporarily lock the account and notify the shopkeeper

### Requirement 11: System Scalability and Performance

**User Story:** As the platform grows, I want VyaparMitra to remain fast and reliable, so that my business operations are not disrupted.

#### Acceptance Criteria

1. WHEN message volume increases, THEN THE VyaparMitra_System SHALL auto-scale Lambda functions to handle up to 10,000 concurrent requests
2. WHEN processing images, THEN THE VyaparMitra_System SHALL complete extraction and respond within 15 seconds for 95% of requests
3. WHEN querying inventory, THEN THE VyaparMitra_System SHALL return results within 2 seconds for 99% of requests
4. WHEN DynamoDB read/write capacity is exceeded, THEN THE VyaparMitra_System SHALL automatically scale to meet demand
5. WHEN Step Functions workflows fail, THEN THE VyaparMitra_System SHALL retry failed steps up to 3 times before alerting operations
6. WHEN system load is high, THEN THE VyaparMitra_System SHALL prioritize critical operations (inventory updates, order notifications) over analytics

### Requirement 12: Analytics and Insights

**User Story:** As a shopkeeper, I want to understand my sales patterns and inventory trends, so that I can make better business decisions.

#### Acceptance Criteria

1. WHEN a shopkeeper requests a sales report, THEN THE VyaparMitra_System SHALL query Athena to aggregate transaction data
2. WHEN generating insights, THEN THE VyaparMitra_System SHALL use QuickSight to create visualizations of top-selling products, revenue trends, and inventory turnover
3. WHEN insights are ready, THEN THE VyaparMitra_System SHALL send a summary message with key metrics in the shopkeeper's language
4. WHEN unusual patterns are detected (sudden stock depletion, price anomalies), THEN THE VyaparMitra_System SHALL proactively alert the shopkeeper
5. WHEN a shopkeeper requests historical data, THEN THE VyaparMitra_System SHALL provide reports for the last 30, 90, or 365 days
6. WHEN generating reports, THEN THE VyaparMitra_System SHALL complete processing within 30 seconds for standard date ranges

### Requirement 13: Error Handling and Recovery

**User Story:** As a shopkeeper, I want the system to handle errors gracefully and keep me informed, so that I know when something goes wrong and what to do about it.

#### Acceptance Criteria

1. WHEN an AWS service fails, THEN THE VyaparMitra_System SHALL log the error to CloudWatch and trigger an alert
2. WHEN image processing fails, THEN THE VyaparMitra_System SHALL send a user-friendly error message requesting a clearer photo
3. WHEN ONDC API is unavailable, THEN THE VyaparMitra_System SHALL queue the sync operation and retry when the service recovers
4. WHEN a Lambda function times out, THEN THE VyaparMitra_System SHALL retry the operation up to 3 times with exponential backoff
5. WHEN data corruption is detected, THEN THE VyaparMitra_System SHALL restore from the most recent valid backup
6. WHEN critical errors occur, THEN THE VyaparMitra_System SHALL notify the operations team via SNS while informing the user that the issue is being resolved

### Requirement 14: Onboarding and User Education

**User Story:** As a new user, I want guidance on how to use VyaparMitra, so that I can quickly start digitizing my inventory.

#### Acceptance Criteria

1. WHEN a shopkeeper sends their first message, THEN THE VyaparMitra_System SHALL respond with a welcome message and basic instructions in their detected language
2. WHEN a shopkeeper requests help, THEN THE VyaparMitra_System SHALL provide contextual guidance based on their current activity
3. WHEN a shopkeeper completes key actions (first photo upload, first ONDC listing), THEN THE VyaparMitra_System SHALL send encouraging feedback and next-step suggestions
4. WHEN a shopkeeper makes an error, THEN THE VyaparMitra_System SHALL provide corrective guidance with examples
5. WHEN a shopkeeper is inactive for 7 days, THEN THE VyaparMitra_System SHALL send a re-engagement message with tips and benefits
6. WHEN a shopkeeper asks about a feature, THEN THE VyaparMitra_System SHALL provide a brief explanation with a usage example

### Requirement 15: Data Privacy and Compliance

**User Story:** As a shopkeeper, I want my personal and business data to be handled responsibly, so that I comply with regulations and maintain customer trust.

#### Acceptance Criteria

1. WHEN collecting user data, THEN THE VyaparMitra_System SHALL obtain explicit consent and explain data usage
2. WHEN storing personal information, THEN THE VyaparMitra_System SHALL comply with India's Digital Personal Data Protection Act
3. WHEN a shopkeeper requests data deletion, THEN THE VyaparMitra_System SHALL remove all personal data within 30 days
4. WHEN sharing data with ONDC, THEN THE VyaparMitra_System SHALL only transmit necessary business information, not personal details
5. WHEN generating analytics, THEN THE VyaparMitra_System SHALL anonymize data to prevent identification of individual stores
6. WHEN data breaches are detected, THEN THE VyaparMitra_System SHALL notify affected users within 72 hours as required by law
