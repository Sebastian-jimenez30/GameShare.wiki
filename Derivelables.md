# Deliverable #1

## 1. Team Logo
![2uNn7oj9Y6fAiJDPLgHpWJ3gT5y](https://github.com/user-attachments/assets/f20f335a-e087-47dd-b06f-ae3f10b7ba2a)

## 2. Verbal Model



### Project: GameShare - Video Game E-commerce Platform

#### 2.1. Project Description
GameShare is an e-commerce platform designed for the flexible purchase and rental of digital video games. Its main innovation is allowing users to rent titles by hours or days, providing the opportunity to play without the need to acquire the games permanently. Additionally, it incorporates a shared rental system with friends and a recommendation engine based on the client's hardware capacity, optimizing the gaming experience and ensuring the title's compatibility with the user's equipment.

#### 2.2. Project Scope
The GameShare project will include the following functionalities and services:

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

The following class diagram represents the domain structure of the GameShare application. It includes the main classes related to users, transactions, and games, showing their attributes, methods, and relationships.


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




### GameShare Project Architecture: Detailed Explanation

### 4.1. **General Overview**
The **GameShare** project follows a modular architecture pattern. The application is divided into multiple **Django apps**, each of which encapsulates a specific area of functionality such as user management, game catalog, transaction handling, and shared rental functionalities. The system makes use of the **Repository**, **Service**, and **Interface** patterns to separate the concerns of data access, business logic, and user interface, making the codebase more maintainable, scalable, and easier to test.

## 4.2. **Django Apps Structure**
Each **Django app** is responsible for a specific domain of functionality. Below is a description of each app, its purpose, and how it fits into the overall architecture.

### 4.2.1 **Users App (`apps.users`)**
   - **Responsibility**: Manages everything related to user accounts, including registration, login, and user profile.
   - **Key Features**:
     - **Models**: Defines `User`, `Customer`, and `AdminProfile` to manage user data.
     - **Views**: Handles user login, registration, user library, and profile management.
     - **Interfaces & Repositories**: Uses **IUserRepository** and **ICustomerRepository** to abstract the data access layer.
     - **Services**: The **UserService** encapsulates business logic such as user creation, authentication, and profile management.
   - **Files**:
     - **models.py**: User-related models.
     - **views.py**: Views to handle registration and login processes.
     - **services.py**: Contains the logic for managing users, including creating a user and authenticating.

### 4.2.2 **Games App (`apps.games`)**
   - **Responsibility**: Manages the game catalog and provides operations for creating, updating, and listing games.
   - **Key Features**:
     - **Models**: The `Game` model holds information about each game, including title, developer, price, and image.
     - **Views**: Displays game details and lists available games in the catalog.
     - **Interfaces & Repositories**: Uses **IGameRepository** for abstraction, allowing the easy switching of the data layer.
     - **Services**: Handles game-related business logic such as creating and fetching games.
   - **Files**:
     - **models.py**: Contains the definition of the `Game` model.
     - **views.py**: Displays the catalog and handles game creation and editing for admins.
     - **services.py**: Contains logic to manage games, such as adding and fetching games.

### 4.2.3 **Transactions App (`apps.transactions`)**
   - **Responsibility**: Handles all aspects of transactions, including renting, purchasing, and shared rentals of games.
   - **Key Features**:
     - **Models**: 
       - `Cart`: Manages the items (games) that users have added to their cart.
       - `Rental`, `Purchase`, and `SharedRental`: Tracks different types of transactions.
       - `SharedRentalPayment`: Tracks payment status for shared rentals.
     - **Views**: Provides the ability to add games to the cart, check out, and view shared rental details.
     - **Interfaces & Repositories**: Uses **ITransactionRepository** and **IRentalRepository** to abstract data operations related to transactions and rentals.
     - **Services**: Includes the core business logic to handle adding/removing items from the cart, processing checkout, and handling shared rentals.
   - **Files**:
     - **models.py**: Contains models like `Rental`, `SharedRental`, and `SharedRentalPayment`.
     - **views.py**: Manages cart and checkout views.
     - **services.py**: Contains the logic for handling transactions.

### 4.2.4 **Shared Rentals App (`apps.transactions.shared_rental`)**
   - **Responsibility**: Manages shared rentals, where multiple users can rent the same game and share the costs.
   - **Key Features**:
     - **Models**:
       - `SharedRental`: Represents the shared rental transaction.
       - `SharedRentalPayment`: Represents the individual payments for a shared rental.
     - **Views**: Handles the viewing of shared rental details and updating payment statuses.
     - **Services**: Contains logic to check whether all users in a shared rental have paid, and if the game is available for download.
   - **Files**:
     - **models.py**: Defines `SharedRental` and `SharedRentalPayment` models.
     - **views.py**: Displays details of the shared rentals and payment status.
     - **services.py**: Contains logic for shared rental payments and availability.

## 4.3. **Frontend Architecture**
   The frontend is built with **HTML**, **TailwindCSS**, and **JavaScript**. It aims to provide a responsive, intuitive, and clean user experience. The frontend interacts with the backend via Django templates and form submissions.

### 4.3.1 **TailwindCSS**
   - **Responsibility**: TailwindCSS is used to create a responsive and modern UI. The utility-first approach in Tailwind allows for quick styling directly in the HTML.
   - **Customizations**: The project's custom styles are minimal, relying mostly on the default Tailwind utilities.
   - **Responsive Design**: Tailwind’s responsive features ensure the site adapts well to different screen sizes, from mobile to desktop.

### 4.3.2 **HTML & Django Templates**
   - **Responsibility**: Django templates are used to render dynamic content on the frontend.
   - **Base Template**: The `base.html` template contains common structure for all pages (like navigation and footer).
   - **Modular Templates**: Templates are modular, and components like game cards and form inputs are included in the main templates.
   - **Dynamic Content**: Content like game details and user data is dynamically populated using Django’s template tags.

### 4.3.3 **JavaScript**
   - **Responsibility**: Adds interactivity and improves user experience.
   - **Dynamic Content Rendering**: JavaScript is used for dynamically showing/hiding game categories (Purchased, Rented, Shared Rentals).
   - **Autocomplete**: Implements user search autocomplete functionality for shared rentals.

## 4.4. **Repositories, Services, and Interfaces**

### 4.4.1 **Repository Pattern**
   The repository pattern is used to separate the data access logic from the business logic, ensuring a clean separation of concerns. Repositories are defined for each major model or entity, providing an interface for interacting with the database. This abstraction allows for easier testing, maintenance, and swapping out of data layers if needed.

   **Example**:
   - `UserRepository`: Provides methods to create, get, and authenticate users.
   - `GameRepository`: Provides methods to create, update, and fetch games.
   - `TransactionRepository`: Handles cart management, checkout, and transactions.

### 4.4.2 **Service Layer**
   The service layer contains the business logic. It interacts with the repositories to fetch or modify data, encapsulating all necessary logic. The services orchestrate the workflows for different actions, such as:
   - **UserService**: Handles user registration and authentication logic.
   - **GameService**: Manages business rules related to game transactions.
   - **TransactionService**: Handles the process of adding items to the cart, checking out, and processing shared rental payments.

### 4.4.3 **Interfaces**
   Interfaces are used to define abstract methods that the repositories implement. This enforces consistency in how data is accessed and ensures that any changes to the data access layer do not directly affect the business logic.

## 4.5. **Security and Validation**

### 4.5.1 **Authentication & Authorization**
   - **User Authentication**: The project uses Django's built-in user authentication system to handle login, registration, and session management.
   - **Permissions**: Admin users have the ability to create, edit, and delete games, while regular users can rent, purchase, and view games.

### 4.5.2 **Data Validation**
   - **Forms**: Django forms are used to validate user input, ensuring that only valid data is processed.
   - **CSRF Protection**: All forms are protected against Cross-Site Request Forgery (CSRF) attacks using Django's CSRF tokens.

### 4.5.3 **Secure Payment Handling**
   - **Shared Rental Payments**: Payment status is carefully tracked for shared rentals, ensuring that games can only be downloaded once all users have paid their share.

## 4.6. **Database Design**
   The database uses a **relational model**, with tables corresponding to the different models in the application. For instance:
   - **User** table stores the user data.
   - **Game** table holds details about games.
   - **Rental** table tracks individual rental transactions.
   - **SharedRental** tracks shared rentals, and **SharedRentalPayment** tracks payment statuses for each user in a shared rental.


## Conclusion
The **GameShare** project follows a well-structured, modular architecture that ensures scalability, maintainability, and ease of testing. The separation of concerns through Django apps, repositories, services, and interfaces, along with the use of TailwindCSS for styling, creates a solid foundation for building and maintaining a robust web application.


### GameShare Architecture Diagram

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
            SharedRentals[🤝 Shared Rentals App]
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
        SharedRentalsDB["🤝 Shared Rentals Table"]
        PaymentsDB["💸 Payments Table"]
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
    SharedRentals -->|Shared Rental Management| SharedRentalsDB
    SharedRentals -->|Payment Tracking| PaymentsDB
```

---

### Logic separation diagram

```mermaid
graph TD;
    subgraph Layer1 [Repository Layer]
        GameRepo["Game Repository"]
        UserRepo["User Repository"]
        TransactionRepo["Transaction Repository"]
    end

    subgraph Layer2 [Service Layer]
        GameService["Game Service"]
        UserService["User Service"]
        TransactionService["Transaction Service"]
    end

    subgraph Layer3 [Views Layer]
        GameView["Game View"]
        UserView["User View"]
        TransactionView["Transaction View"]
    end

    GameService -->|Calls| GameRepo
    UserService -->|Calls| UserRepo
    TransactionService -->|Calls| TransactionRepo

    GameView -->|Uses| GameService
    UserView -->|Uses| UserService
    TransactionView -->|Uses| TransactionService
```

---

### Database architecture

```mermaid
erDiagram
    USERS {
        int id PK
        string username
        string email
        string password
    }
    GAMES {
        int id PK
        string title
        string developer
        float price
        string image_url
    }
    TRANSACTIONS {
        int id PK
        int user_id FK
        string transaction_type
        float total_price
        string status
    }
    SHARED_RENTALS {
        int id PK
        int game_id FK
        string rental_type
        string status
    }
    PAYMENTS {
        int id PK
        int user_id FK
        int shared_rental_id FK
        float amount
        string payment_status
    }

    USERS ||--o| TRANSACTIONS : has
    GAMES ||--o| TRANSACTIONS : includes
    SHARED_RENTALS ||--o| GAMES : involves
    PAYMENTS ||--o| USERS : belongs_to
    PAYMENTS ||--o| SHARED_RENTALS : tracks
