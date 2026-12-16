# Residential solar sizing

**Junior Design · Summer 2025 · Team design study**

Our study considered a home using **3,650 kWh per year** and a proposed **2.4 kW photovoltaic array**. We reviewed PVWatts production estimates, battery options, equipment specifications and project costs.

## A small change flips the annual balance

![Monthly comparison of a scaled 2.4 kW array, a 5 percent uplift scenario and household demand](solar.png)

I scaled the study’s monthly 4 kW PVWatts estimates by 2.4 / 4, then tested the report’s assumed 5% improvement from tilt. The design needs about **3.5%** more energy than the scaled baseline to break even.

| Scenario | Annual generation | Balance against demand |
| --- | ---: | ---: |
| Scaled baseline | 3,527 kWh | −123 kWh |
| With assumed 5% uplift | 3,703 kWh | +53 kWh |

Even with the adjustment, **five months fall short**. December has the largest deficit, about 91 kWh. I would check the actual roof tilt and shading in a site-specific model before relying on that narrow annual surplus.

*Source: ECGR 3157 solar design study, monthly AC energy table. The monthly entries total 5,878 kWh for 4 kW. The report rounds that to 5,880 kWh. I used the monthly entries and assumed 10 kWh of demand per day in a 365-day year.*

## A check on array sizing

I used the design figures to calculate the annual production needed to offset the household’s energy use.

| Quantity | Calculation | Result |
| --- | --- | --- |
| Average daily use | 3,650 kWh ÷ 365 days | 10 kWh/day |
| Required annual yield | 3,650 kWh ÷ 2.4 kW | 1,521 kWh per kW per year |
| Equivalent full-output hours per day | 10 kWh ÷ 2.4 kW | 4.17 h/day |

The threshold gives me a way to interpret a site-specific production estimate. Even if annual generation covers annual use, evening loads may still require grid power or storage. For battery sizing, I would start with the loads that need backup and how long they need to run.

These are design calculations. The study did not measure energy production from an installed system.

[All projects](README.md)
