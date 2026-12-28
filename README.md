# Telecom relational model

## Project overview

This project presents a data model for the Business Support System (BSS) of a mobile telephony company, designed to simulate the core operations of a mobile operator. The model covers subscribers, plans, packages, services, billing, recharges and usage records. It provides a basis for understanding telecom operations at the database level.

### Objective

The main goal is to explore how telecom systems are built and how they work. This includes how subscriber data, service packages, balances and usage details interact in a mobile network. The project also shows relational modelling in MySQL in practice, with relationships and referential integrity.

### Main features

- Subscriber management, including IMSI, MSISDN and account status.
- Representation of plans, packages and services (voice, SMS, data).
- Tracking of subscriptions, digital wallets, recharges and package transactions.
- Recording of CDRs (Call Detail Records) and service usage, including detailed transaction history.
- Tariffs, rating and billing logic that reflect real telecom operations.
- Support for prepaid and postpaid models, including balance updates and package expiry.
- A modular structure that allows telecom processes to be extended and analysed.

### Technologies

- Database: MySQL (InnoDB engine)
- Modelling tool: MySQL Workbench

Schema reference for the MySQL database `mydb` (InnoDB, utf8), based on the MySQL Workbench forward-engineering script.

## Overview

The database supports a mobile operator. It holds subscribers and their SIMs, plans and packages, balances, wallet payments, usage records, rating and invoicing. It has 30 tables.

| Area | Tables |
| --- | --- |
| Subscribers and network | subscribers, sims, contracts, mobile_country_codes, mobile_network_codes |
| Product catalogue | plans, subscriber_plans, services, package_categories, packages, package_services, tariffs |
| Packages and balances | subscriber_packages, service_balances, comulative_balances |
| Money | wallets, vouchers, transactions, wallet_transactions, credit_recharges, credit_transactions, package_transactions, service_transactions |
| Usage and billing | consumption_detail_records, call_details, call_results, sms_details, ratings, invoices, recipts |

In the tables below, PK means primary key, FK means foreign key and UQ means unique.

## How the main flows work

These flows are inferred from the table structure. The script does not define business rules, so please confirm them.

- **Onboarding:** a subscriber gets a SIM tied to a network code, a contract for that SIM, a plan and a wallet.
- **Recharge:** a `transactions` row is extended by a `wallet_transactions` row and then a `credit_recharges` row, all with the same `id`. The recharge points to a voucher.
- **Package purchase:** the wallet is debited, a `subscriber_packages` row is created, and `package_transactions` records the payer and beneficiary. Each included service gets a `service_balances` row.
- **Usage and billing:** each event creates a consumption detail record (CDR) with call or SMS details. `ratings` prices it with a tariff and can attach it to an invoice.

## Subscribers and network

### `subscribers`

The customers of the operator.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| imsi | SMALLINT | Unique |
| msisdn | VARCHAR(45) | Unique, phone number |
| status | ENUM | active, inactive, suspended |
| name | VARCHAR(45) |  |
| email | VARCHAR(45) |  |

### `sims`

SIM cards and the subscriber holding each one.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| mnc_id | INT | FK → `mobile_network_codes.id` |
| mcc_id | INT | FK → `mobile_country_codes.id` |
| subscriber_id | INT | FK → `subscribers.id` |

### `contracts`

Agreements linking a subscriber to a SIM.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| subscriber_id | INT | FK → `subscribers.id` |
| status | ENUM | suspended, expired, active, inactive |
| start_date | DATETIME |  |
| end_date | DATETIME |  |
| sim_id | INT | FK → `sims.id` |

### `mobile_country_codes`

Country codes used by mobile networks.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| mcc | INT UNSIGNED | Unique |
| country_code | VARCHAR(45) |  |
| country | INT |  |
| iso_alpha_2 | VARCHAR(45) |  |
| iso_alpha_3 | VARCHAR(45) |  |
| iso_numeric | VARCHAR(45) |  |

### `mobile_network_codes`

