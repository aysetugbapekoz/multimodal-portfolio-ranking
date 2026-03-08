## Multimodal Portfolio Ranking System

This project demonstrates the architecture of an AI-powered portfolio ranking system that combines:

- Semantic text search
- Image similarity retrieval
- Aesthetic scoring of design portfolios

The goal is to help recruiters or hiring managers quickly identify the most relevant and visually strong portfolios.

  ## Key Features

• Text-based semantic search using embedding models  
• Image similarity search for portfolio screenshots  
• Automated aesthetic scoring based on color harmony, contrast, and visual complexity  
• REST API built with FastAPI  
• Explainable scoring output

## Architecture

The system evaluates portfolios using three main components:

1. **Semantic Matching**
   - Converts recruiter queries into embeddings
   - Matches them with freelancer profiles

2. **Image Similarity**
   - Uses visual embeddings to compare portfolio screenshots
   - Returns visually similar examples

3. **Aesthetic Scoring**
   - Extracts dominant colors using K-Means
   - Evaluates color harmony and contrast
   - Analyzes visual complexity using edge detection
   - Produces a normalized aesthetic score (0–100)

## Example API Output

```json
{
  "aesthetic_score": 59.86,
  "color_harmony": 0.4916,
  "contrast_score": 0.6284,
  "complexity_balance": 0.6737,
  "dominant_colors": [
    "#F8FBFC",
    "#0E4E92",
    "#688DA6",
    "#242C36"
  ],
  "explanation": "The design shows weak color harmony, adequate contrast, and moderately balanced visual density."
}
