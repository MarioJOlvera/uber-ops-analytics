## Context
This project analyzes hourly aggregated Uber pickups across NYC boroughs, combined with weather and calendar information.
The goal is not only to identify correlations, but to understand demand as dynamic system subject to temporal, spatial, and operational constraints 

## Unit of analysis
Each observation represents:
- One hour
- One borough 
- Aggregated number of pickups 

This framing implies strong temporal dependence and heterogenous behaviour across locations.

## Why a standard approach fails 

Commons approach based on random train/test splits and simple correlations fails because: 
- Demand is highly seasonal and autocorrelated 
- Boroughs operate at very different demand scales
- Pickups are count data, not continous variables 
- Weather variables are highly correlated with each other 
- Models may perform well in-sample but collapse under temporal drift 

## Key modeling Assumptions 
- Demmand patterns are stable within short temporal windows 
- Hour-of-day and day-of-week effects dominate short-term variation 
- Weather effects are secondary and potentially non-linear 
- Boroughs represent distinct operational regimes 

## Objetive reframe 
Design a demand stimation system that: 
- Captures temporal and spatial structures 
- Quantifies uncertainty and stability 
- Provides actionable insights for operational decision-making 
