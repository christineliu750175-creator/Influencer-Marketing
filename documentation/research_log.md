# Research Log

## Project Title

The Impact of Influencer Credibility on Social Media Engagement in the Cosmetic Industry: An LLM-Assisted Analysis of Instagram Posts and Simulated Consumer Responses Across Different Age Groups

## Purpose

This research log documents our research progress, methodological discussions, decisions, revisions, and individual contributions.

## Entry 01 — Research Design and Literature Selection

### Research progress

- Developed the research proposal.
- Discussed combining real Instagram content analysis with LLM-generated synthetic consumer responses.
- Identified expertise, trustworthiness, and attractiveness as the three main credibility dimensions.
- Proposed Spörl-Wang et al. (2025) as our main reference paper.

### Main reference

Spörl-Wang, K., Krause, F., & Henkel, S. (2025). Predictors of social media influencer marketing effectiveness: A comprehensive literature review and meta-analysis. Journal of Business Research, 186, 114991.

## Entry 02 — Development of Phase 1 Coding Manual

### Research progress

- Developed detailed coding criteria for Instagram captions.
- Proposed 13 textual indicators and a three-point scoring scale.
- Discussed the limitations of measuring attractiveness through text-only data.

### Methodological discussion

- Measuring communicated credibility cues rather than actual personal characteristics.
- Including or excluding sponsorship transparency (T1) from the trustworthiness index.
- Retaining social appeal (A3) as a separate indicator.

### Next steps

- Finalize the Phase 1 coding criteria.
- Develop the Phase 1 coding prompt.
- Develop the Phase 2 questionnaire and simulation prompts.
- Conduct pilot testing.

### Individual contributions

- Literature selection: [Name]
- Coding manual development: [Name]
- Methodological discussion and feedback: [Names]

# Refined Research Log
- The Impact of Influencer Credibility on Social Media Engagementin the Cosmetic Industry: A Fully LLM￾Based Analysis of Instagram Posts

## Project Overview

### Research Background
Influencer marketing has become an important marketing strategy in the cosmetic industry. Beauty brands increasingly collaborate with social media influencers to promote skincare, makeup, and beauty products.The effectiveness of influencer marketing may depend on how influencers communicate their credibility through social media content. This research focuses on three dimensions of Source Credibility Theory:

- Expertise: The extent to which an influencer demonstrates relevant knowledge and competence.
- Trustworthiness: The extent to which an influencer communicates honesty, transparency, and authenticity.
- Attractiveness: The extent to which an influencer communicates an appealing personal image and style.

The study investigates the relationship between credibility-related characteristics identified in cosmetic influencers' Instagram posts and observable Instagram engagement. It also examines whether LLM-simulated evaluations differ according to
influencers' age groups.

### Research Methodology
The project adopts a quantitative, fully LLM-based research design.
Large Language Models (LLMs) will be used to:

- Analyse Instagram posts and identify credibility-related characteristics.
- Generate structured evaluations of perceived influencer expertise,trustworthiness, and attractiveness.
- Simulate consumer engagement intentions.
- Produce structured datasets for subsequent statistical analysis.
- 
No real participants, questionnaire respondents, human coders, manual post-level data collection, or manual validation will be involved. The study distinguishes between actual observable Instagram engagement metrics and LLM-simulated consumer evaluations. Simulated responses will not be interpreted as actual consumer opinions.

### Research Questions
- Main Research Question

To what extent are credibility-related characteristics of cosmetic influencers'
Instagram posts associated with social media engagement, and how do LLM￾simulated consumer responses vary according to influencers' age groups?

- Sub-Research Questions
  
  - RQ1: How do cosmetic influencers communicate expertise, trustworthiness, andattractiveness through their Instagram posts, as identified by LLM-based contentanalysis?
  - RQ2: To what extent are LLM-identified credibility-related characteristics associated with actual Instagram engagement, and which characteristics statistically explain differences in engagement?
  - RQ3: How do LLM-simulated perceptions of influencer expertise, trustworthiness, and attractiveness, as well as simulated engagement intentions, differ according to influencers' age groups?
  - 
### Research Hypotheses
Model A: Actual Instagram Engagement

