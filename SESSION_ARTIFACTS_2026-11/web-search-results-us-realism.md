# Web Search Results — US Realism Batch (2026-11-26)

## Run header

Two research runs, both on agent type **research**, model **gemini-4-hydrogen**, reasoning **medium**.

| Run | Queue items | Cluster |
|---|---|---|
| Run 1 | 1–2 | Gold / pawn cluster |
| Run 2 | 3–5, 9–10 | US federal / medicine / Ohio cluster |

Items **6–8 (Swiss)** were deferred to a separate session by author order.

---

# RUN 1 — Items 1–2 (Gold / Pawn Cluster)

## QUESTION 1 — US Pawn Shops, Logging, LeadsOnline, and Structuring

**Verdict: NEEDS-ADJUSTMENT**

**Factual Findings:**
* **Legitimacy & State/Local Logging (ID, Thumbprint, Holds):** US pawn shops and secondhand precious-metals buyers operate as state- and locally licensed businesses, with transaction logging governed primarily by state statute rather than federal law. Standard requirements include government-issued photo ID, seller demographics, itemized metal type/weight/purity, and—in many major jurisdictions—a **thumbprint/fingerprint** (e.g., Florida requires a right thumbprint under Fla. Stat. § 539.001(8)(b)3; Arizona requires a fingerprint under A.R.S. § 44-1625(C)(9)). States also impose mandatory **police hold periods** before purchased gold can be melted or resold—for example, **30 calendar days** in Florida (Fla. Stat. § 539.001(9)(c)) and **20 days** for outright purchases in Arizona (A.R.S. § 44-1624(F)).
* **LeadsOnline (Mandatory vs. Opt-In):** LeadsOnline is a private investigative platform aggregating 1.2+ billion transaction records from pawn shops, secondhand dealers, and scrap yards across all 50 states via nightly uploads ([https://leadsonline.com/leads.html](https://leadsonline.com/leads.html)). Whether reporting is **mandatory or opt-in** depends on jurisdiction: where state or municipal law requires electronic reporting to a law-enforcement-designated system (e.g., Fla. Stat. § 539.001(9)(b); A.R.S. § 44-1625(A)), participation in LeadsOnline (or a state portal) is legally mandatory; where no electronic mandate exists, it is voluntary/opt-in.
* **Refusing Weird Gold vs. On-the-Spot Filing:** Under federal Bank Secrecy Act rules, state-licensed pawnbrokers engaged in pawn transactions are **exempt** from FinCEN's precious-metals AML program requirement (31 CFR § 1027.100(b)(2)(ii)), and **neither pawnbrokers nor precious-metals dealers have a mandatory federal Suspicious Activity Report (SAR) filing requirement** (31 CFR Part 1027, Subpart C reserves §§ 1027.310–1027.320). Non-pawn dealers buying/selling >$50,000/year from the public must maintain a written AML program to identify and *refuse* suspicious transactions (31 CFR § 1027.210(b)(1)(ii)). Practically, a counter buyer encountering weird-but-not-obviously-stolen gold simply **refuses the transaction** and moves on—there is no automatic on-the-spot police report or SAR.
* **Structuring & ~1x/Month Across 6 Shops:** Federal IRS/FinCEN Form 8300 (reporting >$10,000 in cash in a single or related transaction within 15 days) and the anti-structuring statute (31 U.S.C. § 5324(b)) apply to **cash *received*** in a trade or business (31 CFR § 1010.330(a)(1); IRS Form 8300 Reference Guide). Thus:
  * A **$20,000 cash purchase** of medical supplies *does* trigger a mandatory Form 8300 (or electronic vendor/card/bank trail if non-cash), making a rapid law-enforcement trace plausible.
  * Conversely, **selling gold to pawn shops for cash** does *not* trigger Form 8300 because the shop is paying cash out, not receiving it. Selling unserialized gold once a month across ~6 shops will not trigger an automated federal structuring alert. However, **LeadsOnline** explicitly tracks seller IDs across multiple locations and jurisdictions to surface repeat, high-volume selling patterns ([https://leadsonline.com/leads.html](https://leadsonline.com/leads.html))—which becomes visible once an investigator queries the seller's name/ID.

**Minimum Adjustment:** Do not rely on a federal BSA/Form 8300 "structuring" tripwire for the gold sales themselves. Instead, have an investigator (prompted by the medical-supply lead or another predicate tip) run the character's name/ID in **LeadsOnline**, which immediately surfaces the cross-shop pattern—1x/month unserialized 24k-then-18k sales across all ~6 reporting shops.

---

## QUESTION 2 — Counter XRF Guns vs. Lab Provenance Assays

**Verdict: NEEDS-ADJUSTMENT**

**Factual Findings:**
* **What Counter XRF Actually Reports:** Handheld and benchtop XRF analyzers at pawn/gold-buying counters (e.g., SciAps X-5 or PowerHouse PM, 40 kV X-ray tube with silicon drift detector) perform non-destructive **surface** analysis in 1–10 seconds, reporting **gold karat/fineness** and **major/minor alloying elements** (Au, Ag, Cu, Zn, Pd, Pt, Rh, Ru, Ir) ([https://sciaps.com/industries/precious-metals](https://sciaps.com/industries/precious-metals); [https://sciaps.com/products/x-5](https://sciaps.com/products/x-5)). Routine counter XRF **does** reliably capture and log the purity/karat numbers—meaning the early 24k records and the mid-summer shift from 24k to ~18k (with added Cu/Ag/Zn) are completely plausible from counter data.
* **Why Counter XRF Cannot Detect a "Foreign Trace-Element Signature":**
  1. **Sensitivity & Depth Limits:** Counter XRF is an energy-dispersive surface technique; typical handheld/portable XRF detection limits sit in the **parts-per-million to 0.01–0.1% range** depending on element and count time (e.g., 5–25 ppm only in multi-minute 80 kV benchtop REE runs, and coarser in 1–10 second counter karating) ([https://sciaps.com/products/powerhouse-x](https://sciaps.com/products/powerhouse-x); [https://en.wikipedia.org/wiki/X-ray_fluorescence](https://en.wikipedia.org/wiki/X-ray_fluorescence)). In **24k (99.9%+) gold**, residual impurities sit at low-ppm to ppb levels below routine counter XRF capability, and counter software has **no database** of "normal US scrap/bullion stock" against which to flag an anomaly.
  2. **Lab Requirement for Provenance:** Peer-reviewed gold-provenance studies demonstrate that even standard elemental concentrations are often insufficient to establish geological origin; forensic/archaeometric sourcing requires **multi-element trace/ultra-trace analysis by LA-ICP-MS** (Laser Ablation Inductively Coupled Plasma Mass Spectrometry) paired with **multi-isotope ratios (Pb, Cu, Fe, Ag) via MC-ICP-MS**, which achieves **parts-per-quadrillion to ppm** sensitivity across the periodic table ([https://pmc.ncbi.nlm.nih.gov/articles/PMC13411878/](https://pmc.ncbi.nlm.nih.gov/articles/PMC13411878/); [https://pmc.ncbi.nlm.nih.gov/articles/PMC6882877/](https://pmc.ncbi.nlm.nih.gov/articles/PMC6882877/); [https://en.wikipedia.org/wiki/Inductively_coupled_plasma_mass_spectrometry](https://en.wikipedia.org/wiki/Inductively_coupled_plasma_mass_spectrometry)).
* **Who Would Run a Lab Assay and Why:** Two plausible real-world paths exist:
  1. **Law Enforcement / Federal Forensic Lab (FBI, HSI/CBP, or contracted geochemistry lab):** Once the LeadsOnline pattern and medical-supply trace put the character under investigation, investigators seize unmelted gold bars/scrap **still in the shops' 20–30 day statutory hold** (Fla. Stat. § 539.001(9)(c)) and submit a sample for **LA-ICP-MS / MC-ICP-MS** to test origin.
  2. **Commercial Refiner:** After the hold period expires, pawn shops sell scrap to a regional/national refiner, which assays incoming lots (fire assay / ICP) before pouring good-delivery bars—though a refiner only flags unusual impurities (e.g., refractory metals, Cd, Hg, or PGEs) if they affect refining/settlement, not to check national origin.

**Minimum Adjustment:** Split the "tripwire" into two clean steps: (1) counter **XRF** at the shops logs only **karat and major alloy metals**, establishing the 24k-to-18k shift in LeadsOnline; (2) the **"foreign trace-element/isotopic signature"** is discovered *after* investigators seize a still-held piece from one of the shops and send it to a **forensic/geochemistry lab for ICP-MS (LA-ICP-MS / isotope) analysis**.

---

# RUN 2 — Items 3–5, 9–10 (US Federal / Medicine / Ohio Cluster)

## QUESTION 3: Structuring Realism & Multi-Agency SAR Correlation

**1. Verdict: NEEDS-ADJUSTMENT** (specifically on the "weeks after a visible spike" timeline and dollar-threshold assumptions unless a predicate/existing target is already present).

**2. Factual Findings:**
* **Who files SARs and what triggers them:** Banks must file a Suspicious Activity Report (SAR) with FinCEN for any transaction involving or aggregating at least **$5,000** if the bank knows, suspects, or has reason to suspect the funds derive from illegal activity, are designed to evade Bank Secrecy Act (BSA) reporting (including structuring), or have no apparent lawful purpose (31 CFR § 1020.320(a)(2)). Structuring currency transactions across one or more financial institutions on one or more days to evade Currency Transaction Reports ($10,000+) or other BSA rules is a federal felony (31 U.S.C. § 5324(a)(3); IRS IRM 4.26.13.3.1).
* **Filing timeline:** A bank has up to **30 calendar days** after initial detection to file a SAR (extendable to **60 calendar days** if no suspect is identified), though ongoing schemes requiring immediate attention trigger immediate telephone notification to law enforcement (31 CFR § 1020.320(b)(3)).
* **How a task force correlates across accounts:** Individual banks generally cannot see deposits at *other* institutions, so each bank's automated AML monitoring flags sub-$10,000 patterns at its own institution and files separate SARs into FinCEN's centralized BSA database. Multi-agency **Suspicious Activity Report Review Teams (SAR-RTs)**—led by the U.S. Attorney's Office in each judicial district with IRS Criminal Investigation (IRS-CI) BSA coordinators and local/federal investigators—meet periodically to review SARs and refer cases, while **Financial Crimes Task Forces (FCTFs)** and MOU-authorized agencies query FinCEN's BSA database directly by name, SSN/TIN, address, or phone to link SARs across banks (IRS IRM 9.4.13.8; FinCEN Law Enforcement Support [https://www.fincen.gov/resources/law-enforcement/support-law-enforcement](https://www.fincen.gov/resources/law-enforcement/support-law-enforcement)).
* **Volume/dollar thresholds:** Under IRS-CI's standard SAR-RT review criteria, teams generally prioritize either a single BSA/structuring SAR of **$200,000 or more** or **four or more SARs in a 12-month period totaling $250,000 or more** on a single subject or related entity, unless a Special Agent in Charge sets a lower local threshold (IRS IRM 9.4.13.8.1).

**3. Minimum Change to Restore Plausibility:** Keep the **"weeks after a visible spike"** timeline *only* by explicitly tying it to an existing predicate query (e.g., the LeadsOnline/gold-sale tip or another alert prompts an investigator to run a FinCEN BSA query, which immediately pulls recently filed SARs) or by having one bank's compliance team flag an acute spike early (within 1–2 weeks) and contact law enforcement directly. Without an existing predicate or a >$200k/$250k spike, cold-start SAR-RT correlation typically takes **1–3+ months**.

---

## QUESTION 4: $20,000 Bulk Medical-Supply Purchase Trail

**1. Verdict: NEEDS-ADJUSTMENT**

**2. Factual Findings:**
* **IRS Form 8300 (cash purchases):** Any trade or business receiving more than **$10,000 in cash** in one transaction or related transactions must file Form 8300 (26 U.S.C. § 6050I(a)). Businesses required to file 10 or more other information returns per year must e-file Form 8300 via FinCEN's BSA E-Filing System, which indexes the record in FinCEN/TECS/CBRS for law enforcement with BSA access (IRS Form 8300 Guide; IRS IRM 9.5.5.6.1). Crucially, however, the vendor has **15 days after the transaction** to file Form 8300 (IRS Form 8300 Guide).
* **Controlled substances vs. non-controlled medical supplies:** DEA-registered distributors must verify a buyer's DEA registration before distributing controlled substances and report suspicious orders (unusual size, pattern, or frequency) to the DEA (21 U.S.C. § 832(a); 21 CFR § 1301.74(a)-(b)). However, those DEA suspicious-order rules apply **only to controlled substances** (and regulated List I chemicals), **not** to general non-controlled medical supplies (bandages, sutures, IV kits, non-controlled consumables).
* **Timeline ("within days"):** Shortest realistic timeline is **same day to a few days** *only if* (a) the distributor's compliance/sales desk flags an unusual $20k cash or unverified-individual bulk order and voluntarily tips off local police/FBI, or (b) law enforcement already has a predicate target and subpoenas/contacts the vendor. Longest/routine timeline via Form 8300 alone is **15+ days** just for filing, plus additional weeks before an unflagged Form 8300 is surfaced in a BSA query.

**3. Minimum Change to Restore Plausibility:** If the purchase is **non-controlled** medical supplies and discovered **"within days,"** attribute the fast discovery to either (a) the distributor's compliance/fraud desk calling in a suspicious bulk cash/uncredentialed-buyer order, or (b) an existing investigation's subpoena/card-payment trace—not Form 8300 (which has a 15-day filing window) and not DEA suspicious-order reporting (which covers controlled substances only).

---

## QUESTION 5: Berberine & Fish/Agricultural Antibiotics Legality

**1. Verdict: SUPPORTS**

**2. Factual Findings:**
* **Berberine OTC status:** Under the Dietary Supplement Health and Education Act of 1994 (DSHEA), berberine is legally sold over the counter in the U.S. as a **dietary supplement**, not an FDA-approved drug; FDA does not pre-approve dietary supplements for safety or effectiveness, though manufacturers cannot make unapproved disease-treatment claims (21 U.S.C. § 321(ff)-(g); FDA Dietary Supplements [https://www.fda.gov/food/dietary-supplements](https://www.fda.gov/food/dietary-supplements)). Berberine is widely studied in peer-reviewed literature for metabolic/glycemic effects ([https://pmc.ncbi.nlm.nih.gov/articles/PMC8874997/](https://pmc.ncbi.nlm.nih.gov/articles/PMC8874997/)). *(Note: Exact retail bottle/per-kg pricing was not verified from an official government source in this pass.)*
* **Fish/agricultural antibiotics ("fish mox"):** Self-medicating with aquarium/veterinary antibiotics (such as amoxicillin or ciprofloxacin) is a documented real-world practice that the FDA explicitly warns consumers against (FDA: Ornamental Fish Drugs and You [https://www.fda.gov/animal-veterinary/animal-health-literacy/ornamental-fish-drugs-and-you](https://www.fda.gov/animal-veterinary/animal-health-literacy/ornamental-fish-drugs-and-you)). On **December 14, 2023**, the FDA issued warning letters to nine manufacturers and distributors (including American Aquarium Products, Thomas Labs/Midland Veterinary Services, Chewy Inc., etc.) for illegally marketing unapproved OTC antimicrobials (amoxicillin, penicillin, tetracycline, erythromycin) for aquarium fish and pet birds (FDA Dec 14, 2023 Press Announcement [https://www.fda.gov/news-events/press-announcements/fda-warns-nine-manufacturers-distributors-unapproved-antimicrobials-animals](https://www.fda.gov/news-events/press-announcements/fda-warns-nine-manufacturers-distributors-unapproved-antimicrobials-animals)). Under federal law, approved animal antimicrobials require a veterinary prescription, and human prescription drugs require a practitioner's prescription (21 U.S.C. § 353(b)(1)); in Ohio, prescription ("dangerous") drugs are regulated under ORC Chapter 4729 / OAC 4729:5 (OAC 4729:5-1-01). Following the 2023 FDA crackdown, mainstream retail availability dropped sharply, making a **grey-market** source accurate for a contemporary setting.

**3. Minimum Change:** None required.

---

## QUESTION 9: Missing-Persons Closed Case & Residual Federal Interest

**1. Verdict: NEEDS-ADJUSTMENT** (if the canon implies *ongoing, unprompted* federal monitoring years after closure; **SUPPORTS** if a new trigger causes investigators to pull the dormant file).

**2. Factual Findings:**
* **NCIC & NamUs handling upon recovery:** The FBI's National Crime Information Center (NCIC) Missing Person File (28 U.S.C. § 534(a)(3)) and NIJ's NamUs ([https://namus.nij.ojp.gov/about](https://namus.nij.ojp.gov/about)) track **active (non-cancelled)** missing-person cases; under Billy's Law, NamUs syncs active, non-cancelled NCIC records and receives updates within 24 hours (34 U.S.C. § 40507(b)(3)-(5)). Once a missing person is located, the entering agency cancels/clears the active NCIC Missing Person entry, and the case is closed.
* **Residual federal interest:** With ~600,000+ missing-person records entered annually ([https://namus.nij.ojp.gov/about](https://namus.nij.ojp.gov/about)), agencies do not actively monitor a case years after it closes as "found, disoriented." Missing-person cases are primarily state/local unless a federal nexus exists (e.g., interstate kidnapping).
* **What triggers a fresh look:** A closed case file remains archived/dormant at the originating agency unless a **new trigger** surfaces—such as an identity-document/SSN anomaly, a fingerprint/biometric hit in criminal justice databases (28 CFR § 20.33), a background pull during a new criminal/financial investigation, or a new tip contradicting the original recovery.

**3. Minimum Change to Restore Plausibility:** Ensure the federal/law-enforcement interest in the old missing-persons case is **reactive** (triggered by a fresh identity anomaly, background check, or financial/LeadsOnline investigation) rather than passive, continuous federal surveillance of a closed "found, disoriented" file.

---

## QUESTION 10: Ohio Pawn/Precious-Metals & Self-Storage Specifics

**1. Verdict: SUPPORTS** (for Ohio precious-metals ID, recordkeeping, 72-hour hold, and LeadsOnline compatibility); **UNVERIFIED / GAP** on exact Ohio Revised Code statutory text for self-storage lien timelines (ORC Ch. 5322), auctioneer exemptions (ORC Ch. 4707), and statewide vs. local LeadsOnline mandate.

**2. Factual Findings:**
* **Ohio Precious Metals Dealers & Pawnbrokers:** Regulated by the Ohio Department of Commerce, Division of Financial Institutions (ORC Chapters 4727 and 4728; OAC 1301:8-5; OAC 1301:8-6).
  * **ID & Recordkeeping:** Licensees must verify government-issued photo ID (OAC 1301:8-5-01(D)) and keep consecutively numbered two-part purchase forms—or **electronic/computerized methods acceptable to the superintendent**—at the licensed location for at least **2 years** (OAC 1301:8-6-03(A)-(B)).
  * **Holding Period:** Precious metals dealers must keep all purchased items at the licensed location for **72 hours** from the time of purchase (OAC 1301:8-6-03(C)).
  * **LeadsOnline:** LeadsOnline is widely used by U.S. law enforcement agencies to ingest electronic pawn/secondhand dealer reports ([https://leadsonline.com/](https://leadsonline.com/)). *Gap:* Because codes.ohio.gov timed out in this environment, we could not verify from ORC §§ 4727.08/4728.07 whether Ohio mandates LeadsOnline statewide or whether electronic reporting is driven by local municipal ordinances and agency adoption.
* **Ohio Self-Storage Norms:** Industry-standard U.S. self-storage contracts are month-to-month leases using tenant-supplied locks (operators lack casual access unless a statutory lien attaches for non-payment), prohibit residential use, and sell defaulted units' contents "as-is" (Wikipedia: Self storage; Public Storage terms [https://www.publicstorage.com/terms-and-conditions/terms-and-conditions.html](https://www.publicstorage.com/terms-and-conditions/terms-and-conditions.html)). *Gap:* codes.ohio.gov (ORC Chapter 5322, Ohio Self-Service Storage Facilities Act, and ORC Chapter 4707, Auctioneers) timed out and commercial statutory mirrors returned HTTP 403/500, so exact Ohio statutory notice-day periods, online-vs-newspaper ad rules, auctioneer licensing exemptions for lien sales, and statutory disposition rules for prohibited contents (e.g., personal records, firearms, hazmat) could not be verified from primary text here.

**3. Minimum Change:** None required for the gold-shop/LeadsOnline beat (already consistent with OAC 1301:8-6-03); for Ohio self-storage lien/auction scenes, verify ORC §§ 5322.02–5322.03 and ORC § 4707.02 directly from codes.ohio.gov outside this sandbox before locking exact notice-day counts or auctioneer details.

---

# Residual gaps

* **(a) Q5 — Berberine pricing:** Berberine pricing was not verified from an official source.
* **(b) Q10 — Ohio self-storage statute text:** Ohio ORC Chapter 5322 self-storage lien/auction statute text is unverified — codes.ohio.gov timed out in the research environment.
* **(c) Q10 — LeadsOnline mandate:** The Ohio statewide-vs-local LeadsOnline mandate is unverified.

# Author-action note

The five NEEDS-ADJUSTMENT verdicts touch locked canon decisions and await author review. Nothing has been applied to canon files.
