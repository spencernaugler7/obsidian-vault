---
title: Generalized AnyMeeting Webhooks - Equiti Engineering
source: https://cloudbreak.atlassian.net/wiki/spaces/EE/pages/4089249796/Generalized+AnyMeeting+Webhooks#4.-High-Level-Architecture%5BhardBreak%5D%5BhardBreak%5D4.1-Architecture
author:
  - "@Xiang Xu"
reviewers: "@Jaime Cerdas @Marco Ricci @Jonathan Knowles @Sameer Khavanekar @Rolando Arrojo"
published:
created: 2026-12-22
description:
tags:
  - clippings
jira_epic: "[https://cloudbreak.atlassian.net/browse/IE-2324](https://cloudbreak.atlassian.net/browse/IE-2324)"
---
## 1. Abstract

This project introduces a webhook-based interaction integration architecture between Voyce (Other customer), Gateway, and Martti Core to support interaction creation and real-time interaction lifecycle notifications.

The new architecture allows Voyce to create interactions through Gateway, register webhook subscriptions for specific interaction events, and receive asynchronous notifications as interaction statuses and agent activities change. Martti Core remains responsible for interaction routing, status monitoring, and agent-related business logic, while Gateway manages subscription registration, event processing, and webhook delivery.

The goal is to provide a standardized, scalable, and reliable integration model that improves interaction lifecycle visibility, reduces direct system dependencies, and establishes a foundation for future third-party integrations.

## 2. Working Backwards: Problem & Tenets

### 2.1 Problem Statement

- **Customer Problem:**
    The current Outsource integration supports basic interaction creation and routing, but it has limitations in providing external systems with visibility into interaction lifecycle events and status changes:
    - External systems have limited visibility into interaction status after submitting an interaction request.
    - Third-party systems cannot receive real-time notifications when interaction statuses change or agent-related events occur.
    - External integrations may need to implement additional polling mechanisms to monitor interaction progress.
    - There is no standardized subscription mechanism for external systems to specify which interaction events they want to receive.
- These limitations increase integration complexity, create unnecessary dependencies, and make it difficult to provide a consistent experience across different integration partners.
- **Business Goal:**
    - Provide a standardized API framework for interaction creation and lifecycle event notifications.
    - Improve external system visibility into interaction status and agent activities.
    - Reduce the need for continuous polling by supporting asynchronous webhook notifications.
    - Decouple interaction business logic from external integration and event delivery responsibilities.
    - Simplify onboarding and reduce custom development effort for third-party integration partners.
    - Establish a scalable foundation for future event-driven integrations.
- **User Story:**
    
    **External Integration Partner**
    
    As a third-party integration partner, I want to create interpretation interactions and subscribe to relevant lifecycle events through standardized APIs, so that I can monitor interaction progress and provide a seamless interpretation experience to my users without implementing custom polling mechanisms.
    
    **End User**
    
    As a customer requesting interpretation, I want the external application to keep me informed about the progress of my interpretation request, so that I know when my request is being processed, when an interpreter is assigned, and when the interaction is answered or completed.
    
    **Operations Team**
    
    As an operations team member, I want interaction lifecycle events to be consistently communicated between Martti Core, Gateway, and external systems, so that integration issues can be diagnosed and managed more efficiently.

### 2.2 Tenets (Guiding Principles)

- **Reuse Existing Interaction Lifecycle**  
    Martti Core remains the source of truth for interaction creation, routing, status monitoring, and agent-related business logic. The new integration architecture should leverage existing interaction lifecycle processes rather than introduce parallel interaction management flows.
- **Separation of Responsibilities**  
    Martti Core is responsible for interaction business logic and lifecycle management, while Gateway handles external integration, webhook subscription management, event processing, and notification delivery. Each system should maintain clearly defined responsibilities.
- **Simplicity Over Complexity**  
    Prefer standardized API and event-driven integration patterns that address current business needs while allowing future expansion. Avoid introducing unnecessary dependencies or duplicating existing Martti business logic.
- **Security by Default**  
    The system handles customer information and communication sessions. All APIs and webhook communications must enforce appropriate authentication, protect sensitive data, validate external inputs, and prevent unauthorized access.
- **Extensibility Over One-Off Integrations**  
    The architecture should support future third-party integrations beyond Voyce. APIs, event definitions, and subscription mechanisms should use generic concepts rather than customer-specific logic.
- **Reliability Over Real-Time Optimization**  
    Interaction creation and routing are business-critical workflows. Event publishing and webhook delivery should prioritize reliable processing, retry handling, and recoverability over achieving the lowest possible latency.
    

### 2.3 Scope

**In Scope:**

- **Interaction Creation & Management**
    - Integrate Voyce with Gateway for interaction creation.
    - Forward interaction creation requests from Gateway to Martti Core.
    - Reuse existing Martti interaction routing and lifecycle management logic.
- **Webhook Subscription Management**
    - Provide API for Voyce to register webhook subscriptions. (In Interaction Creation API)
    - Support subscription configuration by interaction ID, webhook URL, and event types.
    - Persist and manage registered webhook subscriptions.
- **Interaction Event Publishing**
    - Enable Martti Core to publish interaction lifecycle events to Gateway.
    - Support relevant interaction status changes and agent-related events.
    - Define standardized event payloads and delivery mechanisms.
- **Webhook Notification Delivery**
    - Enable Gateway to receive interaction events from Martti Core.
    - Match incoming events against registered subscriptions.
    - Forward matching events to Voyce registered webhook endpoints.
    - Support notification delivery tracking and failure handling.

**Out of Scope (V1):**

- **Advanced Event Management**
    - Customer-configurable event filtering rules.
    - Complex event aggregation and transformation.
    - Event replay and historical event retrieval.
- **Advanced Subscription Management**
    - Customer-managed subscription administration portal.
    - Dynamic subscription rules based on interaction status.
    - Cross-interaction or tenant-wide event subscriptions.
- **Advanced Analytics & Reporting**
    - Webhook delivery reporting dashboards.
    - Historical event analytics.
    - SLA reporting and notification performance analytics.