- H1a: The more expertise-related cues an influencer communicates in an Instagram post, the higher the number of likes, comments, views, and shares.
- H1b: The more trustworthiness-related cues an influencer communicates in an Instagram post, the higher the number of likes, comments, views, and shares.
- H1c: The more attractiveness-related cues an influencer communicates in an Instagram post, the higher the number of likes, comments, views, and shares.
  
Model B: LLM-Simulated Consumer Responses

- H2a: The higher the LLM-simulated perceived influencer expertise, the higher the simulated consumer engagement intention.
- H2b: The higher the LLM-simulated perceived influencer trustworthiness, the higher the simulated consumer engagement intention.
- H2c: The higher the LLM-simulated perceived influencer attractiveness, the higher the simulated consumer engagement intention.
  
Influencer Age-Group Differences

- H3: The higher the LLM-simulated perceived influencer credibility, the higher the simulated consumer engagement intention; the strength of this positive relationship differs across influencers' age groups.
  
### Research Design and Data Collection
Phase 1: LLM-Based Instagram Content Analysis
The first phase focuses on publicly accessible Instagram posts in the cosmetic industry, including:

- Skincare
- Makeup
- Beauty products
  
Proposed sampling target:

● Approximately 300–500 Instagram posts.
● Approximately 30–50 cosmetic influencers.

The final sample will depend on technical feasibility, access permissions, and Instagram platform rules. Where technically and legally available, post-level information and engagement metrics will be retrieved and organised through automated digital access.The LLMs will analyse the collected post content using a predefined coding framework.
### Engagement Metrics
The dependent variables for actual Instagram engagement are:
- Number of Likes
- Number of Comments
- Number of Views (where available)
- Number of Shares (where available)

Unavailable metrics will be recorded as missing values rather than estimated or fabricated.

Phase 2: LLM-Based Simulated Consumer Responses

LLMs will generate structured evaluations of the selected Instagram posts.
The evaluation will include:

- Perceived Influencer Expertise
- Perceived Influencer Trustworthiness
- Perceived Influencer Attractiveness
- Simulated Consumer Engagement Intention

The influencer's documented age group will be incorporated as an influencer characteristic.
The four age groups are:
- 18–24
- 25–34
- 35–44
- 45+
  
Only reliable publicly available age information will be used. Influencers whose ages cannot be established through reliable sources will be excluded from age-group comparisons. Age will not be inferred from physical appearance, voice, or content style. The same evaluation criteria and prompt structure will be applied across age groups. Multiple independent LLM runs will be conducted for each post to examine the stability and variability of generated evaluations. Importantly, influencer age refers to the age group of the content creator, not the age group of the simulated consumer.

### Coding Framework Development
The coding framework is based on Source Credibility Theory and operationalises three dimensions: Expertise, Trustworthiness, and Attractiveness.
A three-point coding scale is applied:
- Score Meaning
  - 0 Not present
  - 1 Moderately present
  - 2 Clearly present
    
Each indicator will be scored independently. LLMs must provide explicit textual evidence and a short justification for each assigned score.

### Expertise
The Expertise framework was refined from five proposed indicators to four. Code Indicator Main Focus

- E1 Product Knowledge Specific knowledge of ingredients, formulations, and product properties.
- E2 Explanatory Depth Explanations of how or why cosmetic products or ingredients work.
- E3 Practical Guidance Actionable instructions for using cosmetic products.
- E4 Professional Qualifications Explicit claims of relevant professional training or formal credentials.
  
Revision decision:

Domain-specific Experience (previously E5) was removed because it potentially overlaps with Personal Product Experience under Trustworthiness (T4). The revised framework focuses on knowledge and competence that can be identified
directly from individual Instagram captions. Professional qualifications are coded only when explicitly mentioned and are not independently verified.

Proposed Expertise Index:
- Expertise Score = (E1 + E2 + E3 + E4) / 4
  
### Trustworthiness
The Trustworthiness framework contains four proposed indicators. Code Indicator Main Focus

- T1 Sponsorship Transparency Explicit disclosure of the commercial or non￾commercial relationship with a brand.
- T2 Honesty and Impartiality Claims Explicit claims of honest or independent product evaluations.
- T3 Balanced Product Evaluation Communication of both benefits and drawbacks of the same product.
- T4 Personal Product
  
### Experience
Reported first-hand use of a specific product, including concrete usage details.
Important coding distinctions:

