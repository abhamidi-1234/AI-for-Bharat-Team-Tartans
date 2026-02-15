# Design Document: VyaparMitra AI

## Overview

VyaparMitra AI is a serverless, event-driven WhatsApp-based AI assistant built entirely on AWS infrastructure. The system leverages AWS Bedrock for multimodal AI capabilities, Amazon Transcribe for voice processing, and a suite of AWS services for scalable, secure operations.

### Design Philosophy

1. **Voice-First, Mobile-First**: Optimized for voice interactions on smartphones with limited data connectivity
2. **Serverless Architecture**: Auto-scaling, pay-per-use model to minimize operational costs
3. **Event-Driven Processing**: Asynchronous workflows for handling variable processing times
4. **AI-Native**: LLMs on Amazon Bedrock as the central intelligence for understanding, extraction, and generation
5. **Security by Design**: End-to-end encryption, authentication, and compliance with Indian data protection laws

### Key Technical Decisions

- **WhatsApp Business API**: Chosen for 500M+ users in India, familiar interface, and rich media support
- **AWS Bedrock**: Multimodal capabilities for image analysis, natural language understanding, and multilingual generation
- **DynamoDB**: NoSQL database for flexible schema and millisecond latency
- **Step Functions**: Orchestration of complex, multi-step AI workflows
- **OpenSearch Serverless**: Vector search for ONDC taxonomy matching

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          User Layer                                  │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐        │
│  │  Shopkeeper  │────▶│   WhatsApp   │────▶│ Meta Graph   │        │
│  │   (Mobile)   │◀────│   Business   │◀────│     API      │        │
│  └──────────────┘     └──────────────┘     └──────────────┘        │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       Ingestion Layer                                │
│  ┌──────────┐   ┌─────┐   ┌─────────────┐   ┌──────────────┐      │
│  │ Route 53 │──▶│ WAF │──▶│ API Gateway │──▶│     SQS      │      │
│  └──────────┘   └─────┘   └─────────────┘   └──────────────┘      │
│                              │                                       │
│                              ▼                                       │
│                        ┌──────────┐                                 │
│                        │  Lambda  │                                 │
│                        │ (Webhook)│                                 │
│                        └──────────┘                                 │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Orchestration Layer                               │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐           │
│  │     SQS      │──▶│    Lambda    │──▶│     Step     │           │
│  │   (Queue)    │   │ (Processor)  │   │  Functions   │           │
│  └──────────────┘   └──────────────┘   └──────────────┘           │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        AI/ML Layer                                   │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐           │
│  │   Bedrock    │   │  Transcribe  │   │   Textract   │           │
│  │  (Claude 3)  │   │   (Voice)    │   │    (OCR)     │           │
│  └──────────────┘   └──────────────┘   └──────────────┘           │
│  ┌──────────────┐   ┌──────────────┐                              │
│  │  Translate   │   │  Personalize │                              │
│  │ (Languages)  │   │  (Pricing)   │                              │
│  └──────────────┘   └──────────────┘                              │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         Data Layer                                   │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐           │
│  │      S3      │   │   DynamoDB   │   │  OpenSearch  │           │
│  │   (Media)    │   │ (Inventory)  │   │ (ONDC Index) │           │
│  └──────────────┘   └──────────────┘   └──────────────┘           │
│  ┌──────────────┐   ┌──────────────┐                              │
│  │   Aurora     │   │  CloudWatch  │                              │
│  │ (Analytics)  │   │    (Logs)    │                              │
│  └──────────────┘   └──────────────┘                              │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Integration Layer                                 │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐           │
│  │ EventBridge  │   │     Glue     │   │   Athena     │           │
│  └──────────────┘   └──────────────┘   └──────────────┘           │
│  ┌──────────────┐   ┌──────────────┐                              │
│  │  QuickSight  │   │  ONDC API    │                              │
│  └──────────────┘   └──────────────┘                              │
└─────────────────────────────────────────────────────────────────────┘
```

### Architecture Layers

**1. User Layer**: WhatsApp interface via Meta Graph API
**2. Ingestion Layer**: Secure webhook endpoint with WAF protection
**3. Orchestration Layer**: Event-driven processing with SQS and Step Functions
**4. AI/ML Layer**: AWS AI services for multimodal understanding and generation
**5. Data Layer**: Persistent storage and indexing
**6. Integration Layer**: Analytics and external system integration


## Components and Interfaces

### 1. Webhook Handler (Lambda)

**Purpose**: Receive and validate incoming WhatsApp messages from Meta

**Inputs**:
- HTTP POST request from Meta Graph API
- Headers: `X-Hub-Signature-256` (HMAC signature)
- Body: JSON payload with message content, sender phone number, message type

**Outputs**:
- 200 OK response to Meta (within 5 seconds)
- Message enqueued to SQS

**Logic**:
```python
def lambda_handler(event, context):
    # 1. Verify webhook signature using HMAC-SHA256
    signature = event['headers']['X-Hub-Signature-256']
    if not verify_signature(event['body'], signature, APP_SECRET):
        return {'statusCode': 403, 'body': 'Invalid signature'}
    
    # 2. Parse message payload
    message = json.loads(event['body'])
    
    # 3. Extract key fields
    phone_number = message['entry'][0]['changes'][0]['value']['messages'][0]['from']
    message_type = message['entry'][0]['changes'][0]['value']['messages'][0]['type']
    message_id = message['entry'][0]['changes'][0]['value']['messages'][0]['id']
    
    # 4. Enqueue to SQS
    sqs.send_message(
        QueueUrl=QUEUE_URL,
        MessageBody=json.dumps({
            'phone_number': phone_number,
            'message_type': message_type,
            'message_id': message_id,
            'payload': message
        })
    )
    
    # 5. Return 200 OK immediately
    return {'statusCode': 200, 'body': 'OK'}
```

**AWS Services**: Lambda, SQS
**Security**: HMAC signature verification, IAM role with minimal permissions

---

### 2. Message Processor (Lambda)

**Purpose**: Route messages to appropriate processing workflows

**Inputs**:
- SQS message containing WhatsApp payload

**Outputs**:
- Step Functions execution started
- User context loaded from DynamoDB

**Logic**:
```python
def process_message(event, context):
    for record in event['Records']:
        message = json.loads(record['body'])
        phone_number = message['phone_number']
        message_type = message['message_type']
        
        # 1. Load user context
        user = dynamodb.get_item(
            TableName='Users',
            Key={'phone_number': phone_number}
        )
        
        # 2. If new user, initialize profile
        if not user:
            user = initialize_user(phone_number)
        
        # 3. Route based on message type
        if message_type == 'image':
            start_image_processing_workflow(message, user)
        elif message_type == 'audio':
            start_voice_processing_workflow(message, user)
        elif message_type == 'text':
            start_text_processing_workflow(message, user)