- **Additional Integration Channels**
    - Integrations with third-party systems beyond the initial Voyce integration.
    - SMS or chat-based notification channels.
    - Additional event consumers beyond the defined Gateway-to-Voyce workflow.

### 2.4 Current State & Existing Implementation

#### 2.4.1 Architecture & Flow

- **System Diagram:** The current integration allows Voyce to outsource ASL requests to the Martti platform. Voyce owns the request lifecycle, while Martti manages interpreter routing and call execution.
- **User/Data Flow:**  
![[user_dataflow.png]]
- **Business Logic:**

| Component                                        | Responsibility                                             |
| ------------------------------------------------ | ---------------------------------------------------------- |
| Voyce                                            | Creates and closes outsource requests                      |
| Voyce Outsource API (Voyce)                      | Validates acceptance and receives completion notifications |
| Martti                                           | Routes interpreters and manages interactions               |
| Cloudbreak Gateway API (Martti)                  | Integration between Voyce and Martti                       |
| Twilio Video / AnyMeeting (Communication Engine) | Hosts the meeting                                          |

#### 2.4.2 Data & State Management

- **Data Models:**  
    The outsource request contains the request ID, customer name, meeting type, and any additional notes required to create an interaction in Martti. When an interpreter accepts the interaction, Martti sends the interpreter information to the Voyce Outsource API for acceptance validation.
- **State Handling:**  
    The interaction state is managed by the Martti platform throughout its lifecycle, progressing from **Created → Queued → Assigned → Accepted → In Progress → Completed**. If the acceptance validation fails, the interaction is cancelled and the interpreter is returned to the routing queue.
    
    The Voyce Gateway API is a stateless integration service and does not maintain session or interaction state. It simply forwards requests between Voyce and Martti, while Martti is responsible for tracking the interaction lifecycle until completion.
- **Data Volume/Traffic:**  
    The system currently processes approximately 482 **outsourced interactions per day**. Each interaction generates up to four API calls between Voyce and Martti:
    - Create (POST /v2/interaction) Voyce → Martti
    - Accept (POST /v1/outsource/accept) Martti → Voyce
    - Finish (POST /v1/outsource/finish) Martti → Voyce
    - Delete (DELETE /v2/interaction/{InteractionId}) Voyce → Martti

#### 2.4.3 Dependencies & Integrations

- **Upstream/Downstream Services:**  
    **Upstream**
    - Voyce System
    **Downstream**
    - Martti Routing
    - MVCC Agent
- **Third-Party Providers:**
    - Twilio Video
    - AnyMeeting
- **API Contracts:**  

| API                                           | Purpose                         | **Request**                                                                                                                                                                              | **Response**                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| --------------------------------------------- | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| POST /v1/outsource                            | Create outsourced interaction   | {<br>    "requestId":"string",<br>    "customerName":"John Doe",<br>    "meetingType":"TwilioVideo",<br>    "note":"Code: 123456"<br>}                                                   | {<br>    "id":"string",<br>    "status":"CREATED",<br>    "meetingType":"string",<br>    "customerName":"string",<br>    "createdAt":"2026-07-09T20:45:30.493Z",<br>    "updatedAt":"2026-07-09T20:45:30.493Z"<br>}                                                                                                                                                                                                                                       |
| POST /v1/outsource/accept                     | Validate interpreter acceptance | {<br>    "outSourceId":"sample string 1",<br>    "interpreterFirstName":"sample string 2",<br>    "interpreterLastName":"sample string 3",<br>    "interpreterId":"sample string 4"<br>} | {<br>    "message":"sample string 1",<br>    "statusCode":"sample string 2",<br>    "outsourceInteractionId":"sample string 3",<br>    "voyceRequestId":"sample string 4",<br>    "twilioToken":"sample string 5",<br>    "roomName":"sample string 6",<br>    "region":"sample string 7",<br>    "meetingType":"sample string 8",<br>    "meetingUrl":"sample string 9",<br>    "customerName":"sample string 10",<br>    "note":"sample string 11"<br>} |
| POST /v1/outsource/finish                     | Notify interaction completion   | {<br>    "outSourceId":"sample string 1",<br>    "reason":"sample string 2",<br>    "successJoin":"sample string 3"<br>}                                                                 | {<br>    "message":"sample string 1",<br>    "statusCode":"sample string 2"<br>}                                                                                                                                                                                                                                                                                                                                                                          |
| DELETE /v1/outsource/{outsourceInteractionId} | Close interaction               | N/A                                                                                                                                                                                      | {<br>    "id":"string",<br>    "status":"CREATED",<br>    "assignedWorkerSid":"string",<br>    "twilioRoomSid":"string",<br>    "twilioRoomAccessToken":"string",<br>    "meetingType":"string",<br>    "meetingUrl":"string",<br>    "customerName":"string",<br>    "customerNote":"string",<br>    "createdAt":"2026-07-09T20:45:30.496Z",<br>    "updatedAt":"2026-07-09T20:45:30.496Z",<br>    "acceptedAt":"2026-07-09T20:45:30.496Z"<br>}          |

**Error Code Summary:**

| HTTP Status                 | Name                       | Description                                                                                                                                                    | Action                                                  |
| --------------------------- | -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| **200 OK**                  | Success                    | The request was processed successfully.                                                                                                                        | Continue normal workflow.                               |
| **201 Created**             | Resource Created           | A new outsource interaction was successfully created.                                                                                                          | Store the returned resource information if applicable.  |
| **400 Bad Request**         | Invalid Request            | The request payload is invalid, missing required fields, or contains malformed data.                                                                           | Correct the request and retry.                          |
| **401 Unauthorized**        | Authentication Failed      | The request could not be authenticated due to missing or invalid credentials.                                                                                  | Verify authentication credentials and retry.            |
| **403 Forbidden**           | Access Denied              | The client is authenticated but does not have permission to perform the requested operation.                                                                   | Verify permissions or API access configuration.         |
| **412 Precondition Failed** | Business Validation Failed | The request failed a business rule or precondition. For example, the outsource request has already been accepted, cancelled, or is no longer in a valid state. | Do not retry automatically.  <br>( No Agents available) |

