Faisalabad Retail Sales & AI Marketing Analyzer

An end-to-end Python data analysis and Generative AI pipeline built to help local neighborhood general stores in Faisalabad, Pakistan, optimize inventory and clear slow-moving stock.

Problem Statement

Small retail stores track daily transactions manually without visibility into which products drive actual revenue versus which items tie up shelf space and capital.

Technical Architecture & Workflow

1. Data Processing (pandas): Validates daily transaction logs (sales_data.csv), computes item-level revenue in PKR, and calculates percentage revenue share across 8 retail products.
2. Executive Visualization (matplotlib): Generates a dual-panel dashboard (sales_dashboard.png) comparing total revenue against unit sales volume to visually isolate slow-moving stock.
3. Localized AI Marketing (google-genai / Gemini API): Feeds slow-moving inventory metrics into a structured prompt to generate winter product bundles, English WhatsApp broadcast copy, and Roman Urdu social media captions tailored to local families.

Key Results

• Top Revenue Driver: Tapal Danedar Tea (950g)
• Slow-Moving Inventory Identified: Organic Sidr Honey (250g Jar) & Imported Green Tea Bags (25s)
• Full Output: View the complete generated tables and AI marketing copy in `REPORT.md`.

Tech Stack

• Language: Python 3
• Libraries: pandas, matplotlib, google-genai, tabulate
• Environment: Google Colab
