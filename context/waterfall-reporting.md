# Waterfall Reporting

At a high level, marketing selections are simply the process of selecting the right donors for a campaign, and waterfall reports are reports that show a marketer what was done in the marketing selection creation process and how it impacted the mailable (final) universe. This document defines the generic logic used to include and suppress donors from a selection and create and read a waterfall report. The specific logic and rules will vary by client and campaign, but the general process is consistent across all marketing selections.

The primary goal of a marketing suppression is to apply a structured sequence inclusion and suppression rules while tracking the attrition (how many records are removed) at each stage.

Waterfall reports help marketers understand exactly how we went from the full donor list to the final, mailable universe. They are commonly used for these types of selections:

* Cultivation (communicating with existing donors)
* List rental fulfillment (providing names to another organization)
* Acknowledgement (sending thank‑you messages after gifts)

## Process to create waterfall report

* Apply logic in this strict hierarchical order to ensure data integrity of the waterfall report:

1. Universe Ingestion: Start with the total count of the available database.

2. Client-Side Suppression: Apply safety and policy filters first to remove donor records that clients do not wish to rent to other organizations. Example: 
• Do not include any records from donors who have given in the last 6 months
• Suppress any records with flags D (Deceased), H (Do Not Mail), R (Do Not Rent) or flag F (Foundation/Organization)

3. Capacity Filtering: Identify and remove high-value accounts that require personal management rather than mass communication. Example: Suppress any records who have given more than $10,000 in the last 12 months or $25,000 lifetime

4. Customer-Side Targeting: Apply inclusion logic to select records that meet the specific strategic profile (segmentation). Example: Communication Preference: Only include donors who prefer mail (Preferred Channel 'ML') or have no preference on file.

5. Reporting: Output a table displaying the exact count of records remaining after each specific step.

The client will have a specific requirment of number of donors they want.

## Gotchas:
* Usually there should be some record suppression in every step.
* Ususally we supress records from Alaska or Hawaii, as the cost to send email is high.
* Usually client(who has the list of potential donors) requirements gain preference over customer(who wants to get donors). 

## Example:

### Client requirements
* Do not include any records from donors who have given in the last 6 months
* Suppress any records with flags D (Deceased), H (Do Not Mail), or R (Do Not Rent)
* Suppress any records with flag F (Foundation/Organization) - individual donors only
* Suppress any records who have given more than $10,000 in the last 12 months or $25,000 lifetime
* Suppress any records in Alaska or Hawaii (continental US only)

### Customer requirement
* *Donors who have given at least $25 in the last 24 months.
* Geographic Location: All US states except Alaska and Hawaii.
* Address Quality: Only include records with NCOA status of 'NM' (No Match) - they want addresses that have been verified as current. Exclude any records with NCOA status 'M' (recently moved) or 'ER' (error).
* Desired Quantity: 30,000 records.

### SQL code

```with target_audience_activity24 as (
    -- Target Audience: At least $25 in the last 24 months
    select 
        dnrid 
    from dmigpls.funddnrp_c00m71d
    where to_date(dnrdte::text, 'YYYYMMDD') >= now() - interval '24 months'
    group by dnrid 
    having sum("dnr$") >= 25
),

address_quality_check as (
    
    select 
        distinct dnrid 
    from dmilibr.fundflddp_c00m71d 
    where "field#" = 5 
      and value = 'NM' 
      --and value not in ('M', 'ER')
),

recent_donors_0_to_6 as (
    -- No gifts in last 6 months
    select 
        distinct dnrid 
    from dmigpls.funddnrp_c00m71d 
    where to_date(dnrdte::text, 'YYYYMMDD') between now() - interval '6 months' and now()
),

flags as (
    -- Client: Suppress D, H, R, and F
    select
        acount as dnrid
    from dmigpls.mf1name_c00m71d
    where flags like '%D%'
        or flags like '%H%'
        or flags like '%R%'
        or flags like '%F%'
),

twenty_five_thousand_lifetime as (
    -- Client: Suppress >$25k lifetime
    select 
        dnrid 
    from dmigpls.funddnrp_c00m71d 
    group by dnrid 
    having sum("dnr$") > 25000
),

ten_thousand_last_12_months as (
    -- Client: Suppress >$10k in last 12 months
    select 
        dnrid 
    from dmigpls.funddnrp_c00m71d 
    where to_date(dnrdte::text, 'YYYYMMDD') >= now() - interval '12 months' 
    group by dnrid 
    having sum("dnr$") > 10000
),

ak_and_hi as (
    -- Client: Continental US only
    select 
        acount as dnrid 
    from dmigpls.mf1name_c00m71d 
    where upper(state) in ('AK', 'HI')
)

select 
    m.acount as "Donor ID",
    m.nm1fir as "First Name",
    m.nm1las as "Last Name",
    m.priadr as "Address Line 1",
    m.cityname as "City",
    m.state as "State",
    m.zipcod as "ZIP Code"
from dmigpls.mf1name_c00m71d m
where m.acount not in (select dnrid from recent_donors_0_to_6)
	and m.acount not in (select dnrid from flags)
	and m.acount not in (select dnrid from twenty_five_thousand_lifetime)
	and m.acount not in (select dnrid from ten_thousand_last_12_months)
	and m.acount not in (select dnrid from ak_and_hi)
	and m.acount in (select dnrid from target_audience_activity24)
	and m.acount in (select dnrid from address_quality_check)	
order by m.nm1las, m.nm1fir
limit 30000;
```


## Waterfall Report


| Description | Difference | Total |
|------------------|-----------:|------:|
| Innitial Count |  | 250,000 |
| Do not include any records from donors who have given in the last 6 months | 2,349 | 247,651 |
| Suppress any records with flags D (Deceased), H (Do Not Mail), or R (Do Not Rent) | 34,887 | 212,764 |
| Suppress any records with flag F (Foundation/Organization) – individual donors only | 2,030 | 210,734 |
| Suppress any records who have given more than $10,000 in the last 12 months or $25,000 lifetime | 12,467 | 198,267 |
| Suppress any records in Alaska or Hawaii (continental US only) | 2,345 | 195,922 |
| Donors who have given at least $25 in the last 24 months | 23,451 | 172,471 |
| Geographic Location: All US states except Alaska and Hawaii | 23,453 | 149,018 |
| Address Quality: Only include NCOA status 'NM'; exclude 'M' and 'ER' | 347| 148671 |
| **Final Count (Limit 30,000)** |  | 30,000 |
