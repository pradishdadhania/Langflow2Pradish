PREGNACARE AI
An Intelligent Pregnancy Nutrition & Maternal Wellness Assistant

PROJECT SUMMARY
PregnaCare AI is an academic proof of concept for an AI-powered educational assistant focused on pregnancy nutrition. It uses Langflow with IBM watsonx.ai and IBM Granite.

PROBLEM
Pregnant women may find it difficult to turn general nutrition information into practical everyday food choices. Information may be scattered, and meal choices depend on pregnancy stage, food preferences, allergies, regional cuisine, and individual health context.

OBJECTIVES
- Explain important pregnancy nutrition topics.
- Provide conversational nutrition education.
- Explore culturally familiar meal ideas.
- Support food logging and estimated nutrient summaries.
- Offer pregnancy-stage-aware educational information.
- Encourage professional consultation for individual medical decisions.

CURRENTLY DEMONSTRATED
The screenshots show a basic Langflow workflow:
Chat Input -> IBM watsonx.ai component -> Chat Output.
Selected model shown: ibm/granite-4-h-small.
The screenshots also show an IBM watsonx project workspace and an associated watsonx.ai Runtime service.

IMPLEMENTATION STATUS
The current demonstrated implementation is a connected single-model conversational workflow. RAG, nutrition knowledge retrieval, specialist agents, pregnancy tracking, meal logging, and dashboard features are planned extensions. Do not describe these as completed until implemented and tested.

PROPOSED AGENTS
1. Nutrition Knowledge Agent
2. Diet Recommendation Agent
3. Food Log Agent
4. Food Safety Agent
5. Pregnancy Tracker Agent

TECHNOLOGY
- Langflow: workflow design and orchestration
- IBM watsonx.ai: foundation-model access
- IBM Granite: language understanding and response generation
- IBM Cloud: cloud project and AI service environment
- RAG and vector database: planned nutrition knowledge retrieval
- Python / Streamlit: planned application and dashboard

RESPONSIBLE AI
- Use reviewed and traceable nutrition references.
- Distinguish retrieved facts, estimates, and AI-generated explanations.
- Do not diagnose, prescribe, or recommend changing medicines or supplement doses.
- Refer medical concerns to qualified healthcare professionals.
- Collect only necessary personal information.
- Never upload API keys, passwords, tokens, or private health records to GitHub.
- Use environment variables or a secrets manager for credentials.

DEVELOPMENT ROADMAP
1. Test and document the existing Langflow + Granite workflow.
2. Prepare a reviewed pregnancy-nutrition knowledge base.
3. Implement RAG and source display.
4. Add pregnancy profile and trimester calculation.
5. Build and test specialist agent workflows.
6. Add meal logging and nutrient estimation.
7. Build and evaluate a dashboard.
8. Explore Gujarati and Hindi support.

TEAM DETAILS TO COMPLETE
Project title: PregnaCare AI
Domain: Healthcare
Team members: Pradish Dadhania
Institution / Department: SVIT Vasad -IT 
Faculty mentor: Dr Hiren Modha

DISCLAIMER
PregnaCare AI is an academic nutrition-education prototype, not a medical device or substitute for antenatal care. AI responses may be incomplete or incorrect. Clinical content must be reviewed by qualified healthcare professionals before real-world use.
