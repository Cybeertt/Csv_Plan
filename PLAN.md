# PLAN.md

## Architecture

I keep it simple:
1. Read the CSV file
2. For each company, check the mock providers
3. Take whatever contacts come back
4. Remove duplicates if two providers give same person
5. Give a score from 0-100
6. Pick the best one
7. Write to a new CSV

## Sources & strategy

I learned from the mocks that there are three types:
- **Registry** → official owner names, reliable but no email
- **Listing** → phone numbers, sometimes names
- **Enrichment** → emails and phones, but not always accurate

I check them in this order: registry first to get the real name, then use that to verify what enrichment gives me.

## Quality

**Confidence score (my logic):**

| What gives points | Points |
|------------------|--------|
| Provider already had a confidence score | use that |
| Two sources agree on the name | +20 |
| Enrichment has a real person name from registry | +15 |
| Phone number matches across sources | +20 |
| Contact name is "info@" or empty | -30 |

**Threshold:** I set it to 70. Below that, I don't output the contact and flag for human review.

**Why:** Better to miss than to bother the wrong person. I learned this from a mistake I made before.

## Privacy / compliance

I will:
- Only use the mock providers (not scraping anything real)

I will NOT:
- Guess emails (firstname.lastname@company.com)
- Output contact info for low-confidence matches

## Clarifying questions

**1. Who do we actually want to reach?**
- My guess: Owner or CFO first, then AP Manager
- If you tell me different, I change my scoring weights

**2. Email or phone?**
- My guess: Email
- If phone, I need to be careful about calling rules (TCPA)

**3. How many people can review low-confidence stuff?**
- My guess: Not many, so threshold stays high (70)
- If you have a team, I can lower it to catch more