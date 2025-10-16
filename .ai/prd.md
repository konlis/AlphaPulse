# Product Requirements Document (PRD) - AlphaPulse
## 1. Product Overview
AlphaPulse is a Minimum Viable Product (MVP) crypto trading analysis tool designed for traders who need rapid and statistically sound trend and anomaly detection. The application aims to provide actionable insights in under 60 seconds, helping users identify stable trading opportunities without suffering from information overload.

The core innovation of AlphaPulse is the 'MA Fit Score', a proprietary metric (0-100) that, combined with stability indicators, helps reduce false signals from traditional moving average (MA) strategies. The tool will also feature a powerful 'Compare MAs' function for on-demand statistical comparison of different MA strategies. A Generative AI layer will be integrated to enhance user experience through Natural Language queries, explanations, and news summaries, but it will not influence any of the core deterministic scoring metrics. The initial version will be limited to Binance data.

## 2. User Problem
Crypto traders often struggle to quickly and reliably identify stable trends and significant market anomalies. They are frequently overwhelmed with noisy data, conflicting signals from technical indicators, and the risk of overfitting strategies. There is a need for a tool that can filter the market for statistically robust opportunities in near real-time (under 60 seconds), provide a practical way to compare the effectiveness of different moving averages, and deliver clear, concise insights without adding to the information overload.

## 3. Functional Requirements
### 3.1. Trend Explorer
- Real-time filtering of crypto assets based on MA Fit Score, MA families (short, medium, long), and stability flags.
- A composite 'MA Fit Score' (0-100) based on metrics like Profit Factor, Hit Rate, Max Drawdown, and stability over time.
- 'Stability flags' (stable/unstable/low sample) to indicate the reliability of the MA signals.
- A heatmap visualization to show the performance of MA families across different timeframes.
- An on-demand 'Compare MAs' tool for direct statistical comparison of user-selected moving averages, providing a verdict on their relative performance.

### 3.2. Anomaly Finder
- Detection of various market anomalies, including:
  - Volume surges.
  - Significant range expansions.
  - 1-minute price spikes.
  - Rapid moves (e.g., 200% in a short period).
- Correlation of anomalies with news events from RSS feeds to provide context (e.g., a "news-suspected" tag).

### 3.3. Macro Dashboard
- A high-level dashboard providing a snapshot of market conditions.
- Indicators for risk sentiment (risk-on/neutral/risk-off) and volatility regimes for major assets like BTC and ETH.
- Flags for major economic events (e.g., CPI, FOMC).

### 3.4. Alert System
- A multi-condition alert system based on Trend Explorer and Anomaly Finder criteria.
- Delivery channels to include Telegram, WebPush, and webhooks.
- Alert payloads will include confidence scores, the MA Fit Score, stability tags, and playbook recommendations.

### 3.5. GenAI Layer
- Natural Language Processing (NLP) for user queries, which will be translated into the system's data query language.
- AI-generated "explainers" to summarize the reasoning behind alerts and MA comparisons.
- Automated summarization and classification of news from RSS feeds.
- The GenAI layer is strictly for UX enhancement and will not impact any deterministic scores or metrics.

### 3.6. Technical Requirements
- Data Sources: Binance REST/WebSocket for market data, RSS feeds for news, and macro-lite aggregates for the dashboard.
- Performance: The system must maintain 99.5% uptime, deliver insights for a decision within 60 seconds, and ensure GenAI responses are under 800ms.

## 4. Product Boundaries
### 4.1. In-Scope for MVP
- Analysis and alerts based solely on Binance spot and perpetuals data.
- MA calculations for 1m, 3m, 5m, 15m, 1h, and 4h timeframes pre-computed.
- GenAI for NLP queries, explainers, and news summaries.
- A user interface focused on an essential view with details available on-demand.

### 4.2. Out-of-Scope for MVP
- GenAI will not generate trading signals or influence any scoring metrics.
- The application will not provide price predictions or trade execution capabilities.
- Integration with exchanges other than Binance.
- Advanced backtesting capabilities beyond the on-demand 'Compare MAs' tool.
- Macro data will not influence any of the core scoring algorithms.
- Advanced sentiment analysis from social media sources like X.

## 5. User Stories
ID: US-001
Title: User Registration and Login
Description: As a new user, I want to create an account using my email and a password so that I can log in to the application to save my settings and alerts.
Acceptance Criteria:
- A user can navigate to a registration page.
- A user can register with a valid email and a secure password.
- A user receives a confirmation email.
- A user can log in with their credentials.
- A user can log out of the application.
- A user can reset their password if forgotten.