Mobile operators in each country.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| mnc | INT | Network code |
| usage | VARCHAR(45) |  |
| mobile_country_code_id | INT | FK → `mobile_country_codes.id` |
| provider_name | VARCHAR(45) |  |

## Product catalogue

### `plans`

Prepaid and postpaid plans.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| type | ENUM | pre_paid, post_paid |
| name | VARCHAR(45) |  |

### `subscriber_plans`

Which plan each subscriber has or had. It has no primary key.

| Column | Type | Notes |
| --- | --- | --- |
| plan_id | INT | FK → `plans.id` |
| status | ENUM | active, expired, cancelled, migrated |
| start_date | DATETIME |  |
| end_date | DATETIME |  |
| subscriber_id | INT | FK → `subscribers.id` |

### `services`

Services sold by the operator.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| name | VARCHAR(50) |  |
| type | ENUM | sms, data, voice |

### `package_categories`

Package duration types.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| name | ENUM | hour, daily, weekly, monthly, infinite, custom |

### `packages`

Bundles that customers can buy.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| name | VARCHAR(45) |  |
| price | DECIMAL(10,2) |  |
| type | ENUM | single_service, multi_service |
| category_id | INT | FK → `package_categories.id` |
| plan_id | INT | FK → `plans.id` |
| is_unlimited | TINYINT |  |

### `package_services`

What each bundle includes.

| Column | Type | Notes |
| --- | --- | --- |
| package_id | INT | FK → `packages.id` |
| service_id | INT | FK → `services.id` |
| validity | INT | Unit not stored |
| amount | INT | Unit not stored |
| id | INT | PK |
| category | ENUM | daily, weekly, monthly, infinite, custom |
| is_unlimited | TINYINT |  |

### `tariffs`

The price of each service under each plan.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| service_id | INT | FK → `services.id` |
| plan_id | INT | FK → `plans.id` |
| type | ENUM | per_sec, per_min, per_sms, per_mb, per_kb |
| price | DECIMAL(10,2) |  |
| init_step | INT | First charging step |
| step | INT | Following steps |
| rounding_type | ENUM | down, up |
| name | VARCHAR(45) |  |

## Packages and balances

### `subscriber_packages`

Bundles bought or received by subscribers.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| package_id | INT | FK → `packages.id` |
| status | ENUM | active, expired, finished, extended |
| type | ENUM | root, extension |
| position | INT |  |
| expire_date | DATETIME |  |
| parent_id | INT | FK → `subscriber_packages.id` |
| start_date | DATETIME |  |
| subscriber_id | INT | FK → `subscribers.id` |

### `service_balances`

How much of each bundled service is used and left.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| package_service_id | INT | FK → `package_services.id` |
| total_used | INT |  |
| remain | INT |  |
| allocated | INT |  |
| status | ENUM | active, extended, expired, finished |
| subscriber_package_id | INT | FK → `subscriber_packages.id` |
| expire_date | DATETIME |  |
| parent_id | INT | FK → `service_balances.id` |
| position | INT |  |
| type | ENUM | root, extenstion |
| remain_at_extention | DECIMAL(10,2) |  |
| comulative_balance_id | INT | FK → `comulative_balances.id` |

### `comulative_balances`

Total balance per subscriber and package category.

| Column | Type | Notes |
| --- | --- | --- |
| package_category_id | INT | FK → `package_categories.id` |
| balance | DECIMAL(10,2) |  |
| subscriber_id | INT | FK → `subscribers.id` |
| id | INT | PK |

## Money

### `wallets`

The money each subscriber has available.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| balance | DECIMAL(10,2) |  |
| subscriber_id | INT | FK → `subscribers.id` |

### `vouchers`

Recharge codes.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| code | INT |  |
| amount | DECIMAL(10,2) |  |
| status | ENUM | active, used, expired |
| used_at | DATETIME |  |
| type | ENUM | digital, phisycal |

### `transactions`

Payments made by or for a subscriber.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| type | ENUM | wallet, package |
| amount | DECIMAL | No decimal places |
| status | ENUM | paid, pending, failed |
| subscriber_id | INT | FK → `subscribers.id` |

