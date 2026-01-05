# VEHICLE RENTAL SYSTEM (Database & SQL)

This repository contains the database schema, sample data, and SQL queries for a **Vehicle Rental System** assignment.

## Overview

The project demonstrates:

- Relational database design
- Use of primary keys and foreign keys
- SQL queries using JOIN, WHERE, GROUP BY, and HAVING

## Tables

- **users**: Stores user information and roles (`admin`, `customer`)
- **vehicles**: Stores vehicle details, rental price, and availability status
- **bookings**: Stores booking records linking users and vehicles

## Schema

The database schema is created using PostgreSQL with proper constraints such as:

- PRIMARY KEY
- UNIQUE
- CHECK
- FOREIGN KEY

All table creation, alteration, and data insertion queries are included in the SQL file.

## Sample Data

Sample records are inserted into:

- users
- vehicles
- bookings

This data is used to test and validate the queries.

## SQL Queries

The following queries are implemented:

1. Retrieve booking information with customer name and vehicle name (JOIN)
2. Find all vehicles that have never been booked
3. Retrieve all available vehicles of a specific type
4. Find vehicles that have more than 2 bookings using aggregation

## How to Use

1. Create the database in PostgreSQL
2. Run the SQL file to create tables and insert data
3. Execute the queries to verify the results

## Tools Used

- PostgreSQL
- Beekeeper Studio

## ERD LINK

- https://lucid.app/lucidchart/b3d9d81e-7d1a-4cd6-bf0c-662414da35e8/edit?invitationId=inv_d7046483-2b5c-458f-b079-23a8eacd5121&page=0_0#
