# Selected projects | Mohammad Saud

Four projects spanning applied AI, digital health, business process automation and analytics.

Web page: https://mohammadsaud.com/projects/

## 01 AskVAS & Soil PDF Extractor (AI engineering, 2026)

Find the answer and trace it back to the source.

Built two distinct AI tools for CeRDI. Soil PDF Extractor turns technical PDFs into searchable research evidence. AskVAS is a public-source question-answering prototype that validates citation references and can ask for clarification or abstain.

- Role: Digital Systems Support Officer and developer, CeRDI
- Status: Soil PDF Extractor implemented for local research use and review. AskVAS is a proof of concept with implemented response handling.
- 43 FastAPI routes (Soil PDF Extractor, including application and utility routes)
- 17 RAG evaluation scenarios (6 retrieval, 7 generation, 4 conversation)
- Technology: Python, FastAPI, Docling, OCR, PostgreSQL, pgvector, Ollama, TypeScript, Google GenAI SDK, Zod

Soil PDF Extractor runs from PDF ingestion to retrieval-augmented generation. Docling and OCR extract text and tables while keeping page references and provenance; PostgreSQL combines full-text search with pgvector similarity; a local Ollama model answers from retrieved evidence; and table review keeps extracted values beside corrections. AskVAS validates citation IDs against the sources given to the model, requires evidence for an answer, and handles clarification, abstention and retry.

Link: [Visualising Australasia's Soils at CeRDI](https://www.cerdi.edu.au/VisualisingAustralasiasSoils)

## 02 KidneyMate (digital health, 2025–present)

Daily self-management for people with chronic kidney disease, with a clear path to share information with clinicians.

- Role: Founder, Product Owner and technical product lead
- Status: Flutter team prototype implemented. The next patient and clinician platform is in product development and planning.
- 46 functional requirements, 25 patient screen specifications and 7 patient journeys for the next platform

The venture is in development; product details are on the web page and the KidneyMate website. No users, clinical outcomes or revenue are claimed.

Links: [KidneyMate website](https://kidneymate.com.au/) · [KidneyMate on LinkedIn](https://au.linkedin.com/company/kidneymate)

## 03 KidneyMate HR: Enterprise Workforce Automation (2026)

From recorded hours to an invoice that can be checked.

Built a Next.js and Supabase platform that connects contractor onboarding, attendance, document generation and invoicing across admin and staff portals.

- Role: Product owner and full-stack developer
- Status: Web application implemented.
- 36 merge fields in generated documents
- Technology: Next.js, React, TypeScript, Supabase, PostgreSQL, row-level security

Server-side role checks and row-level security govern access. The platform supports proportional monthly, fixed monthly and hourly fees; effective dates preserve the applicable terms; submitted invoice snapshots keep the original figures if terms change; and submission checks guard against duplicates.

Link: [KidneyMate HR public repository](https://github.com/KidneyMate-AU/HR-System)

## 04 RetailSenseAI: Retail Analytics & Decision Support (2025)

Use local demand signals to plan stock and promotions.

A three-person academic business intelligence study on retail decisions in Ballarat. We used Python, Tableau and SAS Studio to analyse simulated sales alongside contextual variables and turn the results into suburb-level recommendations.

- Role: Analysis team member and presenter, Federation University Australia
- Status: Completed academic decision-support study using simulated retail data.
- 4 data domains: sales, weather, local events and demographics
- Methods: regression, correlation, t-tests

The conclusions apply to the simulated dataset only.

## Contact

Email msaud1959@gmail.com · [LinkedIn](https://www.linkedin.com/in/mohammadsaud/) · [GitHub](https://github.com/msaud1959)