### `wallet_transactions`

Money moving in or out of a wallet.

| Column | Type | Notes |
| --- | --- | --- |
| type | ENUM | package_purchase, credit_purchase, credit_receive, credit_transfer |
| wallet_id | INT | FK → `wallets.id` |
| amount | INT |  |
| status | ENUM | paid, pending, failed |
| balance_before | DECIMAL(10,2) |  |
| balance_after | DECIMAL(10,2) |  |
| id | INT | PK, FK → `transactions.id` |

### `credit_recharges`

Top-ups that add money to a wallet.

| Column | Type | Notes |
| --- | --- | --- |
| type | ENUM | voucher, mobile_wallet, bank |
| voucher_id | INT | FK → `vouchers.id` |
| id | INT | PK, FK → `wallet_transactions.id` |

### `credit_transactions`

Credit sent from one subscriber to another.

| Column | Type | Notes |
| --- | --- | --- |
| sender_id | INT | FK → `subscribers.id` |
| receiver_id | INT | FK → `subscribers.id` |
| type | ENUM | credit_transfer, credit_receive |
| id | INT | PK, FK → `wallet_transactions.id` |

### `package_transactions`

Who paid for a bundle and who received it.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| payer_id | INT | FK → `subscribers.id` |
| beneficiary_id | INT | FK → `subscribers.id` |
| type | ENUM | package_purchase, package_receive |
| subscriber_package_id | INT | FK → `subscriber_packages.id` |
| wallet_transaction_id | INT | FK → `wallet_transactions.id` |

### `service_transactions`

SMS, data or voice units transferred between subscribers.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| service_id | INT | FK → `services.id` |
| amount | INT |  |
| sender_id | INT | FK → `subscribers.id` |
| reciever_id | INT | FK → `subscribers.id` |
| type | ENUM | transfer, receive |
| balance_after | DECIMAL(10,2) |  |
| balance_before | DECIMAL(10,2) |  |

## Usage and billing

### `consumption_detail_records`

A record of each call, SMS or data use.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| calling_party_id | INT | FK → `subscribers.id` |
| called_party_id | INT | FK → `subscribers.id` |
| service_id | INT | FK → `services.id` |
| type | ENUM | sms, voice, data |
| imsi_snapshot | VARCHAR(45) |  |
| mcc | CHAR(3) |  |
| mnc | CHAR(3) |  |

### `call_details`

Timing, duration and charge of each call.

| Column | Type | Notes |
| --- | --- | --- |
| consumption_detail_record_id | INT | PK, FK → `consumption_detail_records.id` |
| duration | VARCHAR(45) |  |
| start_time | DATETIME |  |
| end_time | DATETIME |  |
| charget_amount | DECIMAL(10,2) |  |
| call_result_id | INT | FK → `call_results.id` |

### `call_results`

Possible call outcomes.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| name | VARCHAR(45) |  |
| code | INT |  |

### `sms_details`

The length of each SMS.

| Column | Type | Notes |
| --- | --- | --- |
| length | INT |  |
| consumption_detail_record_id | INT | PK, FK → `consumption_detail_records.id` |

### `ratings`

The calculated cost of each usage record.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| tariff_id | INT | FK → `tariffs.id` |
| cdr_id | INT | FK → `consumption_detail_records.id` |
| cost | DECIMAL(10,2) |  |
| quantity | DECIMAL(10,2) |  |
| date | DATETIME |  |
| invoice_id | INT | FK → `invoices.id`, optional |

### `invoices`

Bills issued to subscribers.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| code | VARCHAR(45) |  |
| subscriber_id | INT | FK → `subscribers.id` |
| status | ENUM | pending, paid, due |
| start_date | DATETIME |  |
| end_date | DATETIME |  |
| amout | DECIMAL(10,2) |  |

### `recipts`

Receipts linked to invoices.

| Column | Type | Notes |
| --- | --- | --- |
| id | INT | PK |
| invoice_id | INT | FK → `invoices.id` |
| code | VARCHAR(45) |  |