#### 2.4.4 Environments & Deployment

- **Infrastructure:**  
    The integration consists of two services:
    - **Voyce Gateway API** – Hosted within the Martti platform and serves as the integration layer between Martti and Voyce.
    - **Voyce Outsource API** – Hosted within the Voyce platform and exposes endpoints for interpreter acceptance and interaction completion.
    
    Both services communicate over secure HTTPS APIs.
    
- **Deployment Constraints:**  
    Changes to the integration require coordinated deployments between the Voyce and Martti teams to maintain API compatibility. Any changes to request or response contracts should be deployed in a backward-compatible manner to avoid service interruptions.
- **Feature Flags:**  
    The outsource integration is enabled through system configuration and is not currently controlled by feature flags or tenant-specific settings.

#### 2.4.5 Known Limitations & Tech Debt

- **Fragile Areas:**
    - Acceptance validation is synchronous; a failed acceptance callback results in the interaction being cancelled and the interpreter returned to the routing queue.
    - Race conditions may occur if a request is cancelled in Voyce while an interpreter is accepting the interaction in Martti.
    - There is currently no automatic retry mechanism for failed callback requests.
- **Observability Gaps:**
    - Limited end-to-end request tracing across Voyce and Martti.
    - Callback failures and API latency are not fully monitored.
    - Additional logging and alerting would improve troubleshooting and operational visibility.

## 3. Options Considered  

**We recommend implementing the Webhook/Event Subscription API for the initial release.** This option provides real-time updates with lower API traffic.

| Feature                           | Option 1                                                                    | Option 2 (Selected)                                                  | Option 3                           | **Option 4**                                                                                               |
| --------------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Interaction Status Monitoring** | Status Polling API                                                          | Webhook/Event Subscription                                           | Hybrid (Polling + Webhook)         | Stream Subscription (SSE/WebSocket)                                                                        |
| **Approach**                      | Client periodically calls GET /api/v1/interactions/{outsourceInteractionId} | Client registers a callback URL and receives status change events    | Support both polling and webhooks  | Client opens a persistent connection and receives real-time status updates until the interaction completes |
| **Pros**                          | Simple implementation, reliable, easy for third-party integration           | Real-time updates, lower API traffic                                 | Supports all integration scenarios | Near real-time updates, low network overhead, no webhook registration required                             |
| **Cons**                          | Polling delay and additional API requests                                   | Requires webhook management, retries, authentication, and monitoring | Highest implementation complexity  | Requires long-lived connections, connection lifecycle management, and additional server resources          |
| **Recommendation**                | Future implementation to expand to other vendors other than Voyce           | **Initial Release (Voyce)**                                          | Long-term Option                   | Consider if customers require real-time session monitoring or interactive applications                     |

## 4. High-Level Architecture  
  
4.1 Architecture

The Outsource Integration platform provides APIs for external systems (such as Voyce and future third-party integrations) to create interpretation requests, monitor interaction status, and receive event notifications.

The architecture consists of:

- **External Client Systems**
    - Voyce
    - Third-party applications
- **Cloudbreak Gateway API**
    - Receives API requests
    - Validates requests
    - Creates and manages interactions
    - Exposes interaction-request, option, cancellation/finish, and webhook APIs
- **Interaction Service**
    - Manages interaction lifecycle
    - Handles status transitions
    - Routes notifications
- **Database**
    - Stores interaction data
    - Stores webhook subscriptions
- **Martti Routing System**
    - Assigns interpreters
    - Updates interaction status

### **4.2 Service-Level Objectives (SLOs)**  

The APIs support interpreter request creation and interaction monitoring. Availability targets are based on business impact:

Creating an interaction directly impacts customer ability to request interpretation services.  
Status monitoring and webhook delivery are important but can tolerate temporary delays because clients can retry or fall back to polling (not currently supported in this design).  

| Metric                   | Target      | Rationale                                                                                                                                     | How Measured                                                                                       |
| ------------------------ | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Availability             | 99.9%       | Interaction creation is a customer-facing workflow. Higher availability requires additional infrastructure and operational cost.              | Synthetic API monitoring, API gateway availability metrics, percentage of successful 2xx responses |
| Latency (p99)            | < 500ms     | API requests mainly perform validation and database operations. Sub-second response provides acceptable integration experience.               | Application performance monitoring (APM), API gateway latency metrics                              |
| Throughput               | 100 TPS     | Based on expected peak interpretation request creation volume. Current business volume does not require high-volume transactional processing. | Load testing, production API request metrics                                                       |
| Status Update Delay      | < 5 seconds | External systems need timely visibility into interpreter workflow changes.                                                                    | Event timestamp comparison and monitoring metrics                                                  |
| Webhook Delivery Success | > 99%       | Failed webhook deliveries can be retried. Temporary failures should not impact interaction processing.                                        | Webhook delivery logs and retry metrics                                                            |

### 4.3 System Context Diagram

#### 4.3.1 Overview

The integration architecture establishes a webhook-based communication flow between Voyce (Third party), Gateway, and Martti Core to support interaction creation and real-time interaction event notifications.

Voyce initiates interaction creation requests through Gateway. Gateway forwards these requests to Martti Core, which is responsible for creating and managing interactions according to Martti's existing business logic, including interaction routing, status monitoring, agent assignment, and agent answer handling.

When creating an interaction through the API, Voyce registers a webhook subscription through Gateway, specifying the interaction ID, the events it wants to receive, and the destination webhook URL.

Throughout the interaction lifecycle, Martti Core sends relevant interaction events to Gateway. Gateway evaluates each incoming event against the registered subscriptions and forwards matching events to the corresponding Voyce webhook endpoint.

This architecture keeps interaction lifecycle management and business logic within Martti Core, while Gateway serves as the integration layer responsible for subscription management and event delivery between Martti and Voyce.  

#### 4.3.2 Interaction Flow:  

