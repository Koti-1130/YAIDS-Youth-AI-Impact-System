# YAIDS — Youth AI Impact & Intervention System

A behavioral analytics and intervention platform designed to measure how AI-assisted routines impact youth autonomy, decision-making, and wellness.

---

## Overview

YAIDS (Youth AI Impact & Intervention System) is a full-stack behavioral analytics platform developed for the City of Eastbrook’s Youth Wellness Council as part of the Saint Louis University Master Research Project (ISYS 5960).

The system analyzes how increasing AI dependence among youth affects:
- Independent decision-making
- Automation bias
- Verification behavior
- Cognitive wellness
- Fatigue and attention

YAIDS transforms behavioral patterns into measurable KPIs and actionable intervention insights through interactive dashboards and decision-support tools.

---

## Problem Statement

Youth in Eastbrook increasingly rely on AI-powered assistants, recommendation systems, and digital prompts for everyday decisions. Educators and parents observed that many youth experience hesitation and reduced confidence when AI guidance is unavailable.

However, the Youth Wellness Council lacked:
- Structured behavioral data
- KPI-based monitoring
- Risk identification systems
- Evidence-based intervention tools

YAIDS was designed to solve this gap by creating a behavioral analytics and intervention framework.

---

## Proposed Solution

YAIDS combines:
- Behavioral data modeling
- KPI-driven analytics
- Interactive dashboards
- Risk assessment workflows
- Intervention planning
- Before vs After impact analysis

The platform enables organizations to move from anecdotal observations to measurable, data-driven decision-making.

---

## System Architecture

Community Wellness Portal  
→ Python Data Pipeline  
→ MySQL Database  
→ Flask REST API  
→ Chart.js Dashboard  
→ YAIDS Prototype  
→ Policy Reports & Intervention Planning

---

## Key Features

- 11 interactive behavioral analytics charts
- KPI-driven decision intelligence system
- Autonomy Risk Score calculation
- Risk assessment tool
- Intervention planning workflows
- Before vs After impact comparison
- Clinical wellness analysis
- Dashboard filtering and segmentation
- Research-backed behavioral analytics
- Council report generation

---

## Dashboard Chapters

### Chapter 1 — Behavioral Evidence
Analyzes AI dependency behavior patterns across youth populations.

### Chapter 2 — Risk Identification
Identifies high-risk youth using behavioral KPIs and autonomy scoring.

### Chapter 3 — Clinical Impact
Measures fatigue, attention, sleep, and wellness impact caused by AI-assisted routines.

---

## Core KPIs

- Autonomy Risk Score
- Decision Latency
- Verification Behavior Score
- Automation Bias Index
- Youth Fatigue Level
- High-Risk Youth Reduction Rate
- Attention Score
- Survey Completion Rate

---

## Dataset

The YAIDS behavioral dataset contains:

- 2,500 synthetic behavioral records
- 22 variables
- Youth aged 13–22

### Dataset Domains
- AI Usage Behavior
- Decision & Cognitive Outcomes
- Health & Wellness Indicators
- Demographic Factors

### Key Variables
- Daily AI Prompts
- Decision Latency
- Automation Bias
- Verification Behavior
- Screen Time
- Fatigue Level
- Attention Score
- Confidence Independent
- Autonomy Risk Score

---

## Synthetic Data Design

The dataset was generated using research-backed behavioral relationships instead of random generation.

Examples:
- Higher AI usage → increased automation bias
- Increased screen time → higher fatigue
- High AI dependence → slower independent decision-making
- Higher automation bias → lower verification behavior

All rules were calibrated using published benchmarks from:
- Pew Research Center
- WHO
- APA
- UNESCO
- Sundar (2008)
- Mosier & Skitka (2018)

---

## Analytics & Insights

Key findings from the dashboard include:

- 38% of youth exceeded the high-risk threshold
- Increased AI usage correlated with slower independent decision-making
- Heavy AI users showed significantly higher automation bias
- Higher screen exposure reduced attention levels
- Active parental monitoring reduced behavioral risk

---

## Intervention Programs

YAIDS includes evidence-based intervention planning:

- AI Literacy Training
- Decision Confidence Training
- Parent Monitoring Programs
- Screen Time Reduction Protocols
- Counselor Referral System

Projected outcomes are visualized through Before vs After KPI analysis.

---

## Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript
- Chart.js 4.4.0

### Backend
- Python
- Flask REST API

### Database
- MySQL 8.0

### Deployment
- GitHub Pages

---

## Enterprise Architecture

The system architecture follows TOGAF ADM principles across:

- Business Architecture
- Data Architecture
- Application Architecture
- Technology Architecture

---

## Live Demo

### Behavioral Analytics Dashboard
https://ravigoud100.github.io/aidashboard/

### YAIDS Prototype
https://ravigoud100.github.io/MRP/

---

## Repository Structure

```text
dashboard/        → Interactive analytics dashboard
prototype/        → YAIDS intervention prototype
dataset/          → Behavioral dataset & variable definitions
architecture/     → Enterprise architecture diagrams
docs/             → Reports, presentations, project documents
screenshots/      → Dashboard & prototype screenshots
research/         → References & literature support
deployment/       → Deployment documentation
