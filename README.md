# Property Intelligence - Data Sourcing and Pipeline Analysis

This repository contains the analysis, documentation, and sample datasets for the Property Intelligence project. The goal is to build automated pipelines for extracting high-quality, unsaturated motivated seller leads in Louisiana.

## Target Leads and Locations

The pipeline targets the following parishes and cities in Louisiana:
*   **St. Tammany Parish:** Covington, Mandeville, Slidell
*   **Orleans Parish:** New Orleans
*   **East Baton Rouge Parish:** Baton Rouge
*   **Washington Parish:** Bogalusa

Lead categories include:
1.  **Tax Delinquent (Adjudicated) Properties**
2.  **Code Violations**
3.  **Inherited Properties (Successions/Probate)**
4.  **Divorces (with real estate assets)**

## Repository Structure

*   `docs/`
    *   `sample_leads.json`: Clean, verified sample leads extracted from free public government APIs.
    *   `data_sourcing_report.tex`: Comprehensive LaTeX report detailing the data sources, APIs, manual search methods, limitations, and a list of paid sources/costs.
    *   `Property_Intelligence.pdf` & `AI Brief.pdf`: Project requirement briefs and reference guides.
    *   `convo.txt`: Background project requirements chat log.
*   `main.py`: Entry point for python scripts.

## Data Extraction Status and Limitations

A detailed analysis of the public records access indicates:
*   **Tax Delinquent** and **Code Violations** data are fully scriptable for East Baton Rouge and Orleans parishes via Socrata APIs (`data.brla.gov` and `data.nola.gov` respectively) at **$0 cost**.
*   **Successions** and **Divorces** can be located via `LouisianaPublicNotice.com`, but programmatic server-side scraping is limited by client-side Javascript rendering. Scale execution requires browser-based automation (Selenium/Playwright) or paid court docket access (Clerk Connect, ~$55–$65/month per parish).
*   For complete details and architectural solutions, refer to the LaTeX report `docs/data_sourcing_report.tex`.
