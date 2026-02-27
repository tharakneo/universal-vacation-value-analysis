# Universal Orlando - Vacation Value Analysis

Analyzing how the guest experience at Universal Orlando has evolved over time, and what that means for the total value of a vacation.

## What This Covers

- **Wait time trends** - how standby and Express wait times have changed from 2018 to 2024
- **Rides per cap** - how many rides a typical guest can do in a day (standby vs Express)
- **Express Pass value** - is Express worth the money? how has that changed?
- **Vacation Value Index** — a composite metric tracking experience-per-dollar over time
- **Demand forecasting** - Prophet model predicting crowd levels by date
- **Price optimization** - finding revenue-maximizing ticket prices using scipy

## Data

Universal doesn't publish internal data publicly. I built a synthetic dataset calibrated to real patterns from public sources (Queue Times crowd calendars, Theme Park Insider pricing history, ThrillData wait time averages). Seasonal patterns, COVID closure, new ride openings (Hagrid's 2019, Velocicoaster 2021), and date-based dynamic pricing are all reflected.

## Tools

Python, pandas, matplotlib, Facebook Prophet, scipy.optimize

## How to Run

Open `universal_guest_experience.ipynb` in Google Colab and run all cells. Everything installs and generates in notebook, no setup needed.

## Key Findings

- Standby wait times up ~15-20% over 7 years while Express waits stayed flat
- Express guests ride 2-3x more per day than standby guests, gap is growing
- Express Pass prices grew faster than time savings, lower value per dollar, but still worth it on peak days
- Overall vacation value for standby guests is declining as prices outpace experience gains
- Biggest pricing opportunities are in shoulder seasons (Sep, Jan-Feb)
