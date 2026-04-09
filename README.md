# Event Parking System – Database Design

This repository contains an ER diagram for a multi-zone parking system designed for a large-scale event like Comic-Con.

The system models vehicle entry, parking allocation, sessions, tickets, and payments in a structured and scalable way.

---

## ER Diagram

![ER Diagram](./assets/ER_Diagram.png)

---

## Problem Overview

A large event venue needs to manage:

- Vehicle entry and exit
- Parking zones and levels
- Slot allocation based on vehicle type
- Reserved parking categories (VIP, staff, EV, etc.)
- Parking sessions and tickets
- Payment tracking

---

## Core Entities

- Vehicle
- Vehicle Category
- Zones
- Slots
- Parking Ticket
- Parking Session
- Payment

---

## Key Relationships

- One vehicle → multiple parking sessions
- One slot → reused across multiple sessions
- Zones → contain multiple parking slots
- Parking session → linked with ticket and vehicle
- Payment → linked with parking session
- Vehicle categories → define parking requirements

---

## Design Highlights

- Separated **parking session** (entry/exit tracking) from **ticket generation**
- Designed reusable **parking slots across multiple sessions**
- Handled **vehicle categories and special access (VIP, EV, etc.)**
- Structured system to track **availability and allocation of slots**

---

## Learning Outcome

- Improved ability to model real-world systems with constraints
- Better understanding of state tracking (entry/exit, availability)
- Practiced designing reusable and scalable entities

---

## Status

This is a learning project (Day 4 of database design practice).  
Open to feedback and improvements.
