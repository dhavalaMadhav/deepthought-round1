# DeepThought Round 1 Submission

This repository contains the deliverables and datasets prepared for the DeepThought Round 1 research project. The primary objective of this exercise is to identify and evaluate high-potential manufacturing companies based in Hyderabad across six key industrial sectors. These companies have been assessed using the Federer scoring framework to gauge their suitability for strategic partnerships, investments, or commercial collaborations.

## Repository Contents

The repository is structured to provide clear visibility into the sourcing process, the scoring logic, and the scale-up proposal.

*   `README.md`: An overview of the submission, project scope, and core workflow.
*   `methodology.md`: A detailed breakdown of the sourcing channels, eligibility criteria, scoring parameters, and validation steps.
*   `proposal-1000.md`: A structured plan outlining the timeline, resources, and guardrails required to scale the database to 1,000 scored companies within a one-month timeframe.
*   `companies.csv`: The verified dataset containing 24 qualified companies from the target sectors in Hyderabad, complete with their respective Federer scores, decision-maker profiles, and evidence summaries.
*   `.gitignore`: System and environment files excluded from version control.

## Objective & Research Scope

The research focuses on mapping the industrial landscape of Hyderabad to locate mid-market and emerging manufacturing enterprises. Sourcing was restricted to companies with active physical manufacturing operations and established headquarters or major production facilities in the region.

The research target covers six specific industry baskets:
*   Specialty Biotech: Probiotic and industrial fermentation facilities.
*   Specialty Diagnostics: Developers of in-vitro diagnostic instruments and molecular kits.
*   Specialty Chemicals: Custom synthesis and specialty intermediate manufacturers.
*   Medical Devices: Advanced cardiovascular, orthopedic, and interventional device makers.
*   Industrial Sensors: Temperature, pressure, and automation sensing manufacturers.
*   Precision Engineering: Aerospace components, CNC machining, and specialized energetic systems.

## Approach & Workflow

The research was executed through a five-stage workflow designed to ensure data integrity and evidence-backed evaluation.

1.  **Company Discovery**: Sourcing started with local industrial directories, cluster listings (such as Genome Valley and Sultanpur Medical Devices Park), and corporate registration databases to build a broad list of candidates.
2.  **Eligibility Filtering**: Candidates were screened against strict criteria. Firms focused solely on trading, importing, software development, or third-party laboratory services were excluded. Only companies with in-house manufacturing capabilities and revenues within the target bands were retained.
3.  **Evidence Collection**: For each passing company, we gathered specific evidence regarding products, manufacturing infrastructure, leadership, estimated revenues, and export capabilities using public filings, regulatory records, and corporate websites.
4.  **Federer Scoring**: Companies were evaluated across six core qualitative dimensions (C3 to C8) covering product differentiation, decision-maker accessibility, sector tailwinds, historical growth signals, operational systems, and leadership continuity.
5.  **Verification**: Every data point was cross-checked against independent records, such as Ministry of Corporate Affairs filings, credit ratings, and official trade registrations, to ensure accuracy.

In this project, artificial intelligence was utilized strictly as a research assistant to organize draft profiles, summarize long filings, and suggest initial categorizations. Every critical claim, financial figure, and operational detail was manually verified against primary sources, and scores were adjusted downward whenever direct evidence was weak or conflicting.