```

**AWS Services**: Lambda, DynamoDB, Step Functions

---

### 3. Image Processing Workflow (Step Functions)

**Purpose**: Extract inventory from photos using multimodal AI

**States**:
1. **Download Image**: Fetch image from Meta CDN, store in S3
2. **Classify Image Type**: Use Bedrock to determine if shelf photo or invoice
3. **Extract Data**: 
   - If invoice → Textract for structured OCR
   - If shelf → Bedrock Claude 3 for product identification
4. **Parse Results**: Convert AI output to structured JSON
5. **Update Inventory**: Write to DynamoDB
6. **Generate Response**: Create confirmation message
7. **Send WhatsApp**: Deliver response via Meta Graph API

**Step Functions Definition**:
```json
{
  "StartAt": "DownloadImage",
  "States": {
    "DownloadImage": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:DownloadImage",
      "Next": "ClassifyImageType"
    },
    "ClassifyImageType": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ClassifyImage",
      "Next": "ExtractData"
    },
    "ExtractData": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.imageType",
          "StringEquals": "invoice",
          "Next": "TextractOCR"
        },
        {
          "Variable": "$.imageType",
          "StringEquals": "shelf",
          "Next": "BedrockExtraction"
        }
      ]
    },
    "TextractOCR": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ProcessTextract",
      "Next": "ParseResults"
    },
    "BedrockExtraction": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ProcessBedrock",
      "Next": "ParseResults"
    },
    "ParseResults": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:ParseExtraction",
      "Next": "UpdateInventory"
    },
    "UpdateInventory": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:UpdateDynamoDB",
      "Next": "GenerateResponse"
    },
    "GenerateResponse": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:GenerateMessage",
      "Next": "SendWhatsApp"
    },
    "SendWhatsApp": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:...:function:SendMessage",
      "End": true
    }
  }
}
```


---

### 4. Bedrock Product Extractor (Lambda)

**Purpose**: Use Claude 3 to identify products from shelf photos

**Inputs**:
- S3 URI of image
- User language preference

**Outputs**:
- Structured JSON array of products

**Logic**:
```python
def extract_products_from_image(s3_uri, language):
    # 1. Get image from S3
    image_bytes = s3.get_object(Bucket=bucket, Key=key)['Body'].read()
    image_base64 = base64.b64encode(image_bytes).decode('utf-8')
    
    # 2. Construct prompt for Claude 3
    prompt = f"""You are analyzing a photo of products on a store shelf in India. 
    Extract all visible products with the following information:
    - Product name (in English and local language if visible)
    - Brand name
    - Quantity/size (e.g., "1kg", "500ml")
    - Visible price (if any)
    - Product category
    
    Return as JSON array. Be precise and only include products you can clearly identify.
    
    Example output:
    [
      {{
        "name": "Tata Salt",
        "brand": "Tata",
        "size": "1kg",
        "price": "22",
        "category": "Grocery/Salt"
      }}
    ]
    """
    
    # 3. Call Bedrock with multimodal input
    response = bedrock_runtime.invoke_model(
        modelId='anthropic.claude-3-sonnet-20240229-v1:0',
        body=json.dumps({
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 4096,
            "messages": [
                {
                    "role": "user",
                    "content": [
                        {
                            "type": "image",
                            "source": {
                                "type": "base64",
                                "media_type": "image/jpeg",
                                "data": image_base64
                            }
                        },
                        {
                            "type": "text",
                            "text": prompt
                        }
                    ]
                }
            ]
        })
    )
    
    # 4. Parse response
    result = json.loads(response['body'].read())
    products = json.loads(result['content'][0]['text'])
    
    # 5. Add confidence scores and metadata
    for product in products:
        product['extraction_confidence'] = 'high'  # Could use Claude's confidence
        product['extracted_at'] = datetime.now().isoformat()
    
    return products
```

**AWS Services**: Lambda, Bedrock, S3

---

### 5. Voice Processing Workflow (Step Functions)

**Purpose**: Transcribe and process voice commands

**States**:
1. **Download Audio**: Fetch audio from Meta, store in S3
2. **Transcribe**: Use Amazon Transcribe for speech-to-text
3. **Detect Language**: Identify Hindi/Tamil/Telugu
4. **Parse Intent**: Use Bedrock to understand command
5. **Execute Action**: Route to appropriate handler
6. **Generate Response**: Create natural language reply
7. **Send WhatsApp**: Deliver response

**Transcribe Configuration**:
```python
def transcribe_audio(s3_uri, expected_language):
    job_name = f"transcribe-{uuid.uuid4()}"
    
    transcribe.start_transcription_job(
        TranscriptionJobName=job_name,
        Media={'MediaFileUri': s3_uri},
        MediaFormat='ogg',  # WhatsApp audio format
        LanguageCode=expected_language,  # 'hi-IN', 'ta-IN', 'te-IN'
        Settings={
            'ShowSpeakerLabels': False,
            'MaxSpeakerLabels': 1
        }
    )
    
    # Wait for completion
    while True:
        status = transcribe.get_transcription_job(
            TranscriptionJobName=job_name
        )
        if status['TranscriptionJob']['TranscriptionJobStatus'] in ['COMPLETED', 'FAILED']:
            break
        time.sleep(2)
    
    # Get transcript
    transcript_uri = status['TranscriptionJob']['Transcript']['TranscriptFileUri']
    transcript = requests.get(transcript_uri).json()
    
    return transcript['results']['transcripts'][0]['transcript']
```

---

### 6. Intent Parser (Lambda with Bedrock)

**Purpose**: Understand user intent from natural language

**Inputs**:
- Transcribed text or text message
- User context (language, store_id)

**Outputs**:
- Intent type (e.g., "check_inventory", "add_product", "get_pricing")
- Extracted entities (product names, quantities)

**Logic**:
```python
def parse_intent(text, user_context):
    prompt = f"""You are an AI assistant for Indian Kirana stores. Parse this user message and extract:
    1. Intent (check_inventory, add_product, update_quantity, get_pricing, list_ondc, help)
    2. Entities (product names, quantities, prices)
    
    User message: "{text}"
    User language: {user_context['language']}
    
    Return JSON:
    {{
      "intent": "intent_name",
      "entities": {{
        "product": "product name",
        "quantity": number,
        "price": number
      }},
      "confidence": 0.0-1.0
    }}
    """
    
    response = bedrock_runtime.invoke_model(
        modelId='anthropic.claude-3-haiku-20240307-v1:0',
        body=json.dumps({
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 1024,
            "messages": [{"role": "user", "content": prompt}]
        })
    )
    
    result = json.loads(response['body'].read())
    intent_data = json.loads(result['content'][0]['text'])
    
    return intent_data
```


---

### 7. ONDC Taxonomy Matcher (Lambda with OpenSearch)

**Purpose**: Map local product names to ONDC standard categories

**Inputs**:
- Product name and attributes
- Store location

**Outputs**:
- ONDC category code
- Confidence score

**Logic**:
```python
def match_ondc_category(product_name, product_attributes, location):
    # 1. Create search query with product details
    search_query = f"{product_name} {product_attributes.get('brand', '')} {product_attributes.get('category', '')}"
    
    # 2. Vector search in OpenSearch
    response = opensearch.search(
        index='ondc-taxonomy',
        body={
            "query": {
                "multi_match": {
                    "query": search_query,
                    "fields": ["category_name", "keywords", "synonyms"],
                    "fuzziness": "AUTO"
                }
            },
            "size": 5
        }
    )
    
    # 3. If no confident match, use Bedrock for semantic matching
    if not response['hits']['hits'] or response['hits']['hits'][0]['_score'] < 0.7:
        return bedrock_semantic_match(product_name, product_attributes)
    
    # 4. Return top match
    top_match = response['hits']['hits'][0]
    return {
        'ondc_category_code': top_match['_source']['category_code'],
        'ondc_category_name': top_match['_source']['category_name'],
        'confidence': top_match['_score']
    }

def bedrock_semantic_match(product_name, attributes):
    prompt = f"""Match this product to the most appropriate ONDC category:
    
    Product: {product_name}
    Attributes: {json.dumps(attributes)}
    
    ONDC Categories (sample):
    - Grocery > Masala & Seasoning > Salt
    - Grocery > Staples > Rice & Rice Products
    - Grocery > Beverages > Tea
    - Personal Care > Hair Care > Shampoo
    
    Return JSON:
    {{
      "category_code": "ONDC_category_code",
      "category_name": "Full category path",
      "reasoning": "Why this category fits"
    }}
    """
    
    response = bedrock_runtime.invoke_model(
        modelId='anthropic.claude-3-haiku-20240307-v1:0',
        body=json.dumps({
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 512,
            "messages": [{"role": "user", "content": prompt}]
        })
    )
    
    result = json.loads(response['body'].read())
    category_match = json.loads(result['content'][0]['text'])
    category_match['confidence'] = 0.8  # Bedrock semantic match
    
    return category_match
```

**AWS Services**: Lambda, OpenSearch Serverless, Bedrock

---

### 8. Pricing Intelligence Engine (Lambda with Personalize)

**Purpose**: Generate pricing recommendations based on market data

**Inputs**:
- Product details
- Store location
- Historical pricing data

**Outputs**:
- Recommended price range
- Market insights

**Logic**:
```python
def get_pricing_recommendation(product_id, store_location):
    # 1. Query historical pricing data from Aurora
    query = """
        SELECT AVG(price) as avg_price, 
               MIN(price) as min_price, 
               MAX(price) as max_price,
               STDDEV(price) as price_stddev
        FROM pricing_history
        WHERE product_category = %s
          AND location_pincode = %s
          AND timestamp > NOW() - INTERVAL '30 days'
    """
    
    pricing_stats = aurora.execute(query, [product_id, store_location])
    
    # 2. Get personalized recommendation from Amazon Personalize
    personalize_response = personalize_runtime.get_recommendations(
        campaignArn=PRICING_CAMPAIGN_ARN,
        userId=store_location,
        itemId=product_id,
        context={
            'SEASON': get_current_season(),
            'DAY_OF_WEEK': datetime.now().strftime('%A')
        }
    )
    
    # 3. Combine statistical and ML-based recommendations
    recommended_price = (pricing_stats['avg_price'] + 
                        personalize_response['recommendedPrice']) / 2
    
    # 4. Generate insights using Bedrock
    insights_prompt = f"""Based on this pricing data, provide brief insights in simple language:
    
    Average market price: ₹{pricing_stats['avg_price']}
    Price range: ₹{pricing_stats['min_price']} - ₹{pricing_stats['max_price']}
    Recommended price: ₹{recommended_price}
    
    Explain why this price is recommended in 2-3 sentences.
    """
    
    insights = bedrock_generate_text(insights_prompt)
    
    return {
        'recommended_price': round(recommended_price, 2),
        'price_range': {
            'min': pricing_stats['min_price'],
            'max': pricing_stats['max_price']
        },
        'market_average': pricing_stats['avg_price'],
        'insights': insights
    }
