# CricketDB - International Cricket Tournament Management System

A comprehensive SQL database management system for tracking international cricket tournaments, player statistics, and match data across multiple formats (Test, ODI, T20).

## 🏏 Project Overview

This database system manages:
- **Tournaments**: ICC World Cup 2023, T20 World Cup 2022, Asia Cup 2023
- **Player Management**: Complete player profiles with statistics across all formats
- **Match Data**: Detailed match information including venues, results, and scores
- **Team Management**: Team compositions, captains, and tournament participation
- **Statistics Tracking**: Comprehensive batting, bowling, and fielding statistics

## 📊 Database Features

### Core Entities
- **Tournament**: Major international cricket tournaments
- **Players**: Comprehensive player profiles with personal and career information
- **Teams**: National teams with leadership structure
- **Matches**: Match details with results and venue information
- **Venues**: Stadium information with format-specific batting averages
- **Statistics**: Detailed performance metrics across all formats

### Key Relationships
- Tournament-Match associations
- Player-Team affiliations
- Match-Venue mappings
- Player performance statistics per match and tournament
- Format-specific statistics (Test, ODI, T20)

## 🗃️ Database Schema

The database includes the following main tables:
- `Tournament` - Tournament information
- `Player` - Player profiles and details
- `Team` - Team information and leadership
- `Match` - Match data and results
- `Venue` - Stadium and ground information
- `Player_match_stats` - Individual match performance
- `Batting_stats`, `Bowling_stats`, `Fielding_stats` - Format-wise statistics

## 📋 Files

- `cricket.sql` - Complete database schema with sample data
- `CS22B039_Group16.pdf` - Project documentation and analysis

## 🚀 Usage

1. Run the SQL script in your preferred database management system (MySQL, PostgreSQL, etc.)
2. The script will create all necessary tables and populate them with sample data
3. Use the relationships to query player performance, team statistics, and tournament data

## 💻 Technologies Used

- SQL (DDL & DML)
- Relational Database Design
- Entity-Relationship Modeling
- Database Normalization

## 👥 Project Team

Group 16 - CS22B039

---

*This project demonstrates advanced database design principles and comprehensive cricket data management.*
