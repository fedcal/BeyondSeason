# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

BeyondSeason is an intelligent platform for tourism de-seasonalization, connecting tourists with local activities, guides, and experiences throughout the year. The platform uses AI to provide personalized travel recommendations that reduce seasonal tourism concentration and promote sustainable, authentic experiences.

## Architecture

This is a multi-tier application with three main technology stacks:

### Frontend - Angular
- Single Page Application (SPA) for tourists, local businesses, and administrators
- Communicates with Spring Boot backend via REST APIs
- Displays interactive itineraries, events, and paths

### Backend - Spring Boot
- RESTful API for managing users, activities, events, routes, and bookings
- JWT-based authentication and authorization
- Orchestrates calls to Python ML services
- Connects to MySQL database

### AI Services - Python
- Separate microservices for ML model training and inference
- Exposes REST APIs consumed by Spring Boot backend
- Implements recommendation systems (content-based, collaborative filtering), clustering for tourist segmentation, seasonal analysis, and destination scoring
- Uses Pandas, NumPy, and Scikit-learn

### Database - MySQL
- Stores structured data: users, tourist profiles, activities, events, itineraries
- Provides historical data for ML model training

## Data Flow

1. Tourist registers and sets preferences via Angular frontend
2. Angular sends data to Spring Boot backend
3. Spring Boot queries Python AI service
4. AI analyzes historical data and user profile
5. AI returns recommendations (destinations, activities, events, routes)
6. Results presented interactively to user

## User Types

- **Tourists**: Register with interests, budget, travel period, and style. Receive personalized AI-driven suggestions and dynamic itineraries.
- **Local Activities/Operators**: Register and list their activities, events, seasonal availability, and capacity. Gain visibility during off-peak seasons.
- **Administrators**: Manage platform content and users.

## Key Features

- AI-powered travel assistant for personalized recommendations
- Matching between tourist interests and local offerings
- Alternative destination suggestions to reduce congestion
- Visit period optimization
- Activity and event recommendations aligned with travel dates

## Documentation

Comprehensive documentation is available in the `docs/` directory:

- **[Competitive Analysis](docs/analysis/competitive-analysis.md)**: Market analysis, competitor landscape, SWOT, and go-to-market strategy
- **[Technical Analysis](docs/architecture/technical-analysis.md)**: Complete architecture, stack details, AI/ML models, and infrastructure
- **[Differentiation Strategy](docs/strategy/differentiation-strategy.md)**: Value proposition, competitive advantages, and growth roadmap

See [docs/README.md](docs/README.md) for navigation guide.
