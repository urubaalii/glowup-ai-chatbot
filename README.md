# GlowUp AI | Intelligent Skincare & Makeup Assistant

## Project Overview

GlowUp AI is a conversational artificial intelligence system
designed to provide personalized skincare and makeup guidance
through natural language interactions.

Developed as a final project for Artificial Intelligence I
at New York Institute of Technology, the project explores
the application of artificial intelligence, natural language
processing, intent recognition, and conversational system
design to real-world consumer decision-making.

The proposed chatbot helps users evaluate product compatibility,
identify potential ingredient conflicts, understand product
performance, and develop personalized skincare routines.

## Problem Statement

Consumers often rely on social media, product reviews,
and trial and error when selecting skincare and makeup products.

This can result in:

- Incompatible product combinations
- Product pilling and separation
- Foundation oxidation
- Skin irritation
- Ineffective skincare routines
- Unnecessary product purchases

GlowUp AI proposes an intelligent conversational solution
that simplifies these decisions through personalized,
context-aware recommendations.

## Technologies & Technical Concepts

The proposed system incorporates:

- Artificial Intelligence (AI)
- Natural Language Processing (NLP)
- Machine Learning
- Intent Classification
- Entity Extraction
- Conversational AI
- Decision Tree Modeling
- Context-Aware Recommendations
- Database Management
- HTML, CSS, and JavaScript
- Flutter or React Native

## Project Objectives

- Design an intelligent conversational AI assistant.
- Identify and classify user intentions.
- Extract relevant information from natural language inputs.
- Develop structured conversation pathways.
- Design personalized recommendation mechanisms.
- Implement fallback strategies within the conversation design.
- Define system development, training, and testing strategies.
- Explore the business applications of artificial intelligence.

## Target Users

Three user personas were developed to identify different
user needs, concerns, and interaction patterns.

| Persona | Primary Needs |
|---------|---------------|
| Beginner Beauty User | Product education and basic routine guidance |
| Skincare-Conscious Shopper | Compatibility checks and ingredient insights |
| Routine Optimizer | Advanced recommendations and routine optimization |

These personas informed the development of the chatbot's
use cases, conversation pathways, and response strategies.

## Core Use Cases

### Product Compatibility

Evaluates whether skincare and makeup products can be
combined or layered together.

### Skin Type Matching

Provides recommendations based on individual skin types,
including oily, dry, combination, and sensitive skin.

### Ingredient Conflict Detection

Identifies potential concerns associated with combining
specific ingredients or product formulations.

### Routine Building

Provides structured guidance for developing and
optimizing skincare and makeup routines.

### Problem Troubleshooting

Identifies possible causes of product pilling,
makeup separation, irritation, and other concerns.

### Product Performance Analysis

Provides insights into product finish, oxidation,
longevity, and expected performance.

## Conversational AI Architecture

The proposed chatbot uses a structured, multi-path
conversation flow to process user requests and
determine appropriate responses.

The system is designed to follow these steps:

1. Receive natural language input.
2. Identify the user's intent.
3. Extract relevant entities.
4. Determine the appropriate conversation pathway.
5. Request clarification when information is missing.
6. Retrieve or generate a personalized response.
7. Deliver recommendations and follow-up guidance.

## Intent Classification & Entity Extraction

Intent classification identifies the primary objective
behind a user's message.

Entity extraction identifies specific information
required to generate a relevant response.

| Intent | Relevant Entities |
|--------|-------------------|
| Product Compatibility | Product names, formulations |
| Skin Type Recommendation | Skin type, product name |
| Routine Building | Skin concerns, ingredients |
| Problem Diagnosis | Pilling, irritation, oxidation |
| Product Performance | Product name, finish, formulation |

### Example Intent Mapping

User Input:

"Can I use this moisturizer with this sunscreen for oily skin?"

Identified Intent:

Product Compatibility Inquiry

Extracted Entities:

- Moisturizer
- Sunscreen
- Oily skin

