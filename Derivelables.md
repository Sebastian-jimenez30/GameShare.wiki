# Deliverable #1

## 1. Team Logo
![2uNn7oj9Y6fAiJDPLgHpWJ3gT5y](https://github.com/user-attachments/assets/f20f335a-e087-47dd-b06f-ae3f10b7ba2a)

## 2. Verbal Model



### Project: GameRent - Video Game E-commerce Platform

#### 2.1. Project Description
GameRent is an e-commerce platform designed for the flexible purchase and rental of digital video games. Its main innovation is allowing users to rent titles by hours or days, providing the opportunity to play without the need to acquire the games permanently. Additionally, it incorporates a shared rental system with friends and a recommendation engine based on the client's hardware capacity, optimizing the gaming experience and ensuring the title's compatibility with the user's equipment.

#### 2.2. Project Scope
The GameRent project will include the following functionalities and services:

- **Purchase and Rental of Video Games**: Users can choose between permanent purchase or rental by hourly or daily slots.
- **Shared Rental**: Players can share their rental with friends, splitting the cost and enjoying it together.
- **Recommendation System**: The platform will suggest games based on the user's hardware capacity and preferences.
- **Secure Payment System**: Integration with secure payment gateways to ensure reliable transactions.
- **Intuitive and Adaptable Interface**: Compatible with mobile and desktop devices to enhance accessibility.
- **User Profiles**: Records of game history, preferences, and personalized settings.

#### 2.3. Involved Actors
- **Users (Players)**: People interested in buying or renting video games flexibly.
- **Platform Administrators**: Responsible for managing content, rentals, purchases, and customer service.
- **Game Developers and Providers**: Companies or independent developers who upload their games to be sold or rented on the platform.
- **Payment Gateways**: Entities that facilitate secure transactions within the platform.

#### 2.4. Proposal Benefits
- **Economic Accessibility**: Allows playing recent titles without the need for a full purchase.
- **Flexibility**: Opportunity to rent by hours or days according to the user's needs.
- **Resource Optimization**: The recommendation system ensures that users only access games compatible with their hardware.
- **Enhanced Social Experience**: Facilitates shared rentals with friends, promoting a collaborative gaming experience.
- **Market Expansion**: Opens new opportunities for independent developers who want to monetize their games flexibly.


## 3. Class Diagram

The following class diagram represents the domain structure of the GameRent application. It includes the main classes related to users, transactions, and games, showing their attributes, methods, and relationships.


```mermaid
classDiagram
    direction LR

    User <|-- Customer
    User <|-- Admin
    Transaction <|-- Purchase
    Transaction <|-- Rental
    Customer "1" -- "*" Transaction : makes
    Purchase "1" -- "1" Game : includes
    Rental "1" -- "1" Game : includes
    Game "1" -- "*" Recommendation : analyzed

    class User {
        +int id
        +string name
        +string email
        +string password
        +string user_type
        +sign_up()
        +log_in()
    }

    class Customer {
        +int loyalty_points
        +string pc_specifications
    }

    class Admin {
        +add_game(Game game)
        +remove_game(Game game)
        +update_game(Game game)
    }

    class Transaction {
        +int id
        +Customer customer
        +float amount
        +string payment_method
        +string bank
        +datetime date
        +process_payment()
    }

    class Purchase {
        +Game game
    }

    class Rental {
        +Game game
        +string rental_type
        +datetime start_date
        +datetime end_date
        +List~Customer~ customers
        +calculate_cost()
        +check_time_remaining()
        +add_customer(Customer customer)
        +split_cost()
    }

    class Game {
        +int id
        +string title
        +string developer
        +float purchase_price
        +float rental_price_per_hour
        +float rental_price_per_day
        +string min_requirements
        +string recommended_requirements
        +bool availability
        +check_availability()
        +compare_requirements(User user) bool
    }

    class Recommendation {
        +int id
        +Customer customer
        +Game game
        +string recommendation_reason
        +generate_recommendation(Customer customer)
    }
```

## 4. Arquitecture diagram

### GameRent Architecture Diagram

```mermaid
graph TD;
    subgraph Client [Frontend - Client]
        UI["📱 UI (HTML, CSS, JS)"]
        API_Request["🔄 API Requests"]
    end

    subgraph Server [Backend - Django]
        subgraph Apps [📦 Django Applications]
            Games[🎮 Games App] 
            Users[👤 Users App] 
            Transactions[💳 Transactions App]
        end

        subgraph Layers [🛠️ Application Layers]
            Views["🌐 Views (Controllers)"]
            Serializers["🔄 Serializers (DRF)"]
            Services["⚙️ Services"]
            Repositories["🗄️ Repositories"]
            Interfaces["🔌 Interfaces"]
        end
    end

    subgraph Database [🗄️ Database - MySQL]
        GamesDB["🎮 Games Table"]
        UsersDB["👤 Users Table"]
        TransactionsDB["💳 Transactions Table"]
    end

    subgraph Authentication [🔐 Authentication]
        DjangoAuth["🔑 Django Auth"]
        JWT["🔐 JWT Tokens"]
    end

    UI -->|Sends Requests| API_Request
    API_Request -->|Django Rest Framework| Views
    Views -->|Serialization| Serializers
    Views -->|Calls| Services
    Services -->|Uses| Repositories
    Services -->|Implements| Interfaces
    Repositories -->|Queries| Database

    DjangoAuth -->|User Management| Users
    JWT -->|Token Generation| DjangoAuth

    Games -->|Game Management| GamesDB
    Users -->|User Management| UsersDB
    Transactions -->|Payment Records| TransactionsDB