ID: US-002
Title: View Trending Opportunities
Description: As a crypto trader, I want to view a real-time list of assets that are currently trending so I can quickly identify potential opportunities.
Acceptance Criteria:
- The main dashboard displays a table of assets.
- The table includes columns for MA Fit Score, stability flag, and best-performing MA family.
- The data in the table updates in near real-time.

ID: US-003
Title: Filter Trending Opportunities
Description: As a crypto trader, I want to filter the list of assets based on MA Fit Score and MA family to narrow down the results to my specific criteria.
Acceptance Criteria:
- The user can apply a filter to show assets with an MA Fit Score above a certain value.
- The user can filter assets by MA family (short, medium, long).
- The user can filter by stability flag (stable, unstable).
- The list of assets updates immediately after a filter is applied.

ID: US-004
Title: Compare Two MA Strategies
Description: As a user, I want to select a specific asset and compare two different MA strategies to understand which one performs better statistically.
Acceptance Criteria:
- The user can select an asset from the list.
- An option to 'Compare MAs' is available.
- The user can input two different MA periods (e.g., 20 vs. 28).
- The system displays key performance metrics (Profit Factor, Hit Rate, etc.) for both MAs.
- The system provides a clear verdict stating which MA is statistically better, or if the difference is not significant.

ID: US-005
Title: View Market Anomalies
Description: As a trader, I want to see a list of real-time market anomalies, such as volume surges or rapid price spikes, so I can be aware of unusual market activity.
Acceptance Criteria:
- A dedicated section or filter in the UI shows assets with current anomalies.
- The list specifies the type of anomaly (e.g., "Volume Surge", "1-Min Spike").
- The list indicates if the anomaly is suspected to be news-related (e.g, "big exchange like Binance listing").

ID: US-006
Title: Create a Custom Alert
Description: As a trader, I want to create a custom alert for an asset based on a combination of trend and anomaly conditions so I can be notified of specific setups.
Acceptance Criteria:
- A user can access an alert creation form.
- The user can select an asset and a timeframe.
- The user can define conditions based on MA Fit Score, MA family, fibonacci % reclaim or anomaly type.
- The user can choose the delivery method (WebPush, webhook).
- The user can save the alert.

ID: US-007
Title: Receive an Alert
Description: As a trader, I want to receive a real-time alert with a clear explanation of why it was triggered when my conditions are met.
Acceptance Criteria:
- An alert is delivered to the user's chosen channel (Telegram, WebPush, webhook) when its conditions are met.
- The alert message contains the asset, timeframe, and triggering condition.
- The alert includes the MA Fit Score, stability status, and a short GenAI-powered explainer of the setup.

ID: US-008
Title: Use Natural Language to Query
Description: As a user, I want to type a query in plain English, like "show me stable trends on the 1h timeframe," to filter the asset list without using manual controls.
Acceptance Criteria:
- A search or query bar is available in the UI.
- The user can type a query in natural language.
- The system correctly parses the query and applies the corresponding filters to the asset list.
- The system provides suggestions or "chips" to help the user build a valid query.

ID: US-009
Title: View the Macro Dashboard
Description: As a user, I want to view a simple macro dashboard to quickly gauge the overall market sentiment and volatility.
Acceptance Criteria:
- A section of the UI is dedicated to the Macro Dashboard.
- It displays the current risk sentiment (risk-on/neutral/risk-off).
- It shows volatility regime indicators for BTC and ETH.
- It flags upcoming major economic events.

## 6. Success Metrics
- Performance: Users can identify 1-3 potential trading setups within 60 seconds of using the tool.
- MA Utility: At least 80% of 'Compare MA' queries return an actionable verdict (i.e., one is clearly better or the difference is statistically insignificant).
- Stability: At least 85% of the top-rated MA families maintain their top-rated position across rolling time windows.
- GenAI Accuracy: The NLP to data query translation achieves at least 95% accuracy.
- User Activation: Achieve a Day 7 activation rate of 40% or higher, where activation is defined as a user setting up at least one alert and using the 'Compare MAs' tool at least once.
- Engagement: At least 50% of triggered alerts are opened to view the GenAI explainer, and at least 60% of data queries are initiated via the natural language/builder interface.
- Cost Control: LLM costs are maintained at or below the defined budget of $X per 1,000 user sessions.
- Reliability: The system achieves 99.5% uptime for real-time data processing.