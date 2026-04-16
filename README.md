# Merchant Onboarding System

## Problem
The same NID can be used to create multiple merchant accounts, creating duplication and fraud risk.

## Issues
- Duplicate merchant profiles
- Fraudulent account creation
- Difficult tracking of merchant identity

## Solution
- One NID = One person (unique)
- One person = Multiple merchants allowed
- Separate person and merchant entity

## System Flow
1. User provides NID during registration
2. System checks if NID already exists
3. If exists → link new merchant to existing person
4. If not → create new verified person
5. Merchant onboarding continues

## Database Design (Basic)
- persons table (NID unique)
- merchants table
- merchant_persons relation table

##  Goal
To ensure proper KYC, reduce fraud, and allow flexibility for multiple businesses under one person.
##  System Flow
1. User provides NID during registration
2. System checks if NID already exists
3. If exists → link new merchant to existing person
4. If not → create new verified person
5. Merchant onboarding continues
## Goal
To ensure proper KYC, reduce fraud, and allow flexibility for multiple businesses under one person.