```

**AWS Services**: Lambda, Aurora PostgreSQL, Amazon Personalize, Bedrock

---

### 9. Response Generator (Lambda with Bedrock)

**Purpose**: Create natural language responses in user's language

**Inputs**:
- Response data (inventory results, pricing info, etc.)
- User language preference
- Conversation context

**Outputs**:
- Formatted WhatsApp message

**Logic**:
```python
def generate_response(data, user_language, context):
    # 1. Construct prompt with data and language
    prompt = f"""Generate a friendly, concise WhatsApp message in {user_language} for a Kirana store owner.
    
    Context: {context['last_action']}
    Data: {json.dumps(data)}
    
    Guidelines:
    - Use simple, conversational language
    - Include relevant emojis
    - Keep under 300 characters
    - Be encouraging and helpful
    
    Example (Hindi): "आपकी दुकान में अभी 45 पैकेट टाटा नमक हैं 📦 क्या आप ONDC पर लिस्ट करना चाहेंगे?"
    """
    
    response = bedrock_runtime.invoke_model(
        modelId='anthropic.claude-3-haiku-20240307-v1:0',
        body=json.dumps({
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 512,
            "messages": [{"role": "user", "content": prompt}],
            "temperature": 0.7
        })
    )
    
    result = json.loads(response['body'].read())
    message_text = result['content'][0]['text']
    
    return message_text
```

**AWS Services**: Lambda, Bedrock


---

### 10. ONDC Integration Service (Lambda)

**Purpose**: Sync inventory to ONDC marketplace

**Inputs**:
- Store inventory from DynamoDB
- ONDC seller credentials

**Outputs**:
- ONDC catalog updates
- Order notifications

**Logic**:
```python
def sync_to_ondc(store_id):
    # 1. Get all inventory items with ONDC categories
    inventory = dynamodb.query(
        TableName='Inventory',
        KeyConditionExpression='store_id = :sid',
        FilterExpression='attribute_exists(ondc_category_code)',
        ExpressionAttributeValues={':sid': store_id}
    )
    
    # 2. Format for ONDC API
    ondc_catalog = []
    for item in inventory['Items']:
        ondc_catalog.append({
            'id': item['product_id'],
            'descriptor': {
                'name': item['name'],
                'short_desc': item.get('description', ''),
                'images': [item.get('image_url', '')]
            },
            'category_id': item['ondc_category_code'],
            'price': {
                'currency': 'INR',
                'value': str(item['price'])
            },
            'quantity': {
                'available': {
                    'count': item['quantity']
                }
            }
        })
    
    # 3. Call ONDC API with retry logic
    max_retries = 3
    for attempt in range(max_retries):
        try:
            response = requests.post(
                f"{ONDC_API_BASE}/catalog/update",
                headers={
                    'Authorization': f"Bearer {get_ondc_token(store_id)}",
                    'Content-Type': 'application/json'
                },
                json={'items': ondc_catalog},
                timeout=10
            )
            
            if response.status_code == 200:
                # 4. Update sync timestamp
                dynamodb.update_item(
                    TableName='Stores',
                    Key={'store_id': store_id},
                    UpdateExpression='SET last_ondc_sync = :ts',
                    ExpressionAttributeValues={':ts': datetime.now().isoformat()}
                )
                return {'success': True, 'items_synced': len(ondc_catalog)}
            
        except Exception as e:
            if attempt == max_retries - 1:
                # Log failure and notify user
                cloudwatch.put_metric_data(
                    Namespace='VyaparMitra',
                    MetricData=[{
                        'MetricName': 'ONDCSyncFailure',
                        'Value': 1,
                        'Unit': 'Count'
                    }]
                )
                return {'success': False, 'error': str(e)}
            
            time.sleep(2 ** attempt)  # Exponential backoff

def handle_ondc_order(order_payload):
    # Parse ONDC order
    order = order_payload['message']['order']
    store_id = order['provider']['id']
    
    # Format order details
    order_message = f"""
    🛒 New ONDC Order!
    
    Order ID: {order['id']}
    Items: {len(order['items'])}
    Total: ₹{order['quote']['price']['value']}
    
    Customer: {order['billing']['name']}
    Delivery: {order['fulfillment']['end']['location']['address']}
    """
    
    # Send WhatsApp notification
    send_whatsapp_message(store_id, order_message)
    
    # Store order in DynamoDB
    dynamodb.put_item(
        TableName='Orders',
        Item={
            'order_id': order['id'],
            'store_id': store_id,
            'status': 'pending',
            'created_at': datetime.now().isoformat(),
            'order_data': order
        }
    )
