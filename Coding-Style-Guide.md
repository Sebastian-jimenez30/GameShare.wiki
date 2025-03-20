
# GameShare Coding Style Guide

## 1. General Conventions
   - **Language**: Python will be used for backend logic and HTML/CSS/JavaScript for frontend.
   - **Formatting**: Code should follow a clean structure, be well-indented, and easy to read. Use **4 spaces per indentation level** in Python and HTML.
   - **Comments**: Complex code blocks should be commented. Use **docstrings** for functions, methods, and classes.
   - **Naming**: Use **clear and descriptive names** for variables, functions, classes, and methods.

## 2. Python Conventions
   - **PEP8**: Follow the [PEP8](https://peps.python.org/pep-0008/) guidelines for Python coding. This includes:
     - Use **lowercase with underscores** for variables and functions.
     - **Classes** should be named in **PascalCase** (Example: `UserProfile`, `GameCard`).
     - Constants should be in **uppercase with underscores** (Example: `MAX_RENTALS`).
     - Avoid lines longer than **79 characters**.
     - **Whitespace**: Use spaces around operators, after commas, and between functions/methods to improve readability.

   ```python
   def create_user(user_data):
       username = user_data['username']
       if len(username) < 5:
           raise ValueError("Username must be at least 5 characters long.")
   ```

## 3. Django Conventions
   - **Models**: Model names should be **singular and in PascalCase** (Example: `UserProfile`, `GameRental`). Always add a `__str__` method for better readability.
   - **Views**: Views should be clear and responsible for a single task. Prefer using **Class-Based Views (CBVs)** for better reusability and maintainability.
   - **URLs**: URLs should be clear and well-structured. Use **verb-based URLs** like `add`, `edit`, `delete`, `list`.
     - Example URL structure: `/users/edit/<int:id>`, `/games/add/`.
   - **Serializers**: Use **Django REST Framework serializers** for structuring data input and output. Keep serializers in a separate file for better reuse.

   ```python
   from rest_framework import serializers

   class GameSerializer(serializers.ModelSerializer):
       class Meta:
           model = Game
           fields = ['id', 'title', 'developer', 'price']
   ```

## 4. Frontend Conventions
   - **TailwindCSS**: Use **TailwindCSS** for UI creation. Follow Tailwind's class conventions for styling:
     - Use **utility classes** for layout and style (Example: `bg-blue-500`, `text-white`, `p-4`).
     - Keep **HTML clean and semantic**, using proper tags like `header`, `footer`, `main`, `section`, etc.
     - Avoid excessive **custom classes** when Tailwind provides a solution.
     - Use **Tailwind's directives** like `@apply` to combine classes if needed.

   ```html
   <button class="w-full bg-blue-500 hover:bg-blue-600 text-white py-2 rounded-md transition">
       Sign In
   </button>
   ```

## 5. JavaScript Conventions
   - **ES6**: Use **JavaScript ES6** or later for better clarity and code efficiency. Avoid using anonymous functions where possible.
   - **Functions**: Define functions in a way that they have a single responsibility.
   - **ESLint**: Use **ESLint** to check the code quality and consistency.

   ```javascript
   const toggleClass = (element, className) => {
       element.classList.toggle(className);
   };
   ```

## 6. Dependency Management
   - Use **pip** for Python dependencies and **npm** for TailwindCSS.
   - **Requirements**:
     - Create a `requirements.txt` file for Python dependencies.
     - Use **`python -m venv venv`** to create a virtual environment.
     - Run **`npm install`** to install TailwindCSS dependencies.

   ```bash
   pip freeze > requirements.txt
   ```

## 7. Git Best Practices
   - **Frequent Commits**: Commit frequently with descriptive messages.
   - **Commit Messages**: Use structured commit messages:
     - `feat`: New functionality.
     - `fix`: Bug fix.
     - `docs`: Documentation update.
     - `style`: Style changes (no functional changes).
     - `refactor`: Code changes that don't affect functionality.

   ```bash
   git commit -m "feat: Add user authentication"
   ```


---

## Conclusion

This coding style guide aims to provide a consistent structure and clear approach to writing code so that all developers working on the project can maintain a coherent, readable, and scalable codebase. By following these guidelines, we ensure that the project is easier to maintain, debug, and scale.

If you need to add or adjust anything based on the team's workflow, always keep the flexibility to improve the style guide!