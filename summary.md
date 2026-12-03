# Kitebaze prospect run: Calgary area, Red Deer, Edmonton

**Spend:** about $0.38 of treg credit ($0.85 to $0.36), under your $2.00 cap. Nothing was sent to anyone.

## What was pulled

- **Map:** 476 Google Maps searches (about 45 categories across 7 towns) returned 11,205 operating businesses. After dropping your excluded categories, 10,798 remain in 705 Google categories.
- **Reviews:** the newest 100 reviews (or fewer) were pulled for 2,319 businesses. That covers every focus-group business with 3+ reviews, the 200 busiest day homes, and the 8 busiest businesses in each larger category.
- **Websites:** checked for the 60 busiest businesses only, as you asked.
- **Scores:** every signal in `prospects_all.csv` says found, not found or unknown. Complaint evidence counts only reviews rated 3 stars or less.

## The 3 categories to go after first

**1. Appliance, small engine and equipment repair.** This is the best mix of busy and leaky.
- 234 businesses, a median of about 70 reviews each, and about 15 new reviews a year.
- 38% show friction signals, the highest of your focus groups, tied with day homes.
- Typical complaints in the evidence: voicemails not returned, emails not answered, slow quotes. Examples are Parts of Okotoks, ProService Electronics and Dorothy's Appliance (no website).
- These are small owner-run shops where the owner is also the person answering the phone.

**2. Heavy equipment and tool rental.** This group fits your multi-location idea best.
- 340 businesses, including about 30 in same-name groups of 3 to 8 locations. Those are the independent multi-location operators you described.
- They look less busy on Google (median about 9 reviews) because many customers are contractors who don't leave reviews.
- Friction showed up as unreturned invoice calls (Spectrum Rent-All) and a site with no quote or booking form (TheRentalGuys.ca).
- Rentals involve a lot of paperwork per job: contracts, deposits, damage reports and invoices.

**3. Day homes and daycares.** These are the largest and most paperwork-heavy.
- 607 businesses, 36% with no website, and 38% showing friction signals.
- About 9 new reviews a year, which is busy for a small operator.
- Enrolment forms, deposits, waitlists and billing all run through the owner.
- Complaints in the evidence include unanswered deposit questions (Little Scholars Daycare).
- This group has the least overlap with your B2B examples, so it's a deliberate step sideways.

**Runner-up: locksmiths.** They are the busiest focus group (median busy score 6.8, about 16 reviews a year), but only 22% show friction signals and I found no multi-location groups. Airdrie Lock & Key ("never got a call back from a tech") is on the shortlist.

## What this data can't tell you

- **Your B2B categories can't be ranked on Google reviews.** Geotechnical and engineering firms have a median of 3 reviews, GPR and utility locating 5, fire protection 6 and environmental consulting 3. They score low on "busy" because their customers rarely review, not because they are quiet. They need a different signal, such as LinkedIn headcount or project listings.
- **"Testing and inspection labs" is a mixed bag.** My matching also caught medical labs, home inspectors and car inspection stations. Don't read that group's numbers as materials testing.
- **Velocity is known for 2,319 businesses only.** For the other 8,479, the busy score uses review count and rating alone, and the CSV marks velocity as unknown.
- **Friction is understated.** Website form checks ran for 60 businesses only, so "no form" is unknown for everyone else. A form that loads through script may be missed, so each form-based opener carries a VERIFY flag.
- **Franchise and chain handling is rough.** Same-name groups of 3 to 8 are flagged as ICP fits. 9+ are flagged as likely chains and kept out of the shortlist, along with a hand-picked list of large corporate names.

## Files

- `prospects_all.csv`: all 10,798 businesses, both scores, signals and evidence snippets
- `shortlist.csv`: top 30, 26 categories represented (max 3 each), with evidence and a suggested opener. 11 rows carry a VERIFY flag.
- `category_map.html`: the scatter plot
- `category_table.csv`: the Step 1 category table (167 categories with 10+ businesses)
