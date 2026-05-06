# 🚀 Multi-Client Product Attribution Pipeline  
## Logic & Handoff Document

Rule-based attribution system that classifies 836 smartphone products across two independent client taxonomies with confidence scoring and human-in-the-loop review flagging.

**Stack:** Python · Pandas · Regex · Jupyter Notebook  
**Dataset:** Kaggle flipkart_smartphones (836 products)  
**System Type:** Rule-based Multi-Client Attribution Pipeline  
**Output:** Clean, client-ready attributed dataset for analytics & reporting  


# 1. What Was Built

This project simulates a real-world **Data Operations attribution system** where identical products are categorized differently based on client-specific business logic.

The pipeline transforms raw smartphone data into a structured dataset through:

- Data ingestion and column standardization  
- Feature extraction from structured + semi-structured fields  
- Dual-client category attribution (Client A vs Client B)  
- Rule-based confidence scoring system  
- Human-in-the-loop review flagging  
- Final export-ready dataset  


# 2. Data Understanding & Assumptions

The dataset contains structured product attributes:
- Price, brand, memory, storage  
- Camera specifications (rear camera)  
- Device-level metadata  

### Key Design Decision:
No artificial imputation was applied for missing values.  
Missingness was preserved to reflect real-world retail data conditions.


# 3. Client A — Budget-First Retailer 💰

Client A segments products primarily by **price sensitivity**.

| Category | Logic |
|----------|------|
| Gaming Phone | Gaming keywords override all rules |
| Premium Phone | Apple OR price ≥ ₹50,000 |
| Mid-Range Phone | ₹15,000 – ₹49,999 |
| Budget Phone | < ₹15,000 |


# 4. Client B — Experience-First Brand ✨

Client B focuses on **brand perception and premium positioning**.

| Category | Logic |
|----------|------|
| Gaming | Gaming keywords override all rules |
| Flagship | Apple OR (Samsung ≥ ₹50,000) OR price ≥ ₹60,000 |
| Mid-Range | ₹18,000 – ₹59,999 |
| Value | < ₹18,000 |


# 5. Gaming Classification Layer 🎮

A rule-based keyword engine identifies gaming-oriented products:

**Keywords:**
ROG, RGB, gaming, Black Shark, Legion, cooling fan, gaming trigger

Gaming classification acts as a **global override signal**, reflecting high-intent product positioning.


# 6. Confidence Scoring System 📊

Each product receives a confidence score (0–1) based on signal strength:

| Signal | Weight |
|--------|--------|
| Gaming keyword match | +0.40 |
| Strong price band signal | +0.30 |
| Brand signal (Apple/Samsung stronger) | up to +0.30 |

### Interpretation:
- Higher score → stronger classification confidence  
- Lower score → ambiguous or borderline cases  

### Observed Distribution:
- 0.6 → High confidence (100 products)  
- 0.5 → Medium confidence (443 products)  
- 0.4 → Low confidence (293 products)  


# 7. Human-in-the-Loop System 🧑‍💻

A manual review mechanism ensures quality control:

```text
If confidence_score < 0.5 → needs_manual_review = 1  
Else → auto-approved