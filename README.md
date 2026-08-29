# Airline Distribution Platform

A full-stack airline operations platform for managing flights, disruptions, passenger bookings, and rebooking workflows.

## Technologies

- Java 21+
- Spring Boot
- Spring Data JPA
- PostgreSQL
- RabbitMQ
- Flyway
- React
- JavaScript
- Sass
- Docker
- Maven

## Project Structure

airline-disruption-platform.  
├── backend/  
├── frontend/  
├── docker-compose.yml  
└── README.md

## Run

Start PostgreSQL and RabbitMQ:
`docker compose up -d`

Start backend:  
`cd backend`  
`./mvnw spring-boot:run`

Backend API runs on:
`
http://localhost:8080`
