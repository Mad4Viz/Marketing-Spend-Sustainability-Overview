# RAW Nutrition - Marketing Spend Sustainability Overview Dashboard

RAW Nutrition's D2C business generated £17.57M in revenue (+107.6% YoY), but marketing spend exceeded budget by £340K. This dashboard tracks whether customer acquisition investment is sustainable by comparing acquisition costs against lifetime value across Instagram, Facebook, and TikTok. It identifies spending patterns that could harm long term profitability if left unchecked and includes a recommendation action plan to keep managers and C-suites aligned on next steps.

**Tools Used:** SQL, Python, Tableau

**Data Sources:** Data model based on Shopify, Google Analytics 4, Facebook Ads, Instagram Analytics, TikTok Analytics schemas. All data is fictional.

[Tableau Dashboard Link](https://public.tableau.com/app/profile/valerie.madojemu/viz/MarketingSpendOverviewRAWNutritionConcept/MarketingSpendOverview)

## Dashboard Preview

![Dashboard Screenshot](screenshots/CleanShot%202025-11-17%20at%2010.26.25@2x.png)


## 1. Business Context

**The Situation**

RAW Nutrition operates a sports nutrition business through D2C and B2B channels (Crunch Fitness, GNC, Sam's Club, The Vitamin Shoppe). Despite spending $1M+ monthly on paid media with Black Friday campaigns reaching $2-3M, the team had zero visibility into their own metrics. Key questions remained unanswered: What are sustainable customer acquisition costs? What is the lifetime value of customers acquired through paid ads? How much revenue is bleeding into other channels?

These questions, raised in the CEO's vlog, inspired further analytical questions: Which product categories drive profitability? How do social media channels compare in conversion effectiveness? What retention patterns indicate customer satisfaction?

**Inspiration:** [Dom Iacovone - CEO Vlog](https://www.youtube.com/watch?v=uAIroCpqaiU)

**Project Structure**

This project is split into three parts:
1. **Part 1 (Complete):** [Shopify Overview](https://github.com/Mad4Viz/Shopify-Overview-Raw-Concept-) - Understanding overall business health
2. **Part 2 (Current):** Marketing Spend Sustainability Overview - Tracking customer acquisition efficiency
3. **Part 3 (Future):** Customer Analytics and Segmentation

**Current Focus - Marketing Spend Sustainability Overview**

Building on the business health baseline from Part 1, this dashboard examines whether the £340K budget overspend is sustainable by comparing customer acquisition costs against lifetime value across Instagram, Facebook, and TikTok (new dataset used, numbers won't match Part 1). It tracks whether marketing investment delivers returns that support long term profitability.



## 2. Dataset and Metrics

**Data Model:**

![DBML Diagram](screenshots/Raw%20Company%20Sustainability%20.png)

The data model is based on schemas from Shopify, Google Analytics 4, Facebook Ads, Instagram Analytics, and TikTok Analytics. This synthetic data is structured in an enhanced star schema with four fact tables (Orders, Line Items, Sessions, Ad Spend) and five dimensions (Product, Customer, Channel, Campaign, Date), enabling analysis of marketing investment efficiency and customer acquisition performance.

**Data Model Capabilities:**
- Track daily budget allocation vs actual spend across campaigns and channels
- Calculate customer acquisition cost (CAC) by connecting ad spend to converted sessions
- Analyse customer lifetime value (LTV) through order history and cohort retention
- Compare channel ROI performance across Instagram, Facebook, and TikTok
- Monitor campaign level performance metrics (impressions, clicks, conversions)
- Enable multi fact time period analysis using shared date dimension

All data is synthetic, generated using Python to demonstrate realistic D2C marketing patterns including daily campaign spend tracking, budget variance, conversion attribution, and channel performance distribution.



## 3. Insights and Impact

**Key Findings:**
- **Budget overspend crisis**: £340K over budget (62%) with all channels exceeding allocation, creating immediate cash flow pressure
- **Channel profitability gap**: Facebook advertising loses money on each customer acquired. The lifetime value to acquisition cost ratio of 0.84:1 means we get back only 84p for every £1 spent, creating direct losses that reduce profit margins. TikTok barely breaks even at 1.94:1 (£1.94 back for every £1 spent), leaving minimal profit after operating costs
- **Instagram strength declining**: Instagram shows viable 3.73:1 returns (£3.73 back for every £1 spent acquiring customers), which supports healthy margins, but this efficiency is declining 18% year over year, signalling erosion that could threaten future profitability
- **Retention provides foundation**: 83% repeat customer rate means the product works once people try it, creating opportunity to correct acquisition inefficiency without losing revenue momentum

**Business Value:**

This dashboard helps answer critical budget allocation questions like "Should we cut Facebook entirely?" and "Can we afford to scale Instagram?" by connecting spend to long term customer value rather than just immediate sales. It enables managers to identify which channels actually generate profitable customers versus which ones just generate activity. The quarterly action plan built into the dashboard keeps marketing teams and executives aligned on next steps, prioritising urgent budget controls in Q4 2025 before moving to optimisation initiatives in 2026. This shifts decision making from guesswork to evidence, supporting sustainable growth rather than unsustainable revenue chasing.



## 4. Next Steps

**Immediate Actions (Q4 2025):**

The dashboard includes a quarterly action plan with recommendations tracked in the Recommendations table. Immediate priorities focus on budget crisis management:

- Implement budget monitoring system with automatic alerts to prevent continued overspend and protect cash flow through variance thresholds
- Review Facebook advertising performance with creative team to reduce losses from unprofitable campaigns that currently harm profit margins
- Analyse TikTok campaign efficiency to improve profit margins by optimising budget allocation on marginally profitable channels
- Optimise Instagram targeting strategy to increase customer revenue while controlling acquisition costs that currently exceed budget

**Short Term Initiatives (Q1-Q2 2026):**

- Develop customer retention programme building email marketing strategy to increase customer lifetime value and revenue without additional acquisition spend
- Research new acquisition channels to diversify revenue sources and reduce dependency on paid social media
- Review attribution tracking accuracy to improve decision accuracy and prevent budget allocation to underperforming channels
- Evaluate multi touch attribution models to better understand true customer acquisition costs and protect profitability

**Future Expansion:**

**Part 3 Dashboard - Customer Analytics:**
- Complete customer segmentation to identify high value segments and optimise marketing spend allocation
- Build cohort retention curves to forecast revenue stability and inform sustainable growth planning
- Extend analysis with purchase sequence patterns to increase average customer value



## 5. Reflection

**What Went Well:**

- Enhanced star schema design supports multi fact analysis by connecting ad spend to sessions to orders for true customer acquisition cost tracking
- Added dedicated fact table for ad spend and date dimension enabling time period comparisons and budget variance analysis
- Successfully bridges marketing spend data with customer lifetime value calculations to answer channel profitability sustainability questions

**What I'd Improve:**

- Use AI agents to build predictive CAC modelling that shows "if we continue at this rate" scenarios, supporting forward looking planning decisions rather than purely retrospective analysis

**Technical Enhancements:**

- Integrate live data feeds from advertising platforms rather than synthetic datasets to enable real time monitoring
- Build automated data validation workflows to catch inconsistencies earlier in the pipeline
- Implement DBT for transformation logic documentation and lineage tracking



## 6. Links

- [Tableau Dashboard](https://public.tableau.com/app/profile/valerie.madojemu/viz/MarketingSpendOverviewRAWNutritionConcept/MarketingSpendOverview)
- [Dom Iacovone - CEO Vlog](https://www.youtube.com/watch?v=uAIroCpqaiU)