```

**AWS Services**: Lambda, DynamoDB, CloudWatch, EventBridge


## Data Models

### DynamoDB Tables

#### Users Table
```python
{
    'phone_number': 'string',  # Partition key
    'store_id': 'string',      # GSI partition key
    'store_name': 'string',
    'language_preference': 'string',  # 'hi', 'ta', 'te'
    'location': {
        'pincode': 'string',
        'city': 'string',
        'state': 'string'
    },
    'onboarding_completed': 'boolean',
    'ondc_enabled': 'boolean',
    'ondc_seller_id': 'string',
    'created_at': 'string',
    'last_active': 'string',
    'conversation_context': {
        'last_intent': 'string',
        'pending_confirmation': 'map'
    }
}
```

#### Inventory Table
```python
{
    'store_id': 'string',      # Partition key
    'product_id': 'string',    # Sort key (UUID)
    'name': 'string',
    'name_local': 'string',    # Product name in local language
    'brand': 'string',
    'category': 'string',
    'ondc_category_code': 'string',
    'quantity': 'number',
    'unit': 'string',          # 'kg', 'litre', 'piece'
    'price': 'number',
    'cost_price': 'number',
    'image_url': 'string',     # S3 URL
    'barcode': 'string',
    'low_stock_threshold': 'number',
    'created_at': 'string',
    'updated_at': 'string',
    'extraction_metadata': {
        'source': 'string',    # 'photo', 'voice', 'manual'
        'confidence': 'number',
        's3_source_uri': 'string'
    }
}
```

**GSI**: `product_name_index` on `name` for fuzzy search

#### Orders Table
```python
{
    'order_id': 'string',      # Partition key
    'store_id': 'string',      # GSI partition key
    'source': 'string',        # 'ondc', 'manual'
    'status': 'string',        # 'pending', 'confirmed', 'completed', 'cancelled'
    'items': [
        {
            'product_id': 'string',
            'quantity': 'number',
            'price': 'number'
        }
    ],
    'total_amount': 'number',
    'customer_details': {
        'name': 'string',
        'phone': 'string',
        'address': 'string'
    },
    'created_at': 'string',
    'updated_at': 'string',
    'ondc_order_data': 'map'   # Full ONDC payload
}
```

#### Messages Table (Audit Log)
```python
{
    'message_id': 'string',    # Partition key
    'phone_number': 'string',  # GSI partition key
    'timestamp': 'string',     # Sort key
    'direction': 'string',     # 'inbound', 'outbound'
    'message_type': 'string',  # 'text', 'image', 'audio'
    'content': 'string',
    's3_media_uri': 'string',
    'processing_status': 'string',
    'intent': 'string',
    'response_time_ms': 'number'
}
```

### Aurora PostgreSQL Schema

#### pricing_history Table
```sql
CREATE TABLE pricing_history (
    id SERIAL PRIMARY KEY,
    product_category VARCHAR(255),
    product_name VARCHAR(255),
    brand VARCHAR(100),
    price DECIMAL(10, 2),
    store_id VARCHAR(50),
    location_pincode VARCHAR(10),
    location_city VARCHAR(100),
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    source VARCHAR(50),  -- 'user_input', 'market_data', 'competitor'
    INDEX idx_category_location (product_category, location_pincode, timestamp),
    INDEX idx_product_time (product_name, timestamp)
);
```

#### market_trends Table
```sql
CREATE TABLE market_trends (
    id SERIAL PRIMARY KEY,
    product_category VARCHAR(255),
    region VARCHAR(100),
    avg_price DECIMAL(10, 2),
    min_price DECIMAL(10, 2),
    max_price DECIMAL(10, 2),
    demand_score DECIMAL(5, 2),  -- 0-100
    seasonality_factor DECIMAL(5, 2),
    week_start_date DATE,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(product_category, region, week_start_date)
);
```

### OpenSearch Index Schema

#### ondc_taxonomy Index
```json
{
  "mappings": {
    "properties": {
      "category_code": {
        "type": "keyword"
      },
      "category_name": {
        "type": "text",
        "analyzer": "standard"
      },
      "category_path": {
        "type": "text"
      },
      "keywords": {
        "type": "text",
        "analyzer": "standard"
      },
      "synonyms": {
        "type": "text",
        "analyzer": "synonym_analyzer"
      },
      "local_names": {
        "type": "object",
        "properties": {
          "hi": {"type": "text"},
          "ta": {"type": "text"},
          "te": {"type": "text"}
        }
      },
      "parent_category": {
        "type": "keyword"
      }
    }
  },
  "settings": {
    "analysis": {
      "analyzer": {
        "synonym_analyzer": {
          "tokenizer": "standard",
          "filter": ["lowercase", "synonym_filter"]
        }
      },
      "filter": {
        "synonym_filter": {
          "type": "synonym",
          "synonyms": [
            "namak, salt, uppu",
            "chawal, rice, arisi",
            "tel, oil, ennai"
          ]
        }
      }
    }
  }
}
```

### S3 Bucket Structure

```
vyaparmitra-media/
├── images/
│   ├── {store_id}/
│   │   ├── {year}/{month}/{day}/
│   │   │   ├── {message_id}.jpg
│   │   │   └── {message_id}_processed.jpg
├── audio/
│   ├── {store_id}/
│   │   ├── {year}/{month}/{day}/
│   │   │   └── {message_id}.ogg
├── exports/
│   └── {store_id}/
│       └── inventory_export_{timestamp}.csv
```

**Lifecycle Policies**:
- Images: Move to S3 Glacier after 90 days
- Audio: Delete after 30 days
- Exports: Delete after 7 days


## System and User Flows

### Flow 1: Shelf Photo to Inventory

```mermaid
sequenceDiagram
    participant S as Shopkeeper
    participant W as WhatsApp
    participant API as API Gateway
    participant L1 as Webhook Lambda
    participant SQS as SQS Queue
    participant L2 as Processor Lambda
    participant SF as Step Functions
    participant S3 as S3
    participant BR as Bedrock (Claude 3)
    participant DB as DynamoDB
    participant L3 as Response Lambda

    S->>W: Sends shelf photo
    W->>API: POST /webhook (image message)
    API->>L1: Invoke webhook handler
    L1->>L1: Verify signature
    L1->>SQS: Enqueue message
    L1->>API: 200 OK
    API->>W: Acknowledge
    
    SQS->>L2: Trigger processor
    L2->>DB: Load user context
    L2->>SF: Start image workflow
    
    SF->>L3: Download image
    L3->>W: Fetch from Meta CDN
    L3->>S3: Store image
    
    SF->>BR: Analyze image
    BR->>BR: Extract products
    BR->>SF: Return JSON array
    
    SF->>DB: Update inventory
    loop For each product
        DB->>DB: Upsert product
    end
    
    SF->>L3: Generate response
    L3->>BR: Create message in user language
    BR->>L3: Natural language response
    
    L3->>W: Send message via Graph API
    W->>S: "Found 12 products! ✅"
```

### Flow 2: Voice Command Processing

```mermaid
sequenceDiagram
    participant S as Shopkeeper
    participant W as WhatsApp
    participant SF as Step Functions
    participant S3 as S3
    participant TR as Transcribe
    participant BR as Bedrock
    participant DB as DynamoDB

    S->>W: "मेरे पास कितने टाटा नमक हैं?"
    W->>SF: Voice note received
    
    SF->>S3: Store audio
    SF->>TR: Start transcription (hi-IN)
    TR->>TR: Speech to text
    TR->>SF: "mere paas kitne tata namak hain"
    
    SF->>BR: Parse intent
    BR->>SF: {intent: "check_inventory", product: "Tata Salt"}
    
    SF->>DB: Query inventory
    DB->>SF: {quantity: 45, unit: "packets"}
    
    SF->>BR: Generate response in Hindi
    BR->>SF: "आपकी दुकान में 45 पैकेट टाटा नमक हैं 📦"
    
    SF->>W: Send response
    W->>S: Display message
```

### Flow 3: ONDC Listing

```mermaid
sequenceDiagram
    participant S as Shopkeeper
    participant W as WhatsApp
    participant L as Lambda
    participant DB as DynamoDB
    participant OS as OpenSearch
    participant BR as Bedrock
    participant ONDC as ONDC API

    S->>W: "ONDC पर लिस्ट करो"
    W->>L: Text message
    
    L->>DB: Get inventory items
    DB->>L: Return products
    
    loop For each product
        L->>OS: Search ONDC category
        alt Match found
            OS->>L: Category code
        else No match
            L->>BR: Semantic matching
            BR->>L: Suggested category
            L->>S: Ask confirmation
            S->>L: Confirm
        end
        L->>DB: Update with ONDC category
    end
    
    L->>ONDC: POST /catalog/update
    ONDC->>L: 200 OK
    
    L->>DB: Update sync timestamp
    L->>W: "✅ 45 products listed on ONDC!"
    W->>S: Display success
```

### Flow 4: Pricing Intelligence

```mermaid
sequenceDiagram
    participant S as Shopkeeper
    participant W as WhatsApp
    participant L as Lambda
    participant DB as DynamoDB
    participant AU as Aurora
    participant PS as Personalize
    participant BR as Bedrock

    S->>W: "Tata Salt की सही कीमत क्या है?"
    W->>L: Pricing query
    
    L->>DB: Get product details
    DB->>L: Product info
    
    L->>AU: Query pricing history
    AU->>L: Market statistics
    
    L->>PS: Get recommendation
    PS->>L: Suggested price
    
    L->>BR: Generate insights
    BR->>L: Explanation in Hindi
    
    L->>W: Send recommendation
    W->>S: "₹22-24 recommended. Market avg: ₹23"
```

### Flow 5: ONDC Order Notification

```mermaid
sequenceDiagram
    participant ONDC as ONDC Network
    participant API as API Gateway
    participant L as Lambda
    participant DB as DynamoDB
    participant W as WhatsApp
    participant S as Shopkeeper

    ONDC->>API: POST /ondc/order (webhook)
    API->>L: Invoke order handler
    
    L->>L: Validate ONDC signature
    L->>DB: Store order
    
    L->>DB: Get store details
    DB->>L: Store info
    
    L->>W: Send order notification
    W->>S: "🛒 New order! ₹450"
    
    S->>W: "Accept"
    W->>L: Confirmation
    L->>ONDC: POST /order/confirm
    L->>DB: Update order status
```


## AWS Integrations

### 1. API Gateway Configuration

**Type**: REST API with regional endpoint

**Resources**:
- `/webhook` - POST - WhatsApp message ingestion
- `/ondc/order` - POST - ONDC order webhooks
- `/health` - GET - Health check

**Security**:
- WAF rules for rate limiting (1000 req/min per IP)
- API key validation for ONDC webhooks
- CORS disabled (server-to-server only)

**Integration**:
```yaml
/webhook:
  POST:
    integration: AWS_PROXY
    uri: arn:aws:lambda:ap-south-1:ACCOUNT:function:webhook-handler
    credentials: arn:aws:iam::ACCOUNT:role/APIGatewayLambdaRole
    responses:
      default:
        statusCode: 200