This approach allows the proposed system to interpret
user requests and generate more personalized responses.

## Conversation Flow & Decision Logic

The chatbot's conversation architecture includes three
primary interaction pathways:

- Product Compatibility Flow
- Skin Type Recommendation Flow
- Problem Diagnosis Flow

Each pathway incorporates conditional decision points
that determine whether sufficient information is available
to generate a response.

The system is designed to request additional information
when necessary rather than immediately generating
an incomplete recommendation.

## Wait States

Wait states are incorporated into the conversation design
when additional user input is required.

For example:

1. A user requests a product recommendation.
2. The chatbot determines that the user's skin type is missing.
3. The chatbot requests clarification and enters a wait state.
4. The user provides the missing information.
5. The conversation resumes with a personalized response.

This approach supports more accurate and context-aware
conversational interactions.

## Graceful Error Handling

The proposed system incorporates fallback intent mechanisms
to handle unclear, incomplete, or unsupported user requests.

The error-handling strategy includes:

- Requesting clarification for ambiguous inputs.
- Identifying missing information.
- Redirecting unsupported requests.
- Maintaining conversational context.
- Avoiding unsupported recommendations.

These mechanisms are intended to improve system reliability
and reduce inaccurate or irrelevant responses.

## Proposed Technical Architecture

### Frontend

A conversational interface accessible through:

- Mobile application
- Web-based chatbot

Proposed frontend technologies include HTML, CSS,
JavaScript, Flutter, or React Native.

### Backend

A centralized server-side system responsible for:

- Processing user requests
- Connecting to AI models
- Managing conversational interactions
- Retrieving relevant product information
- Supporting personalized responses

### Database

A structured database designed to store:

- Product information
- Ingredient properties
- Product compatibility information
- User interaction history

### AI & NLP Components

Natural language processing and machine learning models
would support intent recognition, entity extraction,
and context-aware response generation.

## Development & Training Strategy

The proposed development process follows an iterative approach.

The initial minimum viable product (MVP) would focus on:

- Product compatibility checks
- Skin type recommendations
- Basic conversational interactions

Additional features would be introduced in later
development iterations.

The proposed training strategy includes:

- Structured skincare and makeup datasets
- Ingredient interaction information
- Common user queries and scenarios
- Continuous product database updates
- Intent recognition refinement
- User feedback integration

## Testing Strategy

### Initial Testing

- Evaluate intent recognition accuracy.
- Validate responses against predefined scenarios.
- Identify gaps in conversation pathways.
- Review sample dialogues.

### Ongoing Testing

- Monitor inaccurate or unclear responses.
- Identify previously unsupported user queries.
- Evaluate edge cases.
- Refine conversational logic.
- Monitor response time and user satisfaction.

## Screenshots & Project Documentation

### 1. Project Cover

Introduction and branding for the GlowUp AI
artificial intelligence project.

[View Project Cover](screenshots/project-cover.pdf)

### 2. User Personas

Documentation of three target user groups, including
their needs, concerns, and interaction preferences.

[View User Personas](screenshots/user-personas.pdf)

### 3. Core Use Cases

Six primary interaction scenarios defining the
proposed chatbot's functionality.

[View Use Cases](screenshots/use-cases.pdf)

### 4. Sample Dialogues

Illustrative conversations demonstrating product
compatibility analysis, skin type matching,
routine building, and troubleshooting.

[View Sample Dialogues](screenshots/sample-dialogues.pdf)

### 5. Conversation Flowchart

Decision tree illustrating intent detection,
conditional logic, conversation routing,
fallback mechanisms, and response generation.

[View Conversation Flowchart](screenshots/conversation-flow.pdf)

### 6. Wait State Mechanism

Documentation demonstrating how the chatbot
requests missing information before continuing
a conversation.

[View Wait State Example](screenshots/wait-state.pdf)

### 7. Intents & Entities