![[interaction_flow_anymeeting_webhooks.png]]

#### 4.3.3 Status Monitoring Flow:  

![[status_monitoring_flow.png]]

#### 4.3.4 Webhook Notification Flow:  

![[interaction_flow.png]]

#### 4.4 Dependencies  

| Dependency               | Purpose                                             | Failure Behavior (Fallback)                                                                             |
| ------------------------ | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Martti Routing System    | Assign interpreter and manage interaction lifecycle | Interaction remains in current state. Retry routing request. Mark failure if timeout threshold exceeded |
| PostgreSQL Database      | Store interactions, webhook subscriptions           | Fail request. No interaction should be created without persistence                                      |
| Webhook Delivery Service | Send interaction status notifications               | Retry delivery. Interaction processing continues even if webhook delivery fails                         |
| Authentication Service   | Validate API credentials and MarttiClientKey        | Fail closed. Reject unauthorized requests                                                               |

---

## 5. Detailed Design

### 5.1 Overview

This enhancement extends the existing Outsource Integration framework to support additional meeting scenarios, interpreter preferences, and third-party integrations.

The design includes:

1. New APIs to support options:
    - Language selection
    - Interpreter gender preference
    - Interpreter video preference
2. Event Subscription
    - Extend Creation API for subscription
    - Event call back engine
    - Supported events: request.created, request.completed, request.accepted, request.waiting

### 5.2 API Interface

#### 5.2.1 Create Interaction

##### Endpoint

`POST /api/v2/interaction`

##### Header

`api-key: {martti client key} (Authentication key)`

##### Request

|   |   |   |   |   |
|---|---|---|---|---|
|Field|Type|Required|Description|Example|
|requestId|String|Yes|Unique request identifier from the client systemThird-party meeting URL. Required for AnyMeeting|REQ-12345|
|customerName|String|Yes|Customer display name|John Doe|
|meetingUrl|String|Yes|Third-party meeting URL. Required for AnyMeeting|https://teams.microsoft.com/...|
|language|String|Yes|Requested language. Defaults to ASL|929b39e8-e5c2-4f23-91cb-4a2dd3c91422|
|languageScope|String|Yes|Language reference scheme|MARTTI_LANGUAGES|
|genderOption|String|No|Interpreter gender preference  <br>Defaults to No Preference|Female,Male, etc|
|channel|String|No|Defaults to Video now|Audio, Video|
|note|String|No|Additional request information|Code:123456|
|additionalInfo|String|No|Additional information (Json file in DoxyMe Integration)|Whatever|
|eventWebhook|String|No|The webhook that every event for this transaction will send back to.|https://www.voyceglobal.com/EventListener|
|registeredEvents|String Array|No|Registered Events|request.created,request.completed,request.accepted,request.waiting|

##### Processing Logic

The API will:

1. Validate required fields.
2. Verify that the api-key header is valid, then create the interaction for the associated Martti client.
3. Create the subscription for event callbacks.
4. Send the interaction to Martti routing.

Example supported providers for AnyMeeting:

- Microsoft Teams
- Zoom
- Webex

##### Response (201 Created)

|   |   |   |
|---|---|---|
|Field|Type|Description|
|id|UUID|Created interaction ID|
|subscriptionId|String|subscription uuid|
|interactionName|String|IR number of transaction|

#### 5.2.2 Language List API

##### Endpoint

`GET /api/v2/languages`

##### Header

`api-key: {martti client key} (Authentication key)`

##### Response (200 OK)

```json
[
    {
        "languageId":"929b39e8-e5c2-4f23-91cb-4a2dd3c91422",
        "languageName":"American Sign Language"
    },
    {
        "languageId":"dd8fd664-551e-4fa2-934b-b5c34fba5a0a",
        "languageName":"Spanish"
    }
]
```

#### 5.2.3 Gender Option API

##### Endpoint

`GET /api/v2/genders`

##### Header

`api-key: {martti client key} (Authentication key)`

##### Response

```json
[   
	{
		"id": "dd8fd664-551e-4fa2-934b-b5c34fba5a0a",
		"name": "NoPreference"   
	},   
	{
		"id": "dd8fd664-551e-4fa2-934b-b5c34fba5a0a",
		"name": "MalePreferred"   
	},   
	{
		"id": "dd8fd664-551e-4fa2-934b-b5c34fba5a0a",
		"name": "FemalePreferred"   
	},
	{
		"id": "dd8fd664-551e-4fa2-934b-b5c34fba5a0a",
		"name": "Male"   
	},
	{
		"id": "dd8fd664-551e-4fa2-934b-b5c34fba5a0a",
		"name": "Female"   
	} 
]
```

#### 5.2.4 Event Consumer API (Used by Core Only, Internal)

##### Endpoint

`POST /api/v2/gateway-events`

##### Header

`api-key: {martti client key} (Authentication key)`

##### Request

```json
{
	"event": "request.created",
	"eventId":"dd8fd664-551e-4fa2-934b-b5c34fba5a0",
	"timestamp": "2026-12-10T15:30:00Z",
	"data": "{\"participantCount\": 1, \"providerCount\": 1}",
	"interactionId": "123e4567-e89b-12d3-a456-426614174000" 
}
```

##### Response (200 OK)

| HTTP Status               | Meaning                                         |
| ------------------------- | ----------------------------------------------- |
| 200 OK                    | Event successfully processed synchronously      |
| 400 Bad Request           | Invalid event format or missing required fields |
| 401 Unauthorized          | Authentication failed                           |
| 404 Not Found             | Unknown resource                                |
| 500 Internal Server Error | Internal processing failure                     |

#### Supported Events

request.created, request.completed, request.accepted, request.waiting

This is an internal API exclusively used by Martti Core to submit gateway events to the Gateway service. It is not intended for external or direct customer access.

When Martti Core calls this API, it provides the event details, including the event type, payload, and associated interaction ID. The Gateway service then uses the interaction ID to look up the corresponding webhook subscription in its subscription table and distributes the event to the customer's configured webhook endpoint.

