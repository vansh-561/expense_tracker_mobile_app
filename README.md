# Kinetic Ledger - Expense Tracker

A premium, modern expense tracking application built for students and young professionals using Android, Kotlin, and Jetpack Compose. This project adheres to Material 3 design principles with a focused, premium fintech aesthetic.

---

## 🚀 Features

- **Dynamic Dashboard:** View your total balance, monthly income, and expenses at a glance.
- **Surgical Transaction Input:** Easily add income or expenses with a modern, bottom-sheet interface.
- **Categorized History:** Track spending with intuitive icons and distinct color-coded indicators.
- **Analytics & Insights:** Visualize spending habits through clean, modern charts.
- **Premium Design System:** Built on the **Inter** font with friendly 24dp rounded corners and tonal elevations.

---

## 🛠️ Tech Stack

- **Language:** Kotlin 2.2.10
- **UI Framework:** Jetpack Compose (BOM 2026.02.01)
- **Architecture:** MVVM (Model-View-ViewModel)
- **Design System:** Material 3 (M3)

---

## 💡 AI Generation Prompts (For Students)

If you want to recreate this app or teach others how to build it using AI assistants (like ChatGPT, Claude, or Gemini), use this sequential prompt guide:

### Step 1: Base Design System & Theme Configuration
```text
Act as an expert Android developer. Create a Jetpack Compose design system configuration for a fintech app named "Kinetic Ledger". 
The design should use Material 3. Use a Primary Blue (#2196F3) for actions, Semantic Green (#4CAF50) for income, and Semantic Red (#F44336) for expenses. 
Use the 'Inter' font or standard Sans-Serif with clear weights (Bold for numbers, Regular for body). 
Define a shape theme with 24dp corners for main cards and 12dp for inputs. Provide the Color.kt, Theme.kt, and Type.kt implementation.
```

### Step 2: Data Model & Repository
```text
Create a data layer for our Expense Tracker app. We need a 'Transaction' data class with fields: id (String), title (String), amount (Double), type (Income/Expense), category (Food, Rent, Entertainment, Utilities, Salary, Miscellaneous), date (Long), and optional note (String). 
Provide a standard Repository interface and a fake/mock repository implementation with sample data for a student's monthly budget so we can test the UI.
```

### Step 3: Main Dashboard UI
```text
Design a Dashboard screen in Jetpack Compose using the defined theme. It should feature:
1. A top header with a greeting ("Hello, Student!").
2. A premium 'Total Balance' card using a soft gradient or primary color background, displaying the total balance, monthly income, and monthly expenses.
3. A "Recent Transactions" section displaying a list of the last 3-4 transactions with circular category icons and colored amount text (Green for income, Red for expense).
4. A Floating Action Button (FAB) with a '+' icon to add a transaction.
```

### Step 4: Transaction History Screen
```text
Create a "Transaction History" screen that lists all transactions grouped by date. Include a simple search bar at the top and filter chips to switch between "All", "Income", and "Expense". Ensure the list items use whitespace instead of dividers for a modern, clean look.
```

### Step 5: Add Transaction Bottom Sheet
```text
Implement an "Add Transaction" Bottom Sheet component. It should allow the user to:
1. Toggle between "Expense" and "Income".
2. Input an amount using a large fintech-style numeric field.
3. Input a title/description.
4. Select a category using a scrollable row of choice chips.
5. Save the transaction. Ensure fields have validation (e.g., amount > 0).
```

### Step 6: Analytics & Charts Screen
```text
Create an Analytics screen that displays a summary of spending. Implement a simple, custom canvas-based Pie Chart or stacked Bar Chart in Jetpack Compose to show the percentage of expenses spent on each category (e.g., 40% Rent, 30% Food). Add a list below the chart detailing the total spent per category.
```

---

## 🛠️ Setup Instructions

1. Clone this repository.
2. Open the project in **Android Studio (Hedgehog or newer)**.
3. Let Gradle sync complete.
4. Run the application on an emulator or physical device running Android 8.0 (API 26) or higher.