```

### 2. Lambda Functions

**Runtime**: Python 3.11
**Memory**: 512MB - 3GB (varies by function)
**Timeout**: 5s (webhook) to 900s (image processing)

**Environment Variables**:
```python
{
    'BEDROCK_MODEL_ID': 'anthropic.claude-3-sonnet-20240229-v1:0',
    'DYNAMODB_TABLE_USERS': 'vyaparmitra-users',
    'DYNAMODB_TABLE_INVENTORY': 'vyaparmitra-inventory',
    'S3_BUCKET_MEDIA': 'vyaparmitra-media',
    'SQS_QUEUE_URL': 'https://sqs.ap-south-1.amazonaws.com/ACCOUNT/messages',
    'WHATSAPP_API_TOKEN': '{{resolve:secretsmanager:whatsapp-token}}',
    'ONDC_API_BASE': 'https://api.ondc.org/v1',
    'LOG_LEVEL': 'INFO'
}
```

**IAM Permissions**:
- Bedrock: `InvokeModel`
- DynamoDB: `GetItem`, `PutItem`, `Query`, `UpdateItem`
- S3: `GetObject`, `PutObject`
- SQS: `SendMessage`, `ReceiveMessage`, `DeleteMessage`
- Transcribe: `StartTranscriptionJob`, `GetTranscriptionJob`
- Textract: `AnalyzeDocument`
- Secrets Manager: `GetSecretValue`

### 3. Step Functions

**Type**: Standard workflows (for long-running processes)

**Error Handling**:
```json
{
  "Retry": [
    {
      "ErrorEquals": ["States.TaskFailed"],
      "IntervalSeconds": 2,
      "MaxAttempts": 3,
      "BackoffRate": 2.0
    }
  ],
  "Catch": [
    {
      "ErrorEquals": ["States.ALL"],
      "Next": "HandleError"
    }
  ]
}
```

**Monitoring**:
- CloudWatch Logs for execution history
- EventBridge rules for failed executions
- SNS alerts for critical failures

### 4. DynamoDB Configuration

**Billing Mode**: On-Demand (auto-scaling)

**Point-in-Time Recovery**: Enabled

**Encryption**: AWS managed keys (KMS)

**Global Secondary Indexes**:
- Users: `store_id-index`
- Inventory: `product_name-index`
- Orders: `store_id-created_at-index`

**Streams**: Enabled for inventory table (trigger ONDC sync)

### 5. S3 Configuration

**Versioning**: Disabled (cost optimization)

**Encryption**: SSE-S3

**Lifecycle Rules**:
```json
{
  "Rules": [
    {
      "Id": "ArchiveImages",
      "Status": "Enabled",
      "Transitions": [
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        }
      ]
    },
    {
      "Id": "DeleteAudio",
      "Status": "Enabled",
      "Expiration": {
        "Days": 30
      },
      "Filter": {
        "Prefix": "audio/"
      }
    }
  ]
}
```

**Event Notifications**:
- Trigger Lambda on image upload to `images/` prefix

### 6. Bedrock Configuration

**Models**:
- `anthropic.claude-3-sonnet-20240229-v1:0` - Image analysis, complex reasoning
- `anthropic.claude-3-haiku-20240307-v1:0` - Fast text processing, intent parsing

**Inference Parameters**:
```python
{
    "max_tokens": 4096,
    "temperature": 0.3,  # Low for consistency
    "top_p": 0.9,
    "anthropic_version": "bedrock-2023-05-31"
}
```

**Guardrails**: Content filtering for inappropriate outputs

### 7. Amazon Transcribe

**Language Support**:
- Hindi (hi-IN)
- Tamil (ta-IN)
- Telugu (te-IN)

**Settings**:
```python
{
    'MediaFormat': 'ogg',
    'MediaSampleRateHertz': 16000,
    'Settings': {
        'ShowSpeakerLabels': False,
        'ChannelIdentification': False,
        'VocabularyName': 'kirana-products'  # Custom vocabulary
    }
}
```

**Custom Vocabulary**: Product names, brands common in Kirana stores

### 8. OpenSearch Serverless

**Collection Type**: Search

**Capacity**: Auto-scaling (2-10 OCUs)

**Index Settings**:
```json
{
  "number_of_shards": 2,
  "number_of_replicas": 1,
  "refresh_interval": "30s"
}
```

**Access Policy**: IAM-based, Lambda execution role only

### 9. Aurora PostgreSQL

**Engine**: Aurora PostgreSQL 15.4

**Instance**: Serverless v2 (0.5 - 2 ACUs)

**Backup**: Automated daily, 7-day retention

**Connections**: RDS Proxy for connection pooling

**Read Replicas**: 1 replica for analytics queries

### 10. EventBridge

**Rules**:
- Daily inventory sync to ONDC (cron: 0 2 * * ? *)
- Weekly pricing data aggregation (cron: 0 3 * * 0 *)
- Failed workflow alerts (event pattern: Step Functions failures)

**Targets**:
- Lambda functions
- SNS topics for alerts
- SQS for async processing

### 11. CloudWatch

**Metrics**:
- Custom: `MessageProcessingTime`, `BedrockInvocations`, `ONDCSyncSuccess`
- Lambda: Duration, Errors, Throttles
- DynamoDB: ConsumedReadCapacity, ConsumedWriteCapacity

**Alarms**:
- Lambda error rate > 5%
- API Gateway 5xx errors > 10/min
- DynamoDB throttling events
- Step Functions execution failures

**Dashboards**: Real-time monitoring of key metrics

### 12. Secrets Manager

**Secrets**:
- `whatsapp-api-token` - Meta Graph API access token
- `whatsapp-webhook-secret` - Signature verification
- `ondc-api-credentials` - ONDC integration keys
- `aurora-master-password` - Database credentials

**Rotation**: Automatic 90-day rotation for database passwords


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, I identified the following redundancies and consolidations:

**Redundant Properties:**
- 1.2 and 10.1 both test webhook signature verification - consolidated into Property 1
- 2.7 and 13.2 both test image processing error messages - consolidated into Property 7
- Multiple properties test language consistency (3.4, 9.3) - consolidated into Property 15

**Combined Properties:**
- Properties about ONDC category matching (5.1, 5.2, 5.3, 5.4) combined into comprehensive Property 11
- Properties about retry logic (7.6, 13.4) combined into Property 24
- Properties about data structure validation (2.5, 4.1) combined into Property 8

### Core Properties

**Property 1: Webhook Signature Validation**
*For any* incoming webhook request from Meta, the system SHALL verify the HMAC-SHA256 signature using the app secret, and SHALL reject requests with invalid signatures while accepting requests with valid signatures.
**Validates: Requirements 1.2, 10.1**

**Property 2: Message Enqueueing**
*For any* authenticated webhook message, the system SHALL enqueue it to SQS and return a 200 OK response to Meta.
**Validates: Requirements 1.3**

**Property 3: Authentication Failure Handling**
*For any* webhook request with an invalid signature, the system SHALL reject the request with a 403 status code and log a security event to CloudWatch.
**Validates: Requirements 1.4**

**Property 4: S3 Event Triggering**
*For any* image successfully stored in S3 under the `images/` prefix, the system SHALL trigger a Step Functions workflow for processing.
**Validates: Requirements 2.2**

**Property 5: Image Type Routing**
*For any* image classified as an invoice, the system SHALL route it to Textract for OCR processing, and for any image classified as a shelf photo, the system SHALL route it to Bedrock Claude 3 for product extraction.
**Validates: Requirements 2.3, 2.4**

**Property 6: Extraction Output Structure**
*For any* completed product extraction (from either Textract or Bedrock), the system SHALL return a valid JSON array where each element contains the required fields: product_name, quantity, price (if visible), and category.
**Validates: Requirements 2.5**

**Property 7: Low Confidence Flagging**
*For any* product extraction result with confidence score below 0.7, the system SHALL flag the item for user confirmation, and for any processing failure, the system SHALL send an error message in the user's language requesting a clearer photo.
**Validates: Requirements 2.6, 2.7**

**Property 8: Inventory Data Structure**
*For any* product extracted and stored in DynamoDB, the inventory item SHALL contain all required attributes: product_id, name, quantity, price, category, last_updated, store_id, and extraction_metadata.
**Validates: Requirements 4.1**

**Property 9: Duplicate Product Idempotence**
*For any* product that already exists in the inventory (matched by name and store_id), adding it again SHALL update the existing record rather than create a duplicate entry, ensuring idempotent behavior.
**Validates: Requirements 4.2**

**Property 10: Inventory Update Audit Trail**
*For any* inventory update operation, the system SHALL add a timestamp to the `updated_at` field and maintain version history in the item's metadata.
**Validates: Requirements 4.3**

**Property 11: ONDC Category Matching Workflow**
*For any* new inventory item, the system SHALL search OpenSearch for ONDC category matches, and when multiple matches are found with scores above 0.7, SHALL use Bedrock for semantic selection, and when no confident match exists (all scores below 0.7), SHALL request user clarification with suggested categories.
**Validates: Requirements 5.1, 5.2, 5.4**

**Property 12: ONDC Category Persistence**
*For any* ONDC category assignment (either from automatic matching or user confirmation), the system SHALL store the category code with the inventory item in DynamoDB.
**Validates: Requirements 5.3**

**Property 13: Category Learning**
*For any* user-confirmed category mapping, the system SHALL store the mapping in OpenSearch and apply it to similar products in future extractions.
**Validates: Requirements 5.5**

**Property 14: Voice Transcription**
*For any* voice note received via WhatsApp, the system SHALL download it to S3 and invoke Amazon Transcribe with the appropriate language code (hi-IN, ta-IN, or te-IN) based on user preference.
**Validates: Requirements 3.1**

**Property 15: Language Consistency**
*For any* user interaction, the system SHALL generate responses in the same language as the user's stored language preference, ensuring consistency across all message types (text, voice, image responses).
**Validates: Requirements 3.4, 9.3**

**Property 16: Low Transcription Confidence Handling**
*For any* transcription result with confidence below 0.7, the system SHALL request clarification from the user in their preferred language.
**Validates: Requirements 3.6**

**Property 17: Intent Execution**
*For any* successfully parsed intent (check_inventory, add_product, update_quantity, get_pricing, list_ondc, help), the system SHALL execute the corresponding action handler.
**Validates: Requirements 3.3**

**Property 18: Low Stock Alerting**
*For any* inventory item where quantity falls below the configured threshold, the system SHALL send a proactive WhatsApp alert to the shopkeeper.
**Validates: Requirements 4.5**

**Property 19: Pricing Data Retrieval**
*For any* pricing guidance request, the system SHALL query Aurora PostgreSQL for historical pricing data filtered by product category and geographic location (pincode).
**Validates: Requirements 6.1**

**Property 20: Personalize Invocation**
*For any* pricing request where historical data contains at least 10 data points, the system SHALL invoke Amazon Personalize to generate a recommended price range.
**Validates: Requirements 6.2**

**Property 21: Pricing Factors Inclusion**
*For any* pricing recommendation, the system SHALL include all required factors in the calculation: current market price, demand trends, seasonality, and competitor pricing (when available).
**Validates: Requirements 6.3**

**Property 22: Pricing Response Format**
*For any* pricing recommendation, the system SHALL return a response containing: recommended_price, price_range (min/max), market_average, and insights text in the user's language.
**Validates: Requirements 6.4**

**Property 23: Pricing Fallback**
*For any* pricing request where local market data is insufficient (fewer than 10 data points), the system SHALL provide a national average price with a disclaimer indicating limited local data.
**Validates: Requirements 6.5**

**Property 24: Retry with Exponential Backoff**
*For any* failed operation (ONDC API call, Lambda timeout, external service failure), the system SHALL retry up to 3 times with exponential backoff (2^attempt seconds), and SHALL alert operations if all retries fail.
**Validates: Requirements 7.6, 13.4**

**Property 25: Price Data Collection**
*For any* price set by a shopkeeper, the system SHALL store it in Aurora PostgreSQL pricing_history table with timestamp, location, and product details for future market analysis.
**Validates: Requirements 6.6**

**Property 26: ONDC Account Creation**
*For any* shopkeeper who enables ONDC integration, the system SHALL create an ONDC seller account using the store's registration details (name, phone, address, pincode).
**Validates: Requirements 7.1**

**Property 27: ONDC Catalog Formatting**
*For any* inventory item with an assigned ONDC category code, the system SHALL format it according to ONDC API specifications with required fields: id, descriptor, category_id, price, and quantity.
**Validates: Requirements 7.2**

**Property 28: ONDC Order Notification**
*For any* order received from ONDC webhook, the system SHALL parse the order payload and send a WhatsApp notification to the shopkeeper containing order_id, items count, total amount, and customer details.
**Validates: Requirements 7.5**

**Property 29: Natural Language Query Parsing**
*For any* text or transcribed voice message, the system SHALL use Bedrock to parse the query and extract intent type and entities (product names, quantities, prices).
**Validates: Requirements 8.1, 8.2**

**Property 30: Inventory Query Response**
*For any* inventory query where the product is found, the system SHALL retrieve the current quantity and generate a natural language response in the user's language, and when the product is not found, SHALL suggest similar products from the inventory.
**Validates: Requirements 8.3, 8.4, 8.5**

**Property 31: Ambiguous Query Handling**
*For any* query where intent confidence is below 0.7 or multiple products match the query, the system SHALL ask clarifying questions before executing the action.
**Validates: Requirements 8.6**

**Property 32: Language Detection and Storage**
*For any* shopkeeper's first message, the system SHALL detect the language (hi, ta, te, or en) from the message content and store it as the user's language_preference in DynamoDB.
**Validates: Requirements 9.1, 9.2**

**Property 33: Language Change Handling**
*For any* explicit language change request, the system SHALL update the user's language_preference in DynamoDB and send a confirmation message in the newly selected language.
**Validates: Requirements 9.4**

**Property 34: Technical Term Translation**
*For any* response containing technical terms (product names, ONDC categories, brand names), the system SHALL preserve the original English term and provide a transliterated version in the user's language.
**Validates: Requirements 9.5**

**Property 35: Language Detection Confidence**
*For any* language detection result with confidence below 0.8, the system SHALL ask the user to explicitly confirm their preferred language with options for hi, ta, te, and en.
**Validates: Requirements 9.6**

**Property 36: Store ID Uniqueness**
*For any* new shopkeeper registration, the system SHALL generate a unique store_id (UUID) and link it to the WhatsApp phone number, ensuring no duplicate store_ids exist.
**Validates: Requirements 10.2**

**Property 37: Authorization Check**
*For any* inventory data access request, the system SHALL verify that the requesting phone_number matches the store_id owner in the Users table before returning data.
**Validates: Requirements 10.3**

**Property 38: Suspicious Activity Response**
*For any* detected suspicious activity (multiple failed auth attempts, unusual access patterns), the system SHALL temporarily lock the account, set a flag in DynamoDB, and send a notification to the shopkeeper.
**Validates: Requirements 10.6**

**Property 39: Workflow Retry Logic**
*For any* Step Functions workflow step failure, the system SHALL retry the failed step up to 3 times before marking the workflow as failed and triggering an operations alert.
**Validates: Requirements 11.5**

**Property 40: Operation Prioritization**
*For any* high system load scenario (SQS queue depth > 1000), the system SHALL prioritize processing of critical message types (inventory updates, ONDC orders) over analytics queries.
**Validates: Requirements 11.6**

**Property 41: Sales Report Generation**
*For any* sales report request, the system SHALL query Athena to aggregate transaction data from the specified time period and return summary statistics.
**Validates: Requirements 12.1**

**Property 42: Insights Visualization**
*For any* insights generation request, the system SHALL invoke QuickSight to create visualizations for top-selling products, revenue trends, and inventory turnover.
**Validates: Requirements 12.2**

**Property 43: Insights Delivery**
*For any* completed insights generation, the system SHALL send a WhatsApp message with key metrics summary in the user's language, including a link to the full QuickSight dashboard.
**Validates: Requirements 12.3**

**Property 44: Anomaly Detection Alerting**
*For any* detected unusual pattern (stock depletion rate > 2x normal, price change > 20%, sudden demand spike), the system SHALL send a proactive alert to the shopkeeper with details.
**Validates: Requirements 12.4**

**Property 45: Historical Report Time Ranges**
*For any* historical data request, the system SHALL support and correctly filter data for the requested time range (30, 90, or 365 days from current date).
**Validates: Requirements 12.5**

**Property 46: Error Logging and Alerting**
*For any* AWS service failure or application error, the system SHALL log the error to CloudWatch with full context (request_id, user_id, error_type) and trigger an SNS alert for critical errors.
**Validates: Requirements 13.1**

**Property 47: ONDC Sync Queueing**
*For any* ONDC API unavailability (timeout, 5xx error), the system SHALL enqueue the sync operation to a dead-letter queue and retry when the service recovers.
**Validates: Requirements 13.3**

**Property 48: Data Corruption Recovery**
*For any* detected data corruption (invalid JSON, missing required fields, checksum mismatch), the system SHALL restore the affected records from the most recent DynamoDB point-in-time backup.
**Validates: Requirements 13.5**

**Property 49: Dual Error Notification**
*For any* critical error (data loss, security breach, service outage), the system SHALL send notifications to both the operations team (via SNS) and the affected user (via WhatsApp) with appropriate messaging for each audience.
**Validates: Requirements 13.6**

**Property 50: Onboarding Welcome**
*For any* shopkeeper's first message (identified by absence of user record in DynamoDB), the system SHALL respond with a welcome message and basic usage instructions in the detected language.
**Validates: Requirements 14.1**

**Property 51: Contextual Help**
*For any* help request, the system SHALL analyze the user's conversation_context (last_intent, pending_confirmation) and provide guidance specific to their current activity.
**Validates: Requirements 14.2**

**Property 52: Milestone Feedback**
*For any* completion of key actions (first photo upload, first ONDC listing, first pricing query), the system SHALL send encouraging feedback and suggest the next logical step.
**Validates: Requirements 14.3**

**Property 53: Error Correction Guidance**
*For any* user error (invalid command format, unsupported file type, missing required information), the system SHALL provide corrective guidance with a concrete example in the user's language.
**Validates: Requirements 14.4**

**Property 54: Re-engagement Messaging**
*For any* shopkeeper with no activity for 7 consecutive days, the system SHALL send a re-engagement message highlighting benefits and tips for using VyaparMitra.
**Validates: Requirements 14.5**

**Property 55: Feature Explanation**
*For any* question about a system feature, the system SHALL provide a brief explanation (under 200 characters) with a usage example in the user's language.
**Validates: Requirements 14.6**

**Property 56: Consent Collection**
*For any* data collection operation (storing inventory, enabling ONDC, collecting location), the system SHALL first obtain explicit consent from the user and explain how the data will be used.
**Validates: Requirements 15.1**

**Property 57: Data Deletion**
*For any* user-initiated data deletion request, the system SHALL remove all personal data (phone number, location, conversation history) from all storage systems (DynamoDB, S3, Aurora) within 30 days.
**Validates: Requirements 15.3**

**Property 58: ONDC Data Filtering**
*For any* data transmission to ONDC, the system SHALL filter out personal information (phone number, exact address) and only transmit business information (product catalog, store location at pincode level).
**Validates: Requirements 15.4**

**Property 59: Analytics Anonymization**
*For any* analytics data aggregation, the system SHALL anonymize store identifiers by hashing store_id and removing phone numbers before storing in the analytics database.
**Validates: Requirements 15.5**


## Error Handling

### Error Categories

**1. User Input Errors**
- Invalid image format or corrupted files
- Unclear photos with low extraction confidence
- Ambiguous voice commands
- Unsupported languages

**Handling Strategy**: Friendly error messages in user's language with corrective guidance

**2. External Service Failures**
- Meta Graph API unavailability
- ONDC API timeouts or errors
- AWS service throttling

**Handling Strategy**: Retry with exponential backoff, queue for later processing, notify user of delays

**3. Data Integrity Errors**
- Duplicate product detection conflicts
- Missing required fields in extraction
- Invalid ONDC category codes

**Handling Strategy**: Validation before storage, fallback to user confirmation, maintain audit logs

**4. Security Errors**
- Invalid webhook signatures
- Unauthorized data access attempts
- Suspicious activity patterns

**Handling Strategy**: Immediate rejection, security event logging, account locking for repeated violations

### Error Response Patterns

**Pattern 1: Retry with Backoff**
```python
def retry_with_backoff(func, max_attempts=3):
    for attempt in range(max_attempts):
        try:
            return func()
        except RetryableError as e:
            if attempt == max_attempts - 1:
                raise
            wait_time = 2 ** attempt
            time.sleep(wait_time)
            cloudwatch.put_metric_data(
                Namespace='VyaparMitra',
                MetricData=[{
                    'MetricName': 'RetryAttempt',
                    'Value': attempt + 1,
                    'Dimensions': [{'Name': 'Function', 'Value': func.__name__}]
                }]
            )
