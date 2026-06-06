# AI Feature Proposal: Waitlist Confirmation Probability Predictor

This proposal outlines a machine learning solution to address waitlist confirmation uncertainty, helping passengers make informed travel decisions without causing system performance issues during peak hours.

---

## 1. Problem It Solves (Traceability: P5 & General Ticket Status)
Waitlisted passengers suffer from high anxiety and uncertainty regarding whether their tickets will be confirmed before chart preparation. This leads to:
* **Booking Churn:** Users book multiple backup tickets on different trains, locking up inventory that is later cancelled.
* **Accidental Cancellations:** Users cancel tickets prematurely out of fear, only for the waitlist to have confirmed later.
* **Poor Vikalp Adoption:** Users do not opt for Vikalp because they cannot estimate if their primary waitlisted ticket has a high or low chance of confirmation.

## 2. Model & API Choice: Custom LightGBM Classifier on Google Vertex AI
We choose a custom **LightGBM (Light Gradient Boosting Machine)** tabular classification model over a Generative AI Large Language Model (like GPT-4 or Gemini).

### Why LightGBM?
1. **Low Latency Budget:** IRCTC handles millions of queries. An LLM API takes 800ms–2000ms and costs substantial API fees. A LightGBM model runs inference in **under 15 milliseconds** and can be compiled into high-performance C++ or served via ONNX runtime, using negligible CPU/Memory.
2. **Tabular Data Specialization:** Waitlist confirmation is a tabular math problem. Gradient boosted decision trees consistently outperform neural networks and LLMs on structured tabular data.
3. **Infrastructure:** The model is deployed on **Google Vertex AI Endpoint** with auto-scaling, allowing it to scale up to 50,000 requests per second during peak hours.

## 3. Training and Input Data
The model requires historical data from the **CRIS (Center for Railway Information Systems)** database.

### Input Features:
* **Train Profile:** Train Number, Source, Destination, Run Day.
* **Ticket Class & Quota:** Class (SL, 3A, 2A, 1A), Quota (General, Tatkal, Ladies).
* **Time Context:** Days until departure (booking date vs. journey date), Month of year, Day of week.
* **Rush/Seasonality Index:** Holiday flag (Diwali, Eid, Christmas, school vacations).
* **Queue Dynamics:**
  - `booking_waitlist_no`: Waitlist position at the time of booking.
  - `current_waitlist_no`: Active waitlist position at query time.
  - Rate of waitlist movement over the last 24 hours.
* **Historical Confirmation Rate:** Percentage of tickets with similar waitlist numbers that historically confirmed on this specific train-route-class combination over the past 5 years.

## 4. Output Presentation (User Interface Integration)
The prediction is integrated into the PNR status details screen and the train search results list.

```
PNR STATUS SCREEN WITH INTEGRATED AI PREDICTOR (Mobile View)
┌────────────────────────────────────────┐
│ PNR: 4321987654 | Status: WL 12        │
├────────────────────────────────────────┤
│ 🚂 Train: 12622 Tamil Nadu Express     │
│ 🎫 Class: 3 AC (3A) | Date: 2026-06-10 │
├────────────────────────────────────────┤
│  WAITLIST STATUS                       │
│  Current Position: WL 12               │
│                                        │
│  🤖 AI CONFIRMATION PROBABILITY:        │
│  ┌──────────────────────────────────┐  │
│  │  🟩 88% CONFIRMATION CHANCE      │  │
│  │  Status: HIGH PROBABILITY        │  │
│  └──────────────────────────────────┘  │
│                                        │
│  💡 Recommendation: This ticket is     │
│     highly likely to confirm. No backup│
│     booking is needed.                 │
└────────────────────────────────────────┘
```
**Visual Indicators:**
* **Green Badge (>= 75%):** "HIGH PROBABILITY". Accompanied by recommendation to wait for confirmation.
* **Orange Badge (40% - 74%):** "MEDIUM PROBABILITY". Accompanied by advice: *"We suggest opting for Vikalp to secure alternate trains."*
* **Red Badge (< 40%):** "LOW PROBABILITY". Accompanied by advice: *"Low chance of confirmation. Please check alternative available trains below."*

## 5. Fallback When AI Fails or is Uncertain
To ensure system stability, the AI feature includes a three-tiered fallback mechanism:

1. **Network Outage / High Latency Fail-Safe:** If the Vertex AI prediction endpoint takes longer than **50 milliseconds** to respond, the API gateway aborts the call. The frontend UI displays the standard PNR waitlist status cleanly without the AI prediction badge, avoiding screen freezing.
2. **Data Insufficiency / Low Confidence Fallback:** If the model's probability distribution has high uncertainty (e.g. prediction entropy is high because it is a new train route with no historical data), the UI displays: *"Confirmation probability unavailable for this new train route."*
3. **Hard-coded Rule Override (Safety Valve):** If the waitlist number is mathematically impossible to confirm (e.g., Current status is WL 250 on 3AC class with 2 days left), the system overrides the ML model and sets the status to *"Low Probability"* directly, preventing false positive errors.