This API serves as the internal entry point for receiving events from Martti Core and handling webhook event distribution to subscribed customers.  

| Event Type        | Trigger Condition                                                                     | Sample Payload                                                                                                             | **Value** |
| ----------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | --------- |
| request.created   | When an interaction is successfully created.                                          | json { "interactionId": "dd8fd664-551e-4fa2-934b-b5c34fba5a0", "interactionName": "Voyce Interpretation Request" }         | 1         |
| request.waiting   | When an interaction enters the waiting queue. Maybe send multiple time in the future. | json { "interactionId": "dd8fd664-551e-4fa2-934b-b5c34fba5a0", "estimationWaitingTime": 120 }                              | 2         |
| request.accepted  | When an interpreter accepts an interaction.                                           | json { "interactionId": "dd8fd664-551e-4fa2-934b-b5c34fba5a0", "interpreterId": "A-789", "interpreterName": "John Smith" } | 4         |
| request.completed | When an interaction is completed and terminated.                                      | json { "interactionId": "dd8fd664-551e-4fa2-934b-b5c34fba5a0", "totalServiceMinutes": 20, "waitSeconds": 105 }             | 8         |

**Note:**

- All events are contained within the common event envelope, which includes event, eventId, timestamp, data, and interactionId. The data field contains the event-specific payload.
- estimationWaitingTime and waitSeconds are expressed in seconds. (estimationWaitingTime will be null in the first version until we have it in Martti)
- totalServiceMinutes is expressed in minutes.

### 5.3 Data Model

#### 5.3.1 Store

**PostgreSQL (Existing Outsource Database)**

The solution will reuse the Martti Interaction table for the live interaction session and queuing lifecycle. Webhook subscriptions will be stored separately in WebhookSubscription.

- WebhookSubscription
    - Stores third-party webhook registrations for future event-based notifications.
- MarttiClientOrganizationMapping
    - Stores api key mapped to Martti client Id

#### 5.3.2 Schema

- WebhookSubscription

| Field            | Type          | Required | Description                                                                                                                     |
| ---------------- | ------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------- |
| subscriptionId   | UUID          | Yes      | Unique identifier for the subscription                                                                                          |
| interactionId    | UUID          | Yes      | Associated interaction ID                                                                                                       |
| webhook          | VARCHAR(2048) | Yes      | Third-party webhook endpoint URL                                                                                                |
| registeredEvents | INT           | Yes      | Bitmask representing the event types registered for this subscription. Each event type is represented by a unique bit position. |
| createdAt        | TIMESTAMP     | Yes      | Subscription creation timestamp                                                                                                 |
| updatedAt        | TIMESTAMP     | No       | Last update timestamp                                                                                                           |
| isActive         | BIT           | Yes      | Indicates whether the subscription is active                                                                                    |

#### Example:  

```json
{   
	"subscriptionId": "a1234567-e89b-12d3-a456-426614174000",
	"interactionId": "123e4567-e89b-12d3-a456-426614174000",
	"webhook": "https://customer.example.com/webhooks/voyce",
	"registeredEvents": 15, // All four events registered.
	"createdAt": "2026-12-10T19:00:00Z",
	"updatedAt": null,
	"isActive": true 
}
```

- MarttiClientOrganizationMapping

| Field           | Type      | Required | Description                                                             |
| --------------- | --------- | -------- | ----------------------------------------------------------------------- |
| marttiClientId  | TBD       | Yes      | Unique identifier of the Martti client                                  |
| organizationKey | TBD       | Yes      | Unique identifier of the organization associated with the Martti client |
| createdAt       | TIMESTAMP | Yes      | Record creation timestamp                                               |
| updatedAt       | TIMESTAMP | No       | Last update timestamp                                                   |

Example:

```json
{   
	"marttiClientId": "123e4567-e89b-12d3-a456-426614174000",
	"organizationKey": "123e4567-e89b-12d3-a456-426614174000",
	"createdAt": "2026-12-10T19:00:00Z",
	"updatedAt": "2026-12-10T19:00:00Z" 
}
```

#### 5.3.3 Schema & Relationships

**Relationship Design**

- WebhookSubscription is associated with an individual interaction through interactionId.
- Each subscription belongs to one interaction.
- Each subscription can register for multiple event types through registeredEvents.
- Inactive subscriptions are retained but excluded from event distribution.
- Update subscription to Inactive when request.completed received and send out to customer. (Auto clean process to inactive pending subscriptions that over 12 hours (Configurable))

**Relationship:**

- Interaction (1) → WebhookSubscription (1)

#### 5.3.4 Query Patterns & Indexes

| Query                                                | Index Used                   | Frequency | Notes                                                                                  |
| ---------------------------------------------------- | ---------------------------- | --------- | -------------------------------------------------------------------------------------- |
| Fetch webhook subscriptions by interactionId         | (interactionId, isActive)    | High      | Main Gateway lookup when processing incoming events                                    |
| Fetch active subscriptions for a specific event type | (interactionId, isActive)    | High      | Filters subscriptions by registeredEvents after retrieving records for the interaction |
| Fetch subscription by subscriptionId                 | Primary Key (subscriptionId) | Low       | Used for subscription management and updates                                           |
| Fetch all subscriptions by interactionId             | (interactionId)              | Medium    | Used for subscription management and troubleshooting                                   |

**Index Design Notes**

- A composite index on (interactionId, isActive) supports the primary event distribution lookup.
- registeredEvents uses ~~PostgreSQL JSONB~~ bitmask to store multiple event types in an array.
- Event type filtering can be performed using **Bitwise Operators**
- A separate GIN index on registeredEvents is not required initially because the primary lookup is driven by interactionId.

### 5.4 Event Delivery and Retry

**Martti Core → Martti Gateway**

Martti Core is responsible for publishing interaction and session events to Martti Gateway.

- Core will retry failed event deliveries up to 3 times. (Configuration)
- Retries will be triggered by transient failures, such as network errors, timeouts, or HTTP 5xx responses.
- The same eventId must be maintained across all retry attempts to support idempotent processing.
- If all retry attempts fail, the delivery failure will be logged for troubleshooting.

