# Pet House Puzzle Gemini: Turning 60 Seconds into Care for PetFinder.my

> **Quick Links**
> - 🎮 **Live Interactive Demo (HTML):** [Play Pet House Puzzle Gemini](./pet_house_puzzle_gemini.html)
> - 📄 **Presentation Slides (PDF):** [View/Download PDF Deck](./Pet_House_Puzzle_Gemini_Presentation.pdf)
> - 🎥 **Demo Video (YouTube):** [Watch Walkthrough Video](https://www.youtube.com/watch?v=YOUTUBE_ID)

[![Demo Video Thumbnail](https://img.youtube.com/vi/YOUTUBE_ID/0.jpg)](https://www.youtube.com/watch?v=YOUTUBE_ID)

## 1. Current Diagnosis: Assets, Bottlenecks & Solution

> **Key Takeaway:** A 60-second EN/BM jigsaw pairs a client-side fair recommender with **Gemini API backdrop expansion** to turn non-adopting visits into verified animal care—without altering PetFinder.my’s existing website or database.

![Figure 1: End-to-End Architecture & Care Loop](assets/charts/fig00_executive_overview.png)
*Figure 1 — End-to-End Loop: Fair pet selection leads into a 60-second room puzzle and direct care support.*

| Dimension | Baseline & Bottleneck | Solution |
| :--- | :--- | :--- |
| **Platform Scale** | **230k+** listings · **89k+** adoptions · **500k/mo** visitors · **28k+** rescuers | Add-on EN/BM browser widget requiring no core platform rebuild |
| **1. Visitor Conversion** | Most visitors cannot adopt today, leaving static *"Donate Now"* links untapped | **60s jigsaw + cached Gemini backdrop expansion** turning visits into optional care support |
| **2. Adoption Skew** | **28.0%** wait `>100d`; adults, mixed dogs, and solid black cats fall behind | **Client-side logistic regression model** prioritizes overlooked pets across rescuers |

---

## 2. Hypotheses, Data Analysis & Fair Sampling

> **Key Takeaway:** Auditing `14,993` listings separates shelter-policy artifacts from real discovery gaps, then shows a lightweight logistic regression model can rebalance exposure without extra server infrastructure.

Local shelter rules often look like adopter bias in raw data—for example, SPCA Selangor [1] and SPCA Penang [2] rehome young pets intact and sterilize lingering adults. Isolating single-pet listings (`n = 11,565`) uncovered three core signals:

| Hypothesis | Key Finding *(Single-Pet)* | Design Rule |
| :--- | :--- | :--- |
| **H1. Age & Breed Lag** | Adults (**4.02×**) and mixed dogs (**5.33×**) wait significantly longer | Prioritize in fair recommendations |
| **H2. Coat Visibility** | Solid black cats (**1.72×**) linger even after lighting controls (**1.41×**) | Expand dim backdrops with Gemini |
| **H3. Policy Artifacts** | Sterilized pets (**1.56–1.99×**) and 6+ batches (**37.3%**) reflect shelter workflow | Train on single-pet listings grouped by rescuer |

![Figure 2: Adoption Skew Across PetFinder.my Listings (2018–2019)](assets/charts/fig14_malaysia_popularity_skew.png)
*Figure 2 — Long-Tail Skew: Older pets, mixed dogs, and solid black cats wait far longer for adoption.*

### Fair-Exposure Modeling & Simulation

A lightweight logistic regression model (grouped by rescuer, **0.73 ROC-AUC**) predicts long-stay risk directly in the browser. Capping any single rescuer at **2%** exposure ensures smaller rescuers are also seen:

| Recommendation Policy *(100k Simulated Sessions)* | Overlooked Pets Shown | Days Saved | Capacity Lift |
| :--- | :---: | :---: | :---: |
| 1. Popularity Bias *(Baseline)* | 21.9% | 11,379 | — |
| 2. Random Selection | 50.0% | 18,981 | +34.3% |
| 3. Long-Stay Scoring | 73.0% | 23,551 | +55.3% |
| **4. Long-Stay + 2% Rescuer Cap** | **93.0%** | **23,883** | **+56.2%** |

![Figure 3: Fair-Sampling Exposure & Care-Capacity Simulation](assets/charts/fig15_ml_sampling_cost_simulation_v2.png)
*Figure 3 — Fair-Sampling Lift: Rebalancing exposure directs attention to overlooked pets and expands shelter care capacity.*

**Conclusion:** Fair ranking pinpoints who is overlooked; Section 3 adds **Gemini backdrop expansion** and a 60-second puzzle to turn attention into action.

---

## 3. Proposed Solution: Pet House Puzzle Gemini (60-Second User Experience)

> **Key Takeaway:** Replacing a cold *"Donate Now"* wall with four gentle steps of indirect interaction—meeting a pet, creating their warm room, solving a puzzle, and giving comfortably—grows both attention and support.

![Figure 4: First Encounter — Meeting an Overlooked Pet & Creating Their Warm Home](assets/charts/ux_flow_1_discovery_transform.png)
*Figure 4 — Meet & Imagine: Visitors encounter a long-waiting pet up close and gently picture them in a warm, sunlit home.*

![Figure 5: Joyful Interaction — Solving the Pet’s 60-Second Room Puzzle](assets/charts/ux_flow_2_jigsaw_play.png)
*Figure 5 — Play & Connect: Piece by piece, a brief 60-second puzzle turns passive browsing into a shared, joyful moment with the pet.*

![Figure 6: Natural Generosity — Comfortable Giving & Equal Community Sharing](assets/charts/ux_flow_3_support_community.png)
*Figure 6 — Care & Share: After finishing the puzzle, visitors support shelter care or share the pet’s story comfortably—without pressure or hierarchy.*

Instead of asking visitors to click a lonely *"Donate Now"* button right away, the game builds four gentle steps of indirect interaction with an overlooked pet—deepening attention first so donations follow naturally:

| UX Journey Step | Indirect Interaction & UI Design | How It Grows Attention & Giving |
| :--- | :--- | :--- |
| **1. Meet an Overlooked Pet** | EN/BM switch, fair pet picker, and local photo upload | Surfaces long-waiting pets in seconds instead of hiding them in long lists |
| **2. Create Their Warm Backdrop** | Gemini expands only the room around the unchanged pet | Lets visitors imagine the pet in a real home (+85% giving lift) [3][4] |
| **3. Solve the 12-Piece Puzzle** | Simple drag-or-tap board with Picture and Hint tools | Turns passive scrolling into active, personal engagement under 60s |
| **4. Donate & Share Comfortably** | Calm `RM` input (`RM 0` default) showing care days + equal gallery | Converts interest into dignified giving and effortless WhatsApp sharing |

---

## 4. What Changes in Practice: Shelter Impact, Tech Costs & Safeguards

> **Key Takeaway:** Faster adoption lets shelters rescue more animals within the same budget, image caching keeps AI bills tiny in production, and automatic safeguards protect both donors and operators.

Section 4 answers two practical questions behind **Figure 1**: *does this actually help shelters financially, and does running the Gemini API cost more than it brings in?*

### 1) What Changes for Shelters? (More Lives Saved on the Same Budget)
In crowded Malaysian shelters [5], when one dog or cat is adopted, a waiting stray takes that kennel right away—so fixed rent and staff wages do not go down. Instead, faster rehoming means **the exact same shelter budget can rescue and care for more animals over a year** (what Figure 1 calls the modeled **+56%** care-capacity lift).

### 2) What Does It Cost to Run? (Why Figure 1 Shows `~$14/mo` in Modeling)
Our competition prototype uses pre-generated sample scenes so it runs at no AI cost. In a live rollout, pet recommendations run directly in the visitor's browser and standard web hosting stays minimal (`~$0.50/mo`). Only generating a **brand-new Gemini room backdrop** costs money (`~$0.03` per uncached image)—and once generated, **caching** reuses that backdrop for future visitors at no extra AI charge.

For example, across **1,000 monthly active users** (`~1,500` puzzle sessions), if `70%` of scenes are served from cache, only `~450` fresh Gemini calls are needed (`~$13.50` + `$0.50` hosting = **`~$14/mo`**). At typical RM 15–20 gifts, just **4–5 supporters per month** cover that entire bill:

| Modeled Scenario *(1,000 MAU · 1,500 Sessions)* | Est. Tech Cost | Est. Shelter Support | Practical Meaning |
| :--- | :---: | :---: | :--- |
| **Conservative (`50%` Cache)** | ~$23/mo | ~$59/mo | Still generates net support even under pessimistic assumptions |
| **Base (`70%` Cache)** | **~$14/mo** | **~$479/mo** | **Covers full tech cost with 4–5 supporters** *(Figure 1)* |
| **High Reuse (`85%` Cache)** | ~$7/mo | ~$479/mo | Costs fall further as popular warm-home themes are reused |

### 3) Safeguards
- **Verified Payouts:** Donations settle directly to registered shelters and verified clinics, never personal accounts.
- **Budget Fallback:** If pilot AI spend exceeds budget limits, Gemini calls pause automatically and original pet photos keep the puzzle running.

---

## References

1. SPCA Selangor — Adoption Policy & Process: https://www.spca.org.my/what-you-can-do-to-help/adopt/
2. SPCA Penang — Adoption & Sterilization Guidelines: https://spca-penang.net/lovable-cats/
3. Cryder, C. E., Loewenstein, G., & Scheines, R. (2013). *The Donor is in the Details.* Organizational Behavior and Human Decision Processes (OBHDP): https://www.cmu.edu/dietrich/sds/docs/loewenstein/DonorInDetails.pdf
4. *The Star* (2022). *Dog Talk: Making furever partnerships (My Forever Doggo).* https://www.thestar.com.my/lifestyle/living/dog-talk/2022/06/26/dog-talk-making-furever-partnerships
5. *Free Malaysia Today* (2026). *MDDB’s 400 dogs face an uncertain future as funds dry up.* https://www.freemalaysiatoday.com/category/leisure/2026/10/14/mddbs-400-dogs-face-an-uncertain-future-as-funds-dry-up
