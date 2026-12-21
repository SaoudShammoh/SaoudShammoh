# Residential solar sizing

**Junior Design · Summer 2025 · Individual design study**

I independently evaluated a residential photovoltaic system for a home consuming **3,650 kWh per year** in Charlotte, North Carolina.

My design study compared solar panel technologies, PVWatts production estimates, inverters, battery storage, equipment specifications, project economics and installation requirements. The report included a 2.4 kW sizing estimate and a separate roof layout using ten 440 W modules (4.4 kW).

In retrospect, I would favor a separately sized inverter and battery bank for greater flexibility in component selection, capacity sizing and future upgrades.

## Monthly energy calculation

![Monthly comparison of a scaled 2.4 kW array, a 5 percent uplift scenario and household demand](solar.png)

*Plot calculated for the portfolio using the original study’s PVWatts table. These figures are modeled scenarios, not measured generation.*

For this portfolio, the original 4 kW monthly PVWatts estimates were scaled to a hypothetical 2.4 kW array by multiplying by 2.4/4. A second scenario uses the report’s assumed 5% improvement from tilt. About **3.5%** more energy than the scaled baseline would be needed to meet annual demand.

| Scenario | Annual generation | Balance against demand |
| --- | ---: | ---: |
| Scaled baseline | 3,527 kWh | −123 kWh |
| With assumed 5% uplift | 3,703 kWh | +53 kWh |

Even with the adjustment, **five months fall short**. December has the largest deficit, about 91 kWh. A site-specific estimate of roof tilt and shading would be needed before relying on that narrow annual surplus.

*Source: ECGR 3157 solar design study, monthly AC energy table. The monthly entries total 5,878 kWh for 4 kW. The report rounds that to 5,880 kWh. The calculation uses the monthly entries and assumes 10 kWh of demand per day in a 365-day year.*

## Annual yield requirement

The following calculations show the annual yield needed to meet the household’s energy use for the 2.4 kW sizing scenario.

| Quantity | Calculation | Result |
| --- | --- | --- |
| Average daily use | 3,650 kWh ÷ 365 days | 10 kWh/day |
| Required annual yield | 3,650 kWh ÷ 2.4 kW | 1,521 kWh per kW per year |
| Equivalent full-output hours per day | 10 kWh ÷ 2.4 kW | 4.17 h/day |

Even if annual generation covers annual use, evening loads may still require grid power or storage. Battery sizing depends on the loads that need backup and their required operating time.

These are design calculations. The study did not measure energy production from an installed system.

[All projects](README.md)
