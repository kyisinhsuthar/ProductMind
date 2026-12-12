# ProductMind
NLP-based Customer Feedback Analysis and Product Requirements Generation System
<img width="1491" height="1055" alt="ProductMind System Architecture Infographic" src="https://github.com/user-attachments/assets/413517be-45a2-48bc-b369-62185321ab1e" />

## System Architecture

ProductMind is an end-to-end NLP system that transforms customer feedback into structured product requirements. Two fine-tuned DistilBERT models classify sentiment and identify UX issues independently. A rule-based routing component combines their predictions to determine whether feedback is actionable.

For actionable feedback, Qwen3-4B-Instruct generates a draft containing the product area, problem statement, user story, acceptance criteria and supporting evidence. Non-actionable or uncertain feedback does not trigger automatic generation. Product teams can review, edit and approve the drafts through an interactive interface, keeping human judgement central to the process.