```

**Pattern 2: Graceful Degradation**
```python
def get_pricing_with_fallback(product, location):
    try:
        # Try local market data
        return get_local_pricing(product, location)
    except InsufficientDataError:
        # Fall back to regional data
        try:
            return get_regional_pricing(product, location.state)
        except InsufficientDataError:
            # Fall back to national average
            return get_national_pricing(product)
```

**Pattern 3: User-Friendly Error Messages**
```python
ERROR_MESSAGES = {
    'hi': {
        'unclear_image': 'फोटो साफ नहीं है। कृपया बेहतर रोशनी में फिर से फोटो भेजें 📸',
        'product_not_found': 'यह प्रोडक्ट नहीं मिला। क्या आप इसे जोड़ना चाहेंगे?',
        'ondc_error': 'ONDC से कनेक्ट नहीं हो पा रहा। हम फिर से कोशिश करेंगे 🔄'
    },
    'ta': {
        'unclear_image': 'புகைப்படம் தெளிவாக இல்லை. சிறந்த வெளிச்சத்தில் மீண்டும் அனுப்பவும் 📸',
        'product_not_found': 'இந்த தயாரிப்பு கிடைக்கவில்லை. சேர்க்க விரும்புகிறீர்களா?',
        'ondc_error': 'ONDC உடன் இணைக்க முடியவில்லை. மீண்டும் முயற்சிப்போம் 🔄'
    },
    'te': {
        'unclear_image': 'ఫోటో స్పష్టంగా లేదు. మంచి వెలుతురులో మళ్లీ పంపండి 📸',
        'product_not_found': 'ఈ ఉత్పత్తి కనుగొనబడలేదు. జోడించాలనుకుంటున్నారా?',
        'ondc_error': 'ONDC కనెక్ట్ కాలేదు. మళ్లీ ప్రయత్నిస్తాము 🔄'
    }
}

