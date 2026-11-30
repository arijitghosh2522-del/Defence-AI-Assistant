# Defence AI Assistant

## Project Overview
Defence AI Assistant is an educational AI-based project designed to help users search defence acronyms and explore information from public Ministry of Defence documents.

## Key Features
1. **Defence Acronym Search** – Search defence acronyms and view their full forms, categories and source details.
2. **DRDO Mission Information** – Display important DRDO mission activities.
3. **PDF Search** – Retrieve relevant information from the Ministry of Defence Annual Report 2024–25.
4. **PDF Summarization** – Generate summaries of extracted PDF content.

## Technologies Used
- Python
- Google Colab
- Pandas
- Scikit-learn (TF-IDF)
- Hugging Face Transformers
- Google FLAN-T5-Small
- PyPDF

## Dataset and Testing
- Defence acronym dataset containing 39 records.
- Test dataset containing 100 test cases.
- 100 out of 100 prepared test cases passed.
- Unknown acronym handling was also tested.

**Note:** The test results measure lookup consistency against the prepared dataset. They do not establish independent factual accuracy.

## AI Model
Google FLAN-T5-Small is used as a pretrained model. It has not been fine-tuned for this project.

## Limitations
- The acronym database has limited coverage.
- Retrieved PDF passages may not always be relevant.
- AI-generated answers and summaries may contain errors.
- Information should be verified against official sources.
- This project is for educational purposes and is not intended for operational defence decisions.

## Project Documentation
- Model Card
- Project Report
- Test Report
- 100-Test Evaluation

## Disclaimer
This project uses publicly available information and is developed for educational and research purposes only.

## Offline Model

The project uses Google FLAN-T5-Small.

- Model: google/flan-t5-small
- Model type: Pretrained Small Language Model
- Local model folder: flan-t5-small-local
- Offline loading tested using local_files_only=True.
- The model is saved locally and can be loaded without downloading it again.

Note: The model may generate inaccurate information. Verify all generated summaries against official sources.
