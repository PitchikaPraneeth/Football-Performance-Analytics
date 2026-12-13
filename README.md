Football Performance & Sports Science Analytics Portfolio

Author: Praneeth Pitchika

Background: Data & Research Analyst (6+ Years) | MSc Sport Management (University College Dublin) | PG Diploma in Data Science | National Inter-University Footballer



Overview

This repository showcases applied football performance analysis, player recruitment modeling, and athlete workload monitoring workflows built in Python. Each project translates raw match event data and GPS training loads into concise, visual briefs designed for coaching staff, sports science departments, and club leadership.



Project 1: Argentina Tactical Match & High-Pressing Analysis

Objective: Convert raw event-level match data (statsbombpy, mplsoccer) into an opposition scouting brief highlighting final-third entry channels and counter-pressing triggers.



Key Coaching Insights

Final-Third Progression: Mapped progressive passes entering the attacking third (x >= 80) to identify preferred attacking corridors and overload zones.
Pressing Triggers: Visualized defensive pressure density in the opponent's half (x >= 60) to pinpoint high-turnover zones for structured counter-pressing.
Code File: argentinamatchstatsncharts.ipynb
Tools Used: Python (statsbombpy, mplsoccer, pandas, matplotlib).


Project 2: U-23 Midfielder Scouting & Athlete Workload (ACWR) Tracker

Objective: Combine data-driven recruitment benchmarking with sports science injury-risk monitoring for squad management.

Part A: Recruitment Percentile Profile



Part B: Squad Readiness & Injury-Risk Monitoring



Key Performance & Sports Science Insights

Budget-Efficient Scouting: Ranked U-23 central midfielders across 6 ball-progression and defensive work-rate percentiles to support objective recruitment shortlisting.
Injury Prevention: Calculated 7-day vs. 28-day Acute-to-Chronic Workload Ratios (ACWR) from daily GPS loads, automatically flagging spikes above the 1.5 high-risk threshold during congested fixture periods.
Code File: projectsouting.ipynb
Tools Used: Python (mplsoccer, pandas, numpy), Percentile Normalization, Rolling Time-Series Analysis.


Files in This Repository

argentinamatchstatsncharts.ipynb — Project 1 Python code for event extraction and tactical pitch maps.
argentina_tactical_analysis.png — Two-panel progressive pass and high-pressing brief.
projectsouting.ipynb — Project 2 Python code for scouting percentiles and ACWR injury-risk tracking.
project2a_scouting_radar.png — U-23 midfielder percentile radar visual.
project2b_acwr_tracker.png — Rolling 7d:28d athlete workload and spike alert chart.
