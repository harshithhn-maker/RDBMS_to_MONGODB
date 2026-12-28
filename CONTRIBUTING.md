Contributing to Relational DB to MongoDB Schema Converter

Welcome! Thanks for helping build this project. This tool takes relational database table structures (CREATE TABLE SQL or JSON) and converts them into MongoDB document schemas, allowing users to choose between Embedded or Referenced designs based on table relationships.

🏗️ Project Architecture

To keep our work organized without merge conflicts, the project is split into four independent modules:
1. parser/ — Parses raw SQL CREATE TABLE statements into a clean Python dictionary format.
2. analyzer/ — Detects 1:1, 1:N, and M:N (junction table) relationships using Primary and Foreign Keys.
3. converter/ — Applies the user's choice (Embed vs. Reference) and maps SQL data types to MongoDB BSON types.
4. ui/ — Handles user interaction (CLI prompts or Streamlit/web interface) and exports the final JSON schema.

🚀 Getting Started in VS Code


1. Clone the Repository

1. Open VS Code.
2. Click the Source Control icon on the left sidebar (or press Ctrl + Shift + G).
3. Click Clone Repository, paste <YOUR_GITHUB_REPO_URL>, and choose a folder on your computer.
4. Click Open when VS Code asks to open the cloned repository.

2. Set Up Python Environment

1. Press Ctrl + Shift + P to open the Command Palette.
2. Type and select Python: Create Environment.
3. Choose Venv, select your Python interpreter, and check requirements.txt if prompted so VS Code installs all dependencies automatically.

🌿 How to Contribute (VS Code Source Control Workflow)

Please do not commit directly to main. Follow these steps in VS Code for every new feature or bug fix:
1. Sync with main first:
	• Look at the bottom-left corner of VS Code to make sure you are on main.
	• Click the Sync Changes (circular arrows) icon next to main to pull your teammates' latest updates.
2. Create a new branch:
	• Click main in the bottom-left corner of VS Code.
	• Select + Create new branch... from the menu at the top.
	• Name it feature/your-feature-name (e.g., feature/sql-parser) and press Enter.
3. Write your code and save your files (Ctrl + S).
4. Stage and Commit your changes:
	• Open the Source Control sidebar (Ctrl + Shift + G).
	• Under Changes, click the + icon next to your modified files to stage them.
	• Type a clear message in the text box at the top (e.g., Add: SQL table parser).
	• Click the blue Commit button.
5. Publish your branch to GitHub:
	• Click the blue Publish Branch button in the Source Control sidebar.
6. Open a Pull Request (PR):
	• VS Code will show a popup in the bottom-right corner saying "Create Pull Request"—click it (or open the repo on GitHub in your browser and click Compare & pull request).
	• Briefly describe what you built and ask a teammate to review and merge it into main.

📌 Team Collaboration Rules

• Claim an Issue First: Check the Issues tab on GitHub and assign yourself to a task before starting so two people don't build the same thing.
• Keep Code Modular: Keep parsing, relationship logic, and UI code in separate files so we don't overwrite each other's work.
• Write Clear Commit Messages: Start commit messages with Add:, Fix:, Update:, or Docs: so everyone can follow the project history easily.