def send_error_message(error_type, user_language, phone_number):
    message = ERROR_MESSAGES.get(user_language, ERROR_MESSAGES['hi']).get(error_type)
    send_whatsapp_message(phone_number, message)
```

### Circuit Breaker Pattern

For external services (ONDC, Meta API), implement circuit breaker to prevent cascading failures:

```python
class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.last_failure_time = None
        self.state = 'CLOSED'  # CLOSED, OPEN, HALF_OPEN
    
    def call(self, func):
        if self.state == 'OPEN':
            if time.time() - self.last_failure_time > self.timeout:
                self.state = 'HALF_OPEN'
            else:
                raise CircuitBreakerOpenError()
        
        try:
            result = func()
            if self.state == 'HALF_OPEN':
                self.state = 'CLOSED'
                self.failure_count = 0
            return result
        except Exception as e:
            self.failure_count += 1
            self.last_failure_time = time.time()
            if self.failure_count >= self.failure_threshold:
                self.state = 'OPEN'
            raise
```

### Dead Letter Queues

**Configuration**:
- Main SQS queue: `vyaparmitra-messages`
- DLQ: `vyaparmitra-messages-dlq`
- Max receive count: 3
- DLQ retention: 14 days

**DLQ Processing**:
- Lambda function monitors DLQ
- Analyzes failure patterns
- Alerts operations for manual intervention
- Attempts reprocessing after fixes

### Monitoring and Alerting

**CloudWatch Alarms**:
```yaml
Alarms:
  - Name: HighErrorRate
    Metric: Errors
    Threshold: 5% of invocations
    Period: 5 minutes
    Action: SNS notification to ops team
  
  - Name: ONDCSyncFailures
    Metric: ONDCSyncFailure
    Threshold: 3 consecutive failures
    Action: SNS + PagerDuty alert
  
  - Name: ImageProcessingTimeout
    Metric: Duration
    Threshold: > 15 seconds
    Statistic: p95
    Action: SNS notification
  
  - Name: DLQDepth
    Metric: ApproximateNumberOfMessagesVisible
    Threshold: > 10 messages
    Action: SNS notification
```


## Testing Strategy

### Dual Testing Approach

VyaparMitra AI requires both unit tests and property-based tests for comprehensive coverage:

**Unit Tests**: Verify specific examples, edge cases, and integration points
**Property Tests**: Verify universal properties across all inputs through randomization

Both approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across the input space.

### Property-Based Testing

**Framework**: Hypothesis (Python)

**Configuration**: Minimum 100 iterations per property test due to randomization

**Test Organization**: Each correctness property from the design document maps to exactly one property-based test

**Tagging Convention**: 
```python
@pytest.mark.property_test
@pytest.mark.feature("vyaparmitra-ai")
@pytest.mark.property(1, "Webhook Signature Validation")
def test_property_1_webhook_signature_validation():
    """
    Property 1: For any incoming webhook request from Meta, 
    the system SHALL verify the HMAC-SHA256 signature.
    """
    pass
