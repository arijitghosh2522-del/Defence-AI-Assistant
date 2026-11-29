
# DEFENCE AI ASSISTANT
## PROJECT REPORT

### 1. Introduction
Defence AI Assistant is an educational AI project
designed to help users search defence-related
acronyms and retrieve information from public
Ministry of Defence documents.

### 2. Objectives
1. Search and expand defence acronyms.
2. Display acronym categories and source details.
3. Retrieve relevant information from defence PDFs.
4. Generate summaries of public defence reports.

### 3. Technologies Used
- Python
- Google Colab
- Pandas
- Scikit-learn (TF-IDF)
- Hugging Face Transformers
- Google FLAN-T5-Small
- PyPDF

### 4. Dataset and Source Documents
The acronym dataset contains 39 records and six
columns: acronym, full form, category,
source document, source URL and verification status.

The project also uses the Ministry of Defence
Annual Report 2024-25, containing 282 pages.

A separate 100-item test dataset was prepared.

### 5. Implementation
The project includes:
- Acronym search using a CSV dataset.
- Display of full forms and source information.
- DRDO mission information display.
- PDF text extraction.
- TF-IDF-based retrieval of relevant PDF sections.
- FLAN-T5-Small for text summarization and
  experimental question answering.

The model uses pretrained weights and has not
been fine-tuned on defence data.

### 6. Testing and Results
Dataset records: 39
Duplicate acronyms: 0
Missing values: 0

Known acronym lookup checks: 39
Passed: 39
Failed: 0

Unknown acronym rejection checks: 3
Passed: 3
Failed: 0

Lookup consistency: 100%

These checks measure lookup consistency on the
existing dataset. They do not establish independent
factual accuracy.

PDF retrieval was demonstrated. However, the
experimental question-answering system sometimes
generated irrelevant answers and requires improvement.

### 7. Limitations
- The acronym dataset has limited coverage.
- Retrieved PDF passages may not always be relevant.
- Generated answers may contain errors.
- Official sources should be checked for verification.
- The system is not suitable for operational
  military decisions or classified information.

### 8. Conclusion
The Defence AI Assistant demonstrates basic
AI-based acronym search, PDF retrieval and
document summarization. It provides a foundation
for future improvements, including a larger verified
dataset, better document retrieval and more reliable
question answering.

### 9. Future Scope
- Expand the defence acronym dataset.
- Improve PDF search and question answering.
- Evaluate the system using independent test data.
- Develop a user-friendly interface.