Examples of natural language intent classification
and entity extraction used to support personalized
responses.

[View Intents & Entities](screenshots/intents-entities.pdf)

### 8. Graceful Error Handling

Fallback strategies for managing ambiguous,
incomplete, and unsupported user inputs.

[View Error Handling](screenshots/error-handling.pdf)

### 9. Technical System Design

Proposed technologies and system components
supporting the conversational AI architecture.

[View Technical Design](screenshots/technical-design.pdf)

### 10. Testing Strategy

Proposed initial and incremental testing methods
for evaluating chatbot accuracy, reliability,
and conversational performance.

[View Testing Strategy](screenshots/testing-strategy.pdf)

### 11. Operational Workflow

Proposed operational process illustrating how
user input is processed, classified, and converted
into a personalized response.

[View Operational Workflow](screenshots/operational-workflow.pdf)

## Business Applications

GlowUp AI proposes a freemium business model
that combines accessible basic features with
advanced premium functionality.

Potential business opportunities include:

- Premium personalized recommendations
- Advanced ingredient analysis
- Beauty brand partnerships
- E-commerce integration
- Subscription-based services
- Affiliate product recommendations

## Key Findings

- Natural language processing enables more flexible
  interactions than purely rule-based chatbots.
- Intent classification and entity extraction are
  important components of conversational AI.
- Structured decision logic supports consistent
  conversation management.
- Fallback mechanisms help address incomplete
  and ambiguous user inputs.
- User personas and use cases support user-centered
  AI system design.
- Continuous testing and feedback are essential
  for improving AI system reliability.

## Lessons Learned

This project strengthened my understanding of artificial
intelligence, natural language processing, conversational
system architecture, and intelligent decision-making.

It demonstrated how AI concepts can be applied to
real-world consumer challenges through structured
conversation design, personalized recommendations,
and user-centered development.

The project also highlighted the importance of
system reliability, error handling, data quality,
and continuous evaluation when designing
intelligent applications.

## Future Improvements

### System Development

- Develop a functional chatbot prototype.
- Integrate a natural language processing model.
- Establish a verified product and ingredient database.
- Implement mobile and web interfaces.
- Evaluate recommendation accuracy using test datasets.

### AI Security & Privacy

- Implement secure user authentication.
- Protect personal information and conversation history.
- Apply data minimization and encryption.
- Evaluate prompt injection and input manipulation risks.
- Introduce secure API access and rate limiting.
- Monitor potentially harmful or inaccurate AI responses.
- Establish responsible AI and data governance practices.

## Skills Demonstrated

- Artificial Intelligence
- Natural Language Processing
- Conversational AI Design
- Intent Classification
- Entity Extraction
- Decision Tree Modeling
- System Architecture Design
- Requirements Analysis
- User-Centered Design
- Error Handling Strategies
- Software Testing Planning
- Technical Research
- Technical Documentation

## Research & References

- IBM - Natural Language Processing
  https://www.ibm.com/topics/natural-language-processing

- Microsoft - Azure AI Services
  https://learn.microsoft.com/en-us/azure/ai-services/

- Rasa - Conversational AI Documentation
  https://rasa.com/docs/

- Amazon Web Services - Conversational AI
  https://aws.amazon.com/what-is/conversational-ai/

- American Academy of Dermatology
  https://www.aad.org

- Paula's Choice - Ingredient Information
  https://www.paulaschoice.com

## AI-Assisted Research & Documentation

ChatGPT and Claude were used to assist with research,
document organization, persona development, conversation
flow logic, feature brainstorming, and error-handling concepts,
as documented in the original academic report.

## Disclaimer

GlowUp AI was developed as an academic artificial
intelligence system design project.

The repository documents the proposed system architecture,
conversation design, use cases, and development strategies.

It does not represent a fully implemented or deployed
AI application. Proposed features and future security
enhancements have not been implemented or validated.

Sample skincare recommendations are illustrative and
are not intended to replace professional medical advice.