**Martti Gateway → Third-party Vendor (Voyce)**

**Martti Gateway** processes incoming events, matches subscriptions, and forwards subscribed events to the customer-configured webhook endpoint.

- **Martti Gateway**will retry failed event deliveries up to 3 times. (Configuration)
- Retries will be triggered by transient failures, such as network errors, timeouts, or HTTP 5xx responses.
- The same eventId must be maintained across all retry attempts to support idempotent processing.
- If all retry attempts fail, the delivery failure will be logged for troubleshooting.

#### Delivery Guarantee

Event delivery is best-effort unless otherwise specified by the integration contract. Both parties are responsible for handling transmission failures within their respective systems.  

#### Delivery Out of Sync

Each event includes a timestamp. For each interaction, we should maintain a lastActiveTime value and ignore any subsequent events whose timestamps are earlier than that value.

### 5.5 Operational Notes

#### Connection Management

- The application uses the existing PostgreSQL connection pool.
- Connection pooling should be configured based on expected API throughput and database capacity.
- Connection limits should be monitored to avoid exhausting database resources during traffic spikes.

Example considerations:

- Maximum application connections
- Database connection limit
- Query execution time
- Connection timeout behavior

#### Read / Write Split

Current design:

- PostgreSQL primary instance handles both reads and writes.
- Read replicas are not required for initial implementation.

Future consideration:

- Interaction status polling traffic may be moved to read replicas if query volume increases.
- Replica lag must be considered because interaction status is time-sensitive.

#### Data Lifecycle

WebhookSubscription

- Disabled subscriptions are retained for audit purposes.
- Deleted subscriptions may be soft-deleted based on operational requirements.

## 6. Data Migration & Backfill

- Migration Approach:  
    Use an additive implementation approach to avoid disrupting existing workflows. Introduce the new Gateway APIs, webhook subscription storage, and event processing capabilities without modifying the existing Martti interaction lifecycle. Existing integrations will continue working without changes.
- Backfill:  
    No mandatory data backfill is required. Existing interactions remain valid and continue following the current lifecycle. Webhook subscriptions will be created for new interactions through the subscription registration API.
- Dual-write / Dual-read Window:  
    Not required. Martti Core remains the single source of truth for interaction lifecycle data. Gateway receives interaction events from Martti Core and uses registered subscriptions to determine which events should be forwarded to Voyce.
- Reversibility:  
    The implementation is designed to be reversible. New APIs, subscription storage, and event publishing capabilities can be disabled independently. Existing interaction creation and management workflows can continue operating without the new webhook functionality.
- Validation:  
    Verify API integration between Voyce, Gateway, and Martti Core. Validate interaction creation, webhook subscription registration, event publishing, subscription matching, and webhook delivery. Test failure handling, retry mechanisms, and duplicate event scenarios. Monitor API errors, event delivery success rates, and system performance after deployment.

## 7. Testing Strategy

| Level              | What's Covered                                                                                                                                                                                   | Notes                                                                                                                                   |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| Unit               | Interaction creation request validation, webhook subscription validation, event payload generation, event type matching, subscription lookup, webhook delivery logic                             | Cover success paths, invalid inputs, duplicate requests, out of sequence events, missing subscriptions, and edge cases                  |
| Integration        | Voyce → Gateway interaction creation, Gateway → Martti Core interaction creation, Martti Core → Gateway event publishing, Gateway → Voyce webhook notification, subscription database operations | Validate end-to-end communication between Voyce, Gateway, Martti Core, and the subscription database                                    |
| Load / Performance | API performance validation for interaction creation, subscription registration, event publishing, and webhook notification processing                                                            | Use tools such as k6 or JMeter to validate expected TPS and latency targets                                                             |
| Failure Injection  | Martti Core unavailable, Gateway unavailable, database errors, event publishing failures, webhook endpoint unavailable, webhook timeout scenarios                                                | Verify retry behavior, error handling, duplicate event protection, out of sequence events, and recovery behavior                        |
| Security           | Authentication/authorization validation, API input validation, webhook URL validation, subscription access control, webhook authentication/signature validation                                  | Ensure unauthorized clients cannot create interactions, register subscriptions, access subscription data, or receive interaction events |


- **Test Data / PII:**
- Use synthetic test data generated specifically for QA environments.
- Do not copy production customer data or personally identifiable information (PII).
- Use anonymized interaction identifiers and mock webhook endpoints for integration testing.
- Maintain reusable test scenarios covering:
    - Successful interaction creation through Gateway.
    - Failed interaction creation due to Martti Core errors.
    - Successful webhook subscription registration.
    - Invalid webhook URL or unsupported event type.
    - Interaction status change and event publishing.
    - Successful webhook notification delivery.
    - Webhook delivery failure and retry handling.
    - No matching subscription for an incoming event.
    - Duplicate event delivery, out of sequence event
    - Voyce webhook endpoint unavailable or timeout.

## 8. Security & Threat Modeling

### 8.1 Data Classification & Exposure

- **Data Classification:** Processes internal operational data and limited PII (customer name, notes, client user information).
- **Data at Rest:** Stored in PostgreSQL with standard database encryption and access controls.
- **Data in Transit:** All external communication uses HTTPS/TLS, including API calls and webhook callbacks.

### 8.2 Authentication & Authorization

- **Authentication:** External systems authenticate using the api-key header; webhook events use signature validation.
- **Authorization:** Validate api-key ownership at the service/data layer to ensure clients can only access their own interactions.
- **Least Privilege:** Services and database users have only the minimum required permissions.

### 8.3 Business Logic & State Validation

- **State Machine Integrity:** Interaction status transitions are controlled by the Interaction Service. Invalid status changes are rejected.
- **Rate Limiting & Abuse:** APIs enforce throttling per api-key to prevent excessive requests and abuse.

### 8.4 Input & Dependency Safety

