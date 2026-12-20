# HIRED

H!red helps students and early-career applicants improve their résumés and browse job openings in India.

[Open the live H!red website](https://hired-production.vercel.app/)

## How it works

1. **Add a résumé.** Upload a PDF or DOCX, or paste the text. Review the extracted text before using the feedback.
2. **Improve your bullets.** The analyser looks for the action you took, the outcome, and the evidence that supports it. It suggests what to clarify or quantify without inventing results or predicting hiring decisions.
3. **Browse openings.** The [India-first job board](https://hired-production.vercel.app/jobs.html) works separately, so you can browse without uploading a résumé.

## Training data and evaluation

- **Résumé feedback:** The documented research plan calls for synthetic résumés or appropriately licensed examples. Synthetic résumés are documented for testing; the exact training dataset for the deployed feedback component has not been verified. User-uploaded résumés are excluded from the project's training workflow.
- **Document reading:** Scanned text is handled with a pretrained [Tesseract](https://github.com/tesseract-ocr/tessdata) English OCR model. This is a document-reading component, not a résumé feedback model trained by H!red.

This repository is a public project overview. It does not distribute development source, model weights, or training records.

Built by [Samarpan Singh](https://github.com/samarpansingh100).
