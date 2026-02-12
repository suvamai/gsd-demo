### Sample code


## Requirement

```
with client_suppress_9mo_recency as (
    select distinct dnrid from dmigpls.funddnrp_c00s42d 
    where to_date(dnrdte::text, 'YYYYMMDD') >= now() - interval '9 months'
),
client_suppress_flags_dhrc as (
    select acount as dnrid from dmigpls.mf1name_c00s42d 
    where flags like '%D%' or flags like '%H%' or flags like '%R%' or flags like '%C%'
),
client_suppress_flag_m as (
    select acount as dnrid from dmigpls.mf1name_c00s42d where flags like '%M%'
),
client_suppress_flag_l as (
    select acount as dnrid from dmigpls.mf1name_c00s42d where flags like '%L%'
),
client_suppress_capacity as (
    select dnrid from dmigpls.funddnrp_c00s42d 
    group by dnrid 
    having sum("dnr$") > 2500 
    or sum(case when to_date(dnrdte::text, 'YYYYMMDD') >= now() - interval '12 months' 
                then "dnr$" else 0 end) > 1000
),
client_suppress_states as (
    select acount as dnrid from dmigpls.mf1name_c00s42d 
    where upper(state) in ('TX', 'FL', 'CA')
),
client_suppress_joint as (
    select acount as dnrid from dmigpls.mf1name_c00s42d 
    where (nm2fir is not null and nm2fir <> '') or (nm2las is not null and nm2las <> '')
),
customer_target_gender_f as (
    select distinct dnrid from dmilibr.fundflddp_c00s42d 
    where "field#" = 1 and upper(value) = 'F'
),
customer_target_channel as (
    select distinct dnrid from dmilibr.fundflddp_c00s42d 
    where "field#" = 2 and upper(value) = 'ML'
),
customer_target_activity as (
    -- $50+ in last 18 months
    select dnrid from dmigpls.funddnrp_c00s42d
    where to_date(dnrdte::text, 'YYYYMMDD') >= now() - interval '18 months'
    group by dnrid having sum("dnr$") >= 50
),
qualified_pool as (
    select 
        m.acount as dnrid,
        m.nm1fir,
        m.nm1las,
        m.priadr,
        m.cityname,
        m.state,
        m.zipcod
    from dmigpls.mf1name_c00s42d m
    where m.acount in (select dnrid from customer_target_gender_f)
      and m.acount in (select dnrid from customer_target_activity)   
      and m.acount not in (select dnrid from client_suppress_9mo_recency)
      and m.acount not in (select dnrid from client_suppress_flags_dhrc)
      and m.acount not in (select dnrid from client_suppress_flag_m)
      and m.acount not in (select dnrid from client_suppress_flag_l)
      and m.acount not in (select dnrid from client_suppress_capacity)
      and (m.acount in (select dnrid from customer_target_channel) 
         or m.acount not in (select dnrid from dmilibr.fundflddp_c00s42d where "field#" = 2))
      and m.acount not in (select dnrid from client_suppress_states)
      and m.acount not in (select dnrid from client_suppress_joint)
),
combined_output as (
    select * from (
        select * from qualified_pool 
        where state in ('IN', 'OH', 'KY')
        --limit 1000
    ) as midwest_test
    union all
    select * from qualified_pool 
    where state in ('GA', 'AL', 'TN', 'NC', 'SC')
)
select * from combined_output;
```

## Sample waterfall report

|Description|Total|
|Do not include any records from donors who have given in the last 6 months|	30,000|
|Suppress any records with flags D (Deceased), H (Do Not Mail), or R (Do Not Rent), or flag F (Foundation/Organization)|	30,000
|Suppress any records who have given more than $10,000 in the last 12 months or $25,000 lifetime|	30,000
|Suppress any records in Alaska or Hawaii (continental US only)|	30,000
|Donors who have given at least $25 in the last 24 months.	|9,502
|All US states except Alaska and Hawaii.	|9,502
|Address Quality	|5,601