- **Input Validation:** Validate all API inputs, including interaction creation requests, interaction IDs, webhook URLs, subscribed event types, and incoming interaction events using appropriate allow-list validation.
- **Output Encoding:** API responses and webhook notifications use JSON format. Consuming applications must properly encode user-provided content before rendering.
- **Downstream Failures:** Failures between Gateway and Martti Core, as well as webhook delivery failures to Voyce, are handled with appropriate retries, controlled error responses, and safe fallback behavior.
- **Secrets Management:** API credentials, authentication tokens, and webhook secrets are stored securely and never committed to source code.
- **Supply Chain:** New dependencies require security review and vulnerability scanning.

### 8.5 Audit & Non-Repudiation

- **Logging:** Log authentication failures, authorization failures, interaction state changes, and webhook delivery status.
- **Log Safety:** Do not log sensitive data such as tokens, PINs, secrets, or unnecessary PII.

---

## 9. Privacy, Retention & Deletion

- **Retention Period:** Interaction data follows existing Martti retention policies. Webhook subscription data is retained while active and removed after cancellation or expiration. Interaction event data follows existing event retention policies.
- **Deletion / Right-to-be-Forgotten:** Applicable PII is removed from primary storage based on approved deletion processes. Webhook subscriptions and associated interaction data follow applicable deletion requirements. Logs and backups follow existing retention policies.
- **Downstream Propagation:** Data is shared only with required Martti services and registered webhook consumers. Gateway forwards interaction events only to authorized, registered webhook endpoints. Downstream systems must follow agreed data handling requirements.
- **Data Residency:** Data remains within approved Martti infrastructure regions and follows existing residency requirements.

---

## 10. Operational Readiness

### Monitoring & Alerting

| Metric                       | Threshold                          | Severity | Alert Channel     |
| ---------------------------- | ---------------------------------- | -------- | ----------------- |
| API Error Rate               | > 5% for 5 minutes                 | P1       | PagerDuty / Slack |
| API Latency                  | p99 > 500ms for 5 minutes          | P1       | Slack             |
| Interaction Creation Failure | > 1% failed requests               | P1       | PagerDuty         |
| Webhook Delivery Failure     | > 5% failed deliveries             | P2       | Slack             |
| Database Errors              | Connection/query failures detected | P1       | PagerDuty         |

**Runbooks:** Document troubleshooting steps for API failures, interaction creation failures, webhook delivery issues, and dependency failures.

### Rollout Plan

- **Phase 1: Internal Testing**
    - Deploy to QA environment.
    - Validate API flows, interaction lifecycle, and webhook subscription.
- **Phase 2: Limited Release**
    - Enable for selected api-key integrations.
    - Monitor API performance and error rates.
- **Phase 3: General Availability**
    - Enable for all supported integrations.
- **Rollback Strategy**
    - Disable new API capabilities through configuration/feature flags if available.
    - Roll back application deployment if critical issues occur.
    - Keep database changes backward compatible to allow rollback without data loss.

### Cost Analysis

| Cost Type           | Amount | Notes                                                                                                                                                               |
| ------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One-time / Dev      | TBD    | Engineering effort for API development, database changes, testing, and deployment                                                                                   |
| Recurring (Monthly) | TBD    | Existing infrastructure cost impact is expected to be minimal. Additional cost may come from increased API traffic, database storage, and webhook processing volume |

### Disaster Recovery

| Item                               | Value                                                                                                                                               |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **RTO (Recovery Time Objective)**  | 4 hours                                                                                                                                             |
| **RPO (Recovery Point Objective)** | 1 hour                                                                                                                                              |
| **Backup Strategy**                | Use existing PostgreSQL backup strategy, including automated backups and retention policies                                                         |
| **Restore Procedure**              | Follow existing database restore runbook; restore procedures should be tested periodically                                                          |
| **Total Datastore Loss**           | Restore database from the latest backup and replay available recovery logs. Validate application connectivity and resume API traffic after recovery |

## 11. Implementation Plan (Jira)  

