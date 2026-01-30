# PropertyIQ - AI Deal Analyzer for UK Property Investment

**Intelligent property deal analysis with confidence-driven scoring across BRR, flip, and HMO strategies.**

Built at [Hackathon Name] | Challenge Tracks: Property Price Prediction + Visualization + Spatial Analysis

---

## The Problem

Active property investors analyze 100+ properties to find 1 good deal. The process is:
- **Time-intensive:** 20+ hours per week manually comparing properties
- **Uncertain:** Hard to know if valuations are trustworthy
- **Strategy-blind:** Generic tools don't understand BRR vs flip vs HMO investment logic

Existing tools (Zoopla, Rightmove, Property Filter) are search engines, not investment analysts.

---

## What PropertyIQ Does

PropertyIQ analyzes properties and tells you:
1. **Is this a good deal?** (Deal score 0-10 across multiple strategies)
2. **What's it worth?** (ARV with confidence range: £325k ± £20k, confidence: HIGH)
3. **Why?** (AI explanation of value drivers and risk flags)
4. **What could go wrong?** (Transparent risk assessment)

### Key Features

**Multi-Strategy Scoring**
- **BRR (Buy-Refurb-Refinance):** Rental yield + refinance potential + cash flow analysis
- **Flip:** ARV uplift potential + time-to-sell + transaction cost modeling
- **HMO (House in Multiple Occupation):** Room-by-room yield + licensing zone detection

**Confidence-Driven Analysis**
- Not just a number - we tell you **how confident** we are
- Confidence degrades with: sparse comps, old data, high variance, missing property details
- Deal scores adjust for uncertainty (high upside + low confidence = risky)

**Spatial Intelligence**
- Comp selection weighted by distance (200m >> 2km)
- Micro-market detection (street-level price differences)
- Amenity analysis via OpenStreetMap (schools, transport, crime)
- Neighborhood trend detection (gentrification signals)

**Human-in-the-Loop Curation**
- Review top 10 comparable sales
- Keep/reject comps with instant recalculation
- See baseline vs curated estimates side-by-side
- Prevents cherry-picking (confidence penalties for removing good comps)

**Explainable AI**
- Plain-English explanations of comp selection
- Value driver breakdown ("Strong rental demand: proximity to university")
- Risk flags ("Only 3 comps in 12 months - thin market")
- What-if scenarios

---

## How It Works

### 1. Candidate Retrieval (Spatial + Temporal Filtering)

Pull 20-30 candidate sales within:
- Radius: 0.5-2km (adaptive)
- Recency: 24 months (widen if needed)
- Property type match (with fallback logic)

### 2. Intelligent Comp Scoring

Each comparable gets a similarity score (0-1) based on:
- **Distance penalty** (closer = better)
- **Time decay** (recent = better)
- **Size similarity** (sqm match preferred, beds secondary)
- **Property type match** (exact > similar > fallback)
- **Outlier penalty** (extreme £/sqm penalized)

Algorithm surfaces:
- Top 10 candidates for user review
- Top 5-8 selected comps for baseline estimate

### 3. Multi-Strategy Analysis

**BRR Strategy:**
