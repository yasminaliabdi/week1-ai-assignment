# AI Use-Case Brief: Predicting Crop Failure for Smallholder Farmers

## The Problem
- Smallholder farmers in Kenya lose a large share of their harvest to drought, pests, and disease.
- It affects rural families who depend on one or two harvests per year for income and food.
- By the time damage is visible, it is often too late to act.

## The Prediction
- The AI would predict the risk level (low / medium / high) that a given farm plot will suffer significant crop loss in the coming season.
- It would also flag which factor (e.g., low rainfall, pest pressure) is driving the risk, so farmers can act early.

## The Data
- Weather data: rainfall, temperature, humidity — from national meteorological agencies or open datasets (e.g., NASA POWER).
- Soil data: soil type, pH, moisture — from agricultural extension services.
- Historical yield/loss records: past harvest outcomes per region — from ministries of agriculture or NGOs.
- Farmer-reported data: crop type, planting date, pest sightings — collected via mobile app or SMS.

## The Paradigm
- Supervised learning — classification.
- Why: historical records have known outcomes (crop lost vs. not lost), so we train on labeled examples. The output is a discrete risk category (low/medium/high), which makes it classification rather than regression.

## The Risks
- Unfairness / bias: if historical data mostly comes from well-connected regions, the model may perform poorly for remote or poorer farmers, widening inequality.
- One way it could go wrong: a false "low risk" prediction could lead a farmer to skip protective measures and lose their harvest.
