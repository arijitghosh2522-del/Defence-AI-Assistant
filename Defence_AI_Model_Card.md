
# DEFENCE AI ASSISTANT
## MODEL CARD

### 1. Model Name
Google FLAN-T5-Small

### 2. Project Description
Defence AI Assistant is an AI-based project designed
to search defence acronyms and retrieve information
from public Ministry of Defence documents.

### 3. Model Developer
Google

### 4. Intended Use
- Defence acronym expansion.
- Public defence document search.
- Defence report summarization.
- Basic question answering from report text.

### 5. Dataset Information
- Acronym dataset: 39 records.
- Source: Public defence documents.
- PDF: Ministry of Defence Annual Report 2024-25.
- PDF pages: 282.

### 6. Evaluation
- Acronym lookup consistency: 39/39 passed.
- Unknown acronym tests: 3/3 correctly rejected.
- Duplicate records: 0.
- Missing dataset values: 0.

Note: These results measure lookup consistency,
not factual accuracy of all answers.

### 7. Limitations
- AI-generated answers may be inaccurate.
- PDF retrieval may return unrelated sections.
- Acronym coverage is limited to the available dataset.
- Important information should be verified using
  the original official source.

### 8. Responsible Use
This project is an educational assistant.
It is not intended for operational military decisions
or classified defence information.