- Brand tags and discount codes alone do not establish sponsorship status.
- Non-sponsorship claims belong to T1, not T2.
- General enthusiasm does not qualify as an honesty claim.
- Product benefits and drawbacks must refer to the same focal product.
- Recommendations without explicit first-hand use do not qualify as T4.
  
Proposed Trustworthiness Index:
Trustworthiness Score = (T1 + T2 + T3 + T4) / 4
A sensitivity analysis will also exclude T1:
Trustworthiness Sensitivity Score = (T2 + T3 + T4) / 3

This is necessary because T1 measures disclosure clarity rather than perceived honesty. Both paid and explicitly non-sponsored posts can receive a high transparency score, although their commercial implications may differ. Commercial status will therefore be recorded separately.

### Attractiveness
The Attractiveness framework was expanded into four proposed indicators for caption-only analysis. Code Indicator Main Focus

- A1 Aesthetic Self-Presentation Personal appearance, beauty aesthetic, and individual style.
- A2 Aspirational Self-Presentation A desirable personal lifestyle, identity, or ideal.
- A3 Confident Self-Presentation Expressions of self￾assurance, self￾acceptance, and confident individuality.
- A4 Social Attractiveness Cues Interpersonal appeal expressed through warmth, humour, and approachability.
  
Conceptual distinctions:
- A1 focuses on personal aesthetic presentation.
- A2 focuses on aspirational identity and lifestyle.
- A3 focuses on positive self-regard and confidence.
- A4 focuses on interpersonal appeal and social interaction.
  
Physical attractiveness and actual audience perceptions are not directly measured through caption-only analysis.
A1 and A4 have more direct conceptual links to attractiveness, whereas A2 and A3 are exploratory extensions.

Proposed Attractiveness Index:
Attractiveness Score = (A1 + A2 + A3 + A4) / 4
Equal weighting is a proposed operational choice rather than a validated measurement model.

### General Coding Principles
The following principles will guide the LLM-based content analysis:

- Each indicator must be evaluated independently.
- Only explicit evidence in the supplied caption should be used for caption￾based indicators.
- A score of 0 indicates the absence of an observable cue, not the absence of the underlying personal characteristic.
- A higher score must be justified by the specificity and clarity of the evidence, not by caption length.
- Multiple indicators may receive positive scores when distinct semantic evidence is available.
- External information, influencer reputation, and unsupported assumptions must not be used to assign caption-based scores.
- Missing or unusable captions must be recorded as missing data, not as zero.
- Exact evidence and a short justification should be retained for positive scores.

For selected observations, the dataset should preserve the original wording, indicator scores, and corresponding explanations.

### LLM-Based Analytical Workflow
The research workflow consists of the following steps:
- Step 1: Automated Data Acquisition
Retrieve eligible publicly accessible Instagram posts and available engagement metrics through permitted automated methods.
- Step 2: Content Analysis
LLMs classify each post according to the predefined Expertise, Trustworthiness, and Attractiveness coding framework.
- Step 3: Simulated Evaluation
LLMs generate structured scores for perceived expertise, perceived trustworthiness, perceived attractiveness, and engagement intention.
- Step 4: Repeated Generation
Multiple independent LLM runs are conducted using standardised prompts and documented model settings.
- Step 5: Dataset Construction
Organise the generated outputs into a structured dataset connecting:

● Instagram post IDs
● Influencer IDs
● Credibility-related content codes
● Simulated perceived-credibility scores
● Simulated engagement-intention scores
● Influencer age groups
● Observable Instagram engagement metrics

- Step 6: Reproducibility
Document the following information:

● LLM model names and versions
● Prompt templates
● Coding instructions
● Response scales
● Generation settings
● Collection dates
● Sampling criteria
● Exclusion rules
● Independent simulation runs

No human coding, participant comparison, or manual validation will be conducted. Repeated LLM runs assess variation in model-generated outputs; they do not constitute independent human validation.

### Statistical Analysis
Stata will be used for the statistical analyses of RQ2 and RQ3. RQ1: LLM-Based Content Analysis LLMs will identify and classify the credibility-related characteristics of each Instagram post.

- The analysis will describe:
  
● Presence of credibility-related cues
● Strength of each indicator
● Evidence supporting assigned scores
● Distribution of Expertise, Trustworthiness, and Attractiveness indicators

RQ2: Actual Instagram Engagement
The LLM-generated coding results will be merged with observable Instagram engagement metrics.
The statistical analysis will include:

- 1. Descriptive statistics.
- 2. Correlation analysis.
- 3. Multiple regression analysis.
- 4. Appropriate count-data models, such as Poisson or negative binomial regression, depending on data distributions and model diagnostics.
     
The dependent variables will be likes, comments, views, and shares. Potential control variables include follower count, content format, and sponsorship status, where available. Repeated posts from the same influencer will be taken into account where appropriate. The objective is to identify statistical associations rather than establish causal relationships.

RQ3: Influencer Age-Group Differences

LLM-generated perceived-credibility and engagement-intention scores will be
analysed in Stata.

The analysis will include:

- 1. Descriptive statistics for each influencer age group.
- 2. Comparisons of simulated evaluations across age groups.
- 3. Regression analysis examining the relationships between perceived credibility and simulated engagement intention.
- 4. Interaction analysis examining whether these relationships differ across influencer age groups.

Interaction terms between perceived expertise, trustworthiness, attractiveness, and influencer age group will be used to investigate the moderation hypothesis. The analysis will account for multiple LLM evaluations of the same post throughappropriate clustered standard errors or multilevel models where necessary.

### Methodological Considerations and Limitations
Several limitations must be considered when interpreting the results.

- LLM-generated evaluations may be influenced by model-specific biases and prompt sensitivity.
- Repeated LLM runs improve the assessment of output variability but do not establish human validity.
- Publicly accessible engagement metrics may be incomplete.
- Views and shares may not be available for every post.
- Influencer age information may be unavailable or inconsistently reported.
- Engagement may be influenced by follower count, posting time, paid promotion, content format, and platform algorithms.
- The proposed coding indicators and equal-weight indices are study-specific operationalisations, not validated measurement scales.
- Caption-based attractiveness indicators do not measure actual physical attractiveness or audience perceptions.
- Observable Instagram engagement and LLM-simulated engagement intention represent different types of outcomes.

The findings must therefore distinguish between actual engagement patterns and simulated model-generated responses.

### Current Research Development and Document
Revisions
The project has undergone several methodological and conceptual refinements.

Research Proposal
The research design was revised into a fully LLM-based approach.

The earlier proposal included a small human validation sample of approximately 4–8 participants. This component was removed in the latest proposal to establish a consistent fully LLM-based methodology.

The latest research design also:
Removed human coding and manual validation.
- Replaced manual post-level data collection with automated data acquisition where permitted.
- Replaced Engagement Rate with Number of Shares in Model A.
- Clarified that influencer age, rather than simulated consumer age, is the moderator in Model B.
- Consolidated the age-related research questions into RQ3.
  
Expertise Framework

The original five indicators were reduced to four. Domain-specific Experience was removed due to conceptual overlap with Personal Product Experience under Trustworthiness and its limited suitability for individual post-level analysis.

Trustworthiness Framework
The framework was refined to four indicators:

- Sponsorship Transparency
- Honesty and Impartiality Claims
- Balanced Product Evaluation
- Personal Product Experience
  
Acknowledgement of Uncertainty (previously T5) was removed to improve parsimony. A sensitivity analysis excluding Sponsorship Transparency was retained because disclosure clarity is not equivalent to perceived honesty.

Attractiveness Framework
The framework was expanded into four indicators to distinguish aesthetic presentation, aspirational identity, personal confidence, and interpersonal appeal. The revised framework also explicitly acknowledges that caption-based analysis
cannot establish physical attractiveness or actual audience liking.

### Next Steps
The following tasks are planned for the next stages of the research:

- Finalise the unified coding framework across all three credibility dimensions.
- Align the final coding manual with the fully LLM-based research proposal.
- Clarify the role of captions and available visual content in the final coding procedure.
- Finalise the standardised LLM prompts for Phase 1.
- Finalise the structured evaluation prompts for Phase 2.
- Define the automated Instagram data acquisition and sampling procedure.
- Establish the data structure for storing post-level and influencer-level variables.
- Determine the number of independent LLM runs per post.
- Document model versions, prompt settings, and generation parameters.
- Prepare the Stata dataset structure.
- Conduct descriptive and statistical analyses once data acquisition and generation are completed.
- Document methodological limitations and interpret findings separately for actual engagement and simulated responses.
  
### Core Research References
● Ohanian, R. (1990). Construction and validation of a scale to measure


