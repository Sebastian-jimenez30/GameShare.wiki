

This section details the four unique functionalities that differentiate **GameShare** from traditional game rental platforms. These features add value to users by improving their experience and usability.

---

## **1. Hardware-Based Game Recommendations** 🖥️🎮  

### **Description**  
This feature recommends games based on the user's hardware specifications. When a user registers their system components (CPU, GPU, RAM, etc.), the platform automatically filters and suggests games that will run optimally.

### **Implementation**  
- **Model:** `HardwareProfile` in the `recommend_games` function.  
- **Controllers:** `GameRecommendationController`, where hardware compatibility is validated, and recommendations are generated.  
- **Routes:** `/recommendations/games` in `games/routes`.  
- **Services:**  
  - `HardwareRecommendationService`, responsible for analyzing hardware and fetching game recommendations.  

---
## **2. Shared Game Rental** 

### **Description**  
Users can share the cost of renting a game, allowing multiple people to access it simultaneously. This is useful for friends who want to play together but don’t want to pay the full price individually.

### **Implementation**  
- **Model:** `SharedRental` in the `splitRental` function.  
- **Controllers:** `SharedRentalController`, which validates participants and processes payments.  
- **Routes:** `/rentals/shared` in `rentals/routes`.  
- **Services:**  
  - `SharedRentalService`, which handles rental splitting logic and access permissions.  

---

## **3. Invoice Generation in PDF** 

### **Description**  
After completing a rental transaction, users receive a downloadable **PDF invoice** containing details like the games rented, rental duration, total cost, and applicable taxes.

### **Implementation**  
- **Model:** `Invoice` in the `generatePDF` function.  
- **Controllers:** `InvoiceController`, responsible for formatting and generating the PDF.  
- **Routes:** `/payments/invoice/{id}` in `payments/routes`.  
- **Services:**  
  - `PDFService`, which handles the PDF generation logic.  

---

## **4. Top 3 Most Rented Games**   

### **Description**  
A section on the home page displays the **top three most rented games** in real time, helping users discover popular titles.

### **Implementation**  
- **Model:** `Game` in the `getTopRented` function.  
- **Controllers:** `GameController`, where the method for fetching rental statistics is called.  
- **Routes:** `/games/top-rented` in `games/routes`.  
- **Services:**  
  - `GameStatsService`, responsible for analyzing rental data and ranking games.  