```

### Property Test Examples

**Property 1: Webhook Signature Validation**
```python
from hypothesis import given, strategies as st
import hmac
import hashlib

@given(
    payload=st.text(min_size=10, max_size=1000),
    secret=st.text(min_size=16, max_size=64),
    use_valid_signature=st.booleans()
)
@settings(max_examples=100)
@pytest.mark.property_test
@pytest.mark.feature("vyaparmitra-ai")
@pytest.mark.property(1, "Webhook Signature Validation")
def test_property_1_webhook_signature_validation(payload, secret, use_valid_signature):
    """
    Property 1: For any incoming webhook request, signature validation
    should accept valid signatures and reject invalid ones.
    """
    if use_valid_signature:
        signature = 'sha256=' + hmac.new(
            secret.encode(), 
            payload.encode(), 
            hashlib.sha256
        ).hexdigest()
        assert verify_webhook_signature(payload, signature, secret) == True
    else:
        invalid_signature = 'sha256=' + 'invalid_hash_value'
        assert verify_webhook_signature(payload, invalid_signature, secret) == False
```

**Property 9: Duplicate Product Idempotence**
```python
@given(
    store_id=st.uuids(),
    product=st.fixed_dictionaries({
        'name': st.text(min_size=3, max_size=50),
        'quantity': st.integers(min_value=1, max_value=1000),
        'price': st.floats(min_value=1.0, max_value=10000.0)
    })
)
@settings(max_examples=100)
@pytest.mark.property_test
@pytest.mark.feature("vyaparmitra-ai")
@pytest.mark.property(9, "Duplicate Product Idempotence")
def test_property_9_duplicate_product_idempotence(store_id, product):
    """
    Property 9: Adding the same product twice should update, not duplicate.
    """
    # Add product first time
    result1 = add_product_to_inventory(store_id, product)
    initial_count = get_inventory_count(store_id)
    
    # Add same product again
    result2 = add_product_to_inventory(store_id, product)
    final_count = get_inventory_count(store_id)
    
    # Count should not increase
    assert final_count == initial_count
    
    # Should be same product_id
    assert result1['product_id'] == result2['product_id']
```

**Property 15: Language Consistency**
```python
@given(
    language=st.sampled_from(['hi', 'ta', 'te', 'en']),
    message_type=st.sampled_from(['text', 'voice', 'image_response']),
    content=st.text(min_size=10, max_size=200)
)
@settings(max_examples=100)
@pytest.mark.property_test
@pytest.mark.feature("vyaparmitra-ai")
@pytest.mark.property(15, "Language Consistency")
def test_property_15_language_consistency(language, message_type, content):
    """
    Property 15: All responses should match user's language preference.
    """
    user_context = {'language_preference': language}
    
    response = generate_response(content, message_type, user_context)
    
    # Detect language of response
    detected_language = detect_language(response)
    
    assert detected_language == language
```

**Property 24: Retry with Exponential Backoff**
```python
@given(
    max_attempts=st.integers(min_value=1, max_value=5),
    failure_count=st.integers(min_value=0, max_value=10)
)
@settings(max_examples=100)
@pytest.mark.property_test
@pytest.mark.feature("vyaparmitra-ai")
@pytest.mark.property(24, "Retry with Exponential Backoff")
def test_property_24_retry_exponential_backoff(max_attempts, failure_count):
    """
    Property 24: Failed operations should retry with exponential backoff.
    """
    call_times = []
    
    def failing_operation():
        call_times.append(time.time())
        if len(call_times) <= failure_count:
            raise RetryableError()
        return "success"
    
    if failure_count < max_attempts:
        result = retry_with_backoff(failing_operation, max_attempts)
        assert result == "success"
    else:
        with pytest.raises(RetryableError):
            retry_with_backoff(failing_operation, max_attempts)
    
    # Verify exponential backoff timing
    for i in range(1, min(len(call_times), max_attempts)):
        time_diff = call_times[i] - call_times[i-1]
        expected_wait = 2 ** (i-1)
        assert time_diff >= expected_wait * 0.9  # Allow 10% tolerance
```

### Unit Testing Strategy

**Focus Areas**:
1. **Integration Points**: WhatsApp webhook, ONDC API, Bedrock invocations
2. **Edge Cases**: Empty images, malformed JSON, unsupported languages
3. **Error Conditions**: Service timeouts, invalid signatures, data corruption
4. **Specific Examples**: Known product names, test phone numbers, sample invoices

**Example Unit Tests**:

```python
def test_webhook_handler_returns_200_for_valid_request():
    """Specific example: Valid Meta webhook should return 200."""
    event = create_valid_webhook_event()
    response = lambda_handler(event, {})
    assert response['statusCode'] == 200

def test_bedrock_extraction_handles_empty_image():
    """Edge case: Empty image should return empty product list."""
    empty_image_s3_uri = 's3://bucket/empty.jpg'
    result = extract_products_from_image(empty_image_s3_uri, 'hi')
    assert result == []

def test_ondc_sync_handles_api_timeout():
    """Error condition: ONDC timeout should queue for retry."""
    with mock.patch('requests.post', side_effect=Timeout()):
        result = sync_to_ondc('store-123')
        assert result['success'] == False
        assert result['queued_for_retry'] == True

def test_language_detection_for_hindi_message():
    """Specific example: Hindi message should be detected correctly."""
    message = "मेरे पास कितने टाटा नमक हैं?"
    detected = detect_language(message)
    assert detected == 'hi'
```

### Integration Testing

**Test Environments**:
- **Dev**: Full AWS stack with test data
- **Staging**: Production-like environment with synthetic traffic
- **Production**: Canary deployments with real traffic monitoring

**Integration Test Scenarios**:
1. End-to-end shelf photo processing
2. Voice command to inventory update
3. ONDC order notification flow
4. Multi-language conversation flow
5. Pricing intelligence with real market data

**Tools**:
- AWS SAM for local Lambda testing
- LocalStack for AWS service mocking
- Postman for API testing
- Artillery for load testing

### Test Data Management

**Synthetic Data Generation**:
```python
# Generate test inventory items
@st.composite
def inventory_item(draw):
    return {
        'product_id': str(draw(st.uuids())),
        'name': draw(st.sampled_from([
            'Tata Salt', 'Fortune Oil', 'Parle-G', 
            'Maggi Noodles', 'Britannia Bread'
        ])),
        'quantity': draw(st.integers(min_value=0, max_value=500)),
        'price': draw(st.floats(min_value=5.0, max_value=500.0)),
        'category': draw(st.sampled_from([
            'Grocery', 'Snacks', 'Beverages', 'Personal Care'
        ]))
    }
```

**Test Fixtures**:
- Sample shelf images (clear, blurry, partial)
- Sample invoices (various formats)
- Voice notes in Hindi, Tamil, Telugu
- ONDC order payloads
- Market pricing data

### Performance Testing

**Load Test Scenarios**:
1. 1000 concurrent webhook requests
2. 100 simultaneous image processing workflows
3. 500 voice notes per minute
4. 50 ONDC syncs per minute

**Performance Targets**:
- Webhook response: < 5 seconds (p99)
- Image processing: < 15 seconds (p95)
- Voice transcription: < 10 seconds (p95)
- Inventory query: < 2 seconds (p99)

**Tools**: Artillery, AWS CloudWatch Synthetics

### Continuous Testing

**CI/CD Pipeline**:
```yaml
stages:
  - lint: Ruff, Black, MyPy
  - unit_tests: pytest with coverage > 80%
  - property_tests: pytest with hypothesis (100 examples each)
  - integration_tests: SAM local + LocalStack
  - security_scan: Bandit, Safety
  - deploy_dev: AWS SAM deploy to dev
  - smoke_tests: Basic functionality verification
  - deploy_staging: AWS SAM deploy to staging
  - load_tests: Artillery against staging
  - deploy_production: Canary deployment with monitoring
```

**Test Coverage Goals**:
- Unit test coverage: > 80%
- Property test coverage: All 59 properties implemented
- Integration test coverage: All critical user flows
- Edge case coverage: All error conditions tested

### Monitoring in Production

**Synthetic Monitoring**:
- CloudWatch Synthetics canaries
- Hourly health checks
- End-to-end flow validation
- Multi-region availability checks

**Real User Monitoring**:
- CloudWatch RUM for frontend (WhatsApp interactions)
- X-Ray for distributed tracing
- Custom metrics for business KPIs (inventory digitization rate, ONDC listing success)