| Priority | Ticket                                                          | Title / Description                                                            | Estimate | Notes                                                                                                                                                                                                                                            | Open |
| -------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------ | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---- |
| P0       | [IE-2402](https://cloudbreak.atlassian.net/browse/IE-2402)      | Gateway: Create Webhook Subscription Database Schema                           | 3pts     | Create the WebhookSubscription table in the existing Outsource PostgreSQL database to persist webhook subscription registrations for interaction lifecycle events.                                                                               |      |
| P0       | [IE-2403](https://cloudbreak.atlassian.net/browse/IE-2403)      | Gateway: Create Martti Client Organization Mapping Table                       | 3pts     | Create a database table to maintain the mapping between a Martti client (marttiClientId) and its corresponding OrganizationKey.                                                                                                                  |      |
| P0       | [IE-2379](https://cloudbreak.atlassian.net/browse/IE-2379)      | **Gateway: Implement Interaction Creation API**                                | 5 pts    | Receive interaction creation requests from Voyce and forward them to Martti Core. Return the created Interaction ID.                                                                                                                             |      |
| P0       | [IE-2380](https://cloudbreak.atlassian.net/browse/IE-2380)      | **Gateway: Implement Interaction Creation Integration**                        | 5 pts    | Expose an API for Gateway to create interactions using existing Martti business logic and routing workflows.                                                                                                                                     |      |
| P0       | [IE-2381](https://cloudbreak.atlassian.net/browse/IE-2381)      | **Gateway: Implement Option APIs**                                             | 5 pts    | Expose an API for customer to query language list and gender option                                                                                                                                                                              |      |
| P0       | [IE-2382](https://cloudbreak.atlassian.net/browse/IE-2382)      | **Gateway: Implement Webhook Subscription API**                                | 5 pts    | Allow Voyce to register subscriptions with Interaction ID, webhook URL, and subscribed event types.                                                                                                                                              |      |
| P0       | [IE-2384](https://cloudbreak.atlassian.net/browse/IE-2384)      | **Gateway: Implement Interaction Event Receiver**                              | 5 pts    | Implement an internal API endpoint to receive and validate interaction events from Martti Core.                                                                                                                                                  |      |
| P0       | [AE-1846](https://cloudbreak.atlassian.net/jira/browse/AE-1846) | **MVCC: Disable EndSession Button for AnyMeeting Sessions**                    | TBD      | Detect mediaServer = "ANYMEETING" and disable the EndSession button while keeping Disconnect enabled.                                                                                                                                            | No   |
| P0       | [AE-1847](https://cloudbreak.atlassian.net/jira/browse/AE-1847) | **Martti Core: Implement AnyMeeting Room Closure and Conference End Handling** | TBD      | 1. Update the task.close API to call the Signaling API's Room Close API instead of directly closing the AnyMeeting interaction.<br>    <br>2. Ensure the interaction is closed when Core receives a Conference End event from the Signaling API. |      |
| P0       | [IE-2444](https://cloudbreak.atlassian.net/jira/browse/IE-2444) | **Cloudbreak Signaling: Implement AnyMeeting Room Close Handling**             | TBD      | Implement the Room Close API to detect mediaServer = "ANYMEETING" and send a Conference End signal to Martti Core.                                                                                                                               |      |
| P0       | [IE-2385](https://cloudbreak.atlassian.net/browse/IE-2385)      | **Martti Core: Implement Interaction Event Publishing**                        | 8 pts    | Generate and publish interaction lifecycle events to Gateway, including status changes and agent-related events.                                                                                                                                 |      |
| P0       | [IE-2386](https://cloudbreak.atlassian.net/browse/IE-2386)      | **Gateway: Implement Webhook Notification Processing**                         | 8 pts    | Look up registered subscriptions, match event types, and forward matching events to Voyce webhook endpoints.                                                                                                                                     |      |
| P1       | [IE-2391](https://cloudbreak.atlassian.net/browse/IE-2391)      | **Martti Core: Implement Event Delivery Retry**                                | 3 pts    | Handle failed event delivery from Martti Core to Gateway.                                                                                                                                                                                        |      |

# Voyce Tasks

| Priority | Ticket                                                     | Title / Description                                    | Estimate | Notes                                                                                                             | Open |
| -------- | ---------------------------------------------------------- | ------------------------------------------------------ | -------- | ----------------------------------------------------------------------------------------------------------------- | ---- |
| P0       | [IE-2387](https://cloudbreak.atlassian.net/browse/IE-2387) | **Voyce: Implement Interaction Creation Integration**  | 5 pts    | Integrate with Gateway to create interactions and process the returned Interaction ID.                            |      |
| P0       | [IE-2388](https://cloudbreak.atlassian.net/browse/IE-2388) | **Voyce: Implement Webhook Subscription Registration** | 3 pts    | Register webhook subscriptions after successful interaction creation.                                             |      |
| P0       | [IE-2389](https://cloudbreak.atlassian.net/browse/IE-2389) | **Voyce: Implement Webhook Receiver**                  | 5 pts    | Expose a webhook endpoint to receive and process interaction events from Gateway.                                 |      |
| P1       | [IE-2393](https://cloudbreak.atlassian.net/browse/IE-2393) | **Integration: Error Handling and Regression Testing** | 5 pts    | Validate timeout, failure, event out of sequence, duplicate event, and existing interaction workflow scenarios.   |      |
| P1       | [IE-2369](https://cloudbreak.atlassian.net/browse/IE-2369) | **Integration: End-to-End Testing**                    | 8 pts    | Validate interaction creation, subscription registration, event publishing, event matching, and webhook delivery. |      |

## 12. Success Metrics

For this project, success metrics should focus on **integration adoption, event delivery reliability, interaction lifecycle visibility, and operational efficiency** rather than only technical implementation.

| Metric                                  | Baseline                                                                            | Target                                                                                                           | Measured By / When                                         |
| --------------------------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| External integration adoption           | Existing interaction creation capabilities without standardized event notifications | Support interaction creation and real-time event notifications through standardized Gateway APIs                 | API usage dashboard, 30 days post-GA                       |
| Integration onboarding effort           | Custom development required for each external integration                           | Reduce partner-specific development by providing standardized interaction creation and webhook subscription APIs | Partner onboarding feedback, post-release review           |
| Interaction creation success rate       | Current interaction creation success rate                                           | >99% successful interaction creation requests, excluding invalid client requests                                 | API monitoring dashboard, monthly review                   |
| Interaction event delivery success rate | New capability                                                                      | >99% successful event delivery to Gateway                                                                        | Event delivery monitoring dashboard, monthly review        |
| Webhook notification success rate       | New capability                                                                      | >99% successful webhook delivery after configured retry attempts                                                 | Webhook delivery dashboard, monthly review                 |
| Interaction lifecycle visibility        | Limited external visibility into Martti interaction status and lifecycle events     | 100% of supported interaction lifecycle events made available to subscribed integrations                         | Event publishing and subscription metrics, 30 days post-GA |
| Webhook subscription adoption           | New capability                                                                      | 100% of supported Voyce-created interactions have the required webhook subscriptions registered                  | Subscription database and API analytics, 30 days post-GA   |
| Event notification latency              | New capability                                                                      | 95% of interaction events delivered to Voyce within 5 seconds of being generated by Martti Core                  | Event timestamp monitoring, monthly review                 |
| Integration reliability                 | Existing point-to-point integration dependencies                                    | No critical interaction lifecycle failures caused by the new integration architecture                            | Production incident tracking, monthly review               |
| API adoption                            | Existing interaction integration consumers                                          | All new supported integrations use the standardized Gateway API and webhook architecture                         | API analytics dashboard, quarterly review                  |

**Measurement Notes:**
- Baselines for newly introduced capabilities will be established during the initial production rollout.
- Success rates should exclude invalid requests and other failures outside the platform's control, where appropriate.
- Webhook delivery success should be measured after the configured retry policy, rather than only on the initial delivery attempt.
- Event notification latency should measure the time between event generation in Martti Core and successful receipt by Voyce.
- Metrics should be reviewed 30 days after General Availability (GA), followed by regular monthly reviews.
