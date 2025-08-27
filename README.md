Intel Asia-Pacific: The Catch & Win Campaign

📌 Project Overview

This project analyzes Intel Asia-Pacific’s Catch & Win Campaign, which aimed to increase awareness and desirability of Ultrabooks across six Asia-Pacific markets (Indonesia, South Korea, Malaysia, Pakistan, the Philippines, and Singapore).

Intel invested $95,000 into Facebook advertising (Marketplace Ads, Premium Ads, and Mobile Ads), but executives needed to ensure the budget was optimized for maximum click-throughs and impressions under real-world constraints.

Our team built a linear programming optimization model in Excel to reallocate ad spend strategically and provide actionable recommendations
.

🔎 Business Problem

Challenge: Intel’s agency recommended a budget split that might not maximize engagement, especially with the uncertainty of Facebook Mobile Ads (new at the time).

Constraints:

A 9% agency fee reduces usable budget to $86,450.

Each ad type and country combination must remain between 75%–125% of the original plan.

No oversaturation in any one market.

Objective: Maximize total click-throughs (CTRs) while ensuring impressions remain balanced across ad types and geographies
.

🛠️ Optimization Model
Objective Function
Maximize Total Click-Throughs
=
∑
𝑖
[
(
𝐶
𝑇
𝑅
𝑀
𝑎
𝑟
𝑘
𝑒
𝑡
𝑝
𝑙
𝑎
𝑐
𝑒
×
𝐼
𝑚
𝑝
𝑟
𝑒
𝑠
𝑠
𝑖
𝑜
𝑛
𝑠
𝑀
𝑎
𝑟
𝑘
𝑒
𝑡
𝑝
𝑙
𝑎
𝑐
𝑒
)
+
(
𝐶
𝑇
𝑅
𝑃
𝑟
𝑒
𝑚
𝑖
𝑢
𝑚
×
𝐼
𝑚
𝑝
𝑟
𝑒
𝑠
𝑠
𝑖
𝑜
𝑛
𝑠
𝑃
𝑟
𝑒
𝑚
𝑖
𝑢
𝑚
)
+
(
𝐶
𝑇
𝑅
𝑀
𝑜
𝑏
𝑖
𝑙
𝑒
×
𝐼
𝑚
𝑝
𝑟
𝑒
𝑠
𝑠
𝑖
𝑜
𝑛
𝑠
𝑀
𝑜
𝑏
𝑖
𝑙
𝑒
)
+
(
𝑆
𝑜
𝑐
𝑖
𝑎
𝑙
𝑀
𝑢
𝑙
𝑡
𝑖
𝑝
𝑙
𝑖
𝑒
𝑟
𝑠
×
𝐶
𝑇
𝑅
𝑆
𝑜
𝑐
𝑖
𝑎
𝑙
)
]
Maximize Total Click-Throughs=
i
∑
	​

[(CTR
Marketplace
	​

×Impressions
Marketplace
	​

)+(CTR
Premium
	​

×Impressions
Premium
	​

)+(CTR
Mobile
	​

×Impressions
Mobile
	​

)+(SocialMultipliers×CTR
Social
	​

)]

Decision Variables: Number of impressions purchased by ad type (Marketplace, Premium, Mobile) and country (6 total).

Scenarios Tested:

Original Plan (Marketplace + Premium).

Optimized Plan with Mobile Ads included.

Balanced allocation of Mobile Ads by Facebook penetration rates in each country.

📊 Results & Insights

Scenario 1 (Original Plan): Premium Ads performed better than Marketplace Ads, but missed opportunities existed.

Scenario 2 (With Mobile Ads): Including Mobile Ads increased click-throughs significantly, leveraging Facebook’s new mobile reach.

Scenario 3 (Balanced Mobile Ads): Allocating impressions by smartphone/Facebook user ratios maximized efficiency across markets, avoiding oversaturation
.

💡 Recommendations

Shift Budget Toward Premium & Mobile Ads

These ads achieved higher CTRs due to social multipliers (virality).

Marketplace Ads should be reduced to free budget for more impactful placements.

Country-Level Optimization

Allocate impressions proportionally to mobile adoption rates in each market (e.g., South Korea’s high penetration vs. emerging markets).

Scenario Testing for Future Campaigns

Intel should adopt optimization-driven budget planning for all ad campaigns.

Using LP models allows testing multiple ad mixes before execution.

🗂️ Deliverables

A2_Assignment_MBAN2_Team7.pptx – Final presentation slides.

BO_MBAN2_team7.xlsx – Excel Solver optimization model with scenarios.

README.md – This project overview (this file).

🚀 Key Takeaways

Linear programming (LP) provided quantifiable evidence to reallocate Intel’s budget more effectively.

Including Mobile Ads, despite limited prior data, proved valuable in maximizing engagement.

The project demonstrates how optimization techniques can support data-driven marketing strategies and improve ROI
