# BERT_based_Radiopharmacy_qa_bot

![Python](https://img.shields.io/badge/Python-3.x-blue)
![NLP](https://img.shields.io/badge/NLP-Question%20Answering-green)
![Transformers](https://img.shields.io/badge/Model-BERT-yellow)
![HuggingFace](https://img.shields.io/badge/Library-HuggingFace-orange)
![PyTorch](https://img.shields.io/badge/Framework-PyTorch-red)
![Domain](https://img.shields.io/badge/Domain-Radiopharmaceuticals-purple)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

Transformer-based QA system using BERT to extract answers from domain-specific radiopharmaceutical context.

## Overview

This project implements a domain-specific Question Answering (QA) system using a BERT model fine-tuned on SQuAD.
The system is designed to answer questions related to radiopharmaceutical quality assurance, GMP compliance, and regulatory requirements.

Instead of a generic chatbot, this project focuses on extracting precise answers from a curated regulatory context, simulating how AI can support QA and compliance workflows in healthcare.

## Objectives
- Apply transformer-based QA models to a specialized domain
- Understand how BERT performs extractive question answering
- Implement both interactive and non-interactive QA workflows
- Visualize model behavior using token-level logits
- Bridge NLP techniques with real-world regulatory applications

## Project Structure

radiopharma-qa-bert-assistant/
│ 
├── README.md 
├── requirements.txt 
└── radiopharma_qa_bot.ipynb

## Key Features

### 1. Domain-Specific QA System
Uses a curated radiopharmaceutical context covering:
- GMP compliance
- Environmental monitoring
- Batch release
- QA responsibilities
- PNRI regulatory framework
- FDA regulatory requirements

### 2. BERT-Based Question Answering
- Model: bert-large-uncased-whole-word-masking-finetuned-squad
- Extracts answers directly from the context
- Uses
  - Start Logits
  - End Logits
  - Token Span Extraction

### 3. Interactive QA Mode

Users can input questions dynamically:

radiopharma_qa_bot("What is environmental monitoring?")

### 4. Model Interpretation (Visualization)

Uses Seaborn and Matplotlib to visualize:
- Start logits per token
- End logits per token
- Answer span detection

This helps explain how the model selects the answer.

## Installation

pip install -r requirements.txt

## Usage

Open the notebook:

jupyter notebook radiopharma_qa_bot.ipynb

Run all cells to:

Load model and tokenizer
Define radiopharma QA context
Ask questions (interactive or predefined)
Visualize model predictions

## Sample Questions

- What is environmental monitoring?
- What does environmental monitoring include?
- What is reviewed before batch release?
- Who regulates radioactive materials in the Philippines?
- What does FDA regulate in radiopharmaceutical manufacturing?

## Key Learnings

- BERT performs extractive QA by predicting start and end token positions
- Tokenization is critical for model input preparation
- Logits represent the model’s confidence across tokens
- Visualization helps interpret model decision-making
- Domain-specific context significantly improves relevance of answers

## Limitations

- The model only extracts answers present in the provided context
- It does not generate new knowledge or perform reasoning beyond the text
- Not intended for real regulatory decision-making

## Future Improvements

- Expand knowledge base into structured sections
- Implement multi-context search
- Integrate Retrieval-Augmented Generation (RAG)
- Deploy as a web app (Streamlit or Gradio)
- Fine-tune on domain-specific regulatory datasets

## Author

✨ Charleen ✨  

- QA / Regulatory Radiopharmacist, exploring AI and machine learning applications  
- Building foundational NLP and data science projects to develop technical expertise  
- Focused on applying AI to real-world healthcare and regulatory systems
