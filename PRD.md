# Product Requirements Document (PRD): Kinetic Ledger - Expense Tracker

## 1. Product Overview
**Kinetic Ledger** is a premium, student-centric expense tracking mobile application designed to simplify financial management. It provides a clean, modern interface for tracking income and expenses, visualizing spending patterns, and maintaining financial control.

## 2. Target Audience
- **Students:** Needing a simple way to track limited budgets and allowances.
- **Young Professionals:** Focused on modern, efficient, and aesthetically pleasing financial tools.
- **Digital Natives:** Users who appreciate Material 3 design and fluid mobile experiences.

## 3. Key Features

### 3.1 Splash Screen
- Branded entry point with the app logo.
- Smooth transition to the Dashboard.

### 3.2 Dashboard
- **Total Balance Overview:** A prominent card showing current available funds.
- **Income vs. Expense Summary:** Quick visual check of the month's financial flow.
- **Recent Transactions:** A preview of the last few entries for quick reference.

### 3.3 Transaction Management
- **Add Transaction:** Support for both Income and Expense types.
- **Category Selection:** Predetermined categories (Food, Rent, Entertainment, etc.) with icons.
- **Date & Note:** Ability to specify when the transaction occurred and add a brief description.

### 3.4 Transaction History
- Full chronological list of all financial activities.
- Visual indicators for Income (Green) and Expenses (Red).

### 3.5 Analytics & Insights
- Visual charts (Pie/Bar) to show spending by category.
- Monthly/Weekly trends to help users identify saving opportunities.

## 4. User Experience (UX) & Design
- **Design System:** Based on **Modern Material 3 (M3)**.
- **Color Palette:** 
    - Primary Blue (#2196F3) for navigation/actions.
    - Semantic Green (#4CAF50) for Income.
    - Semantic Red (#F44336) for Expenses.
- **Typography:** **Inter** font for high legibility.
- **Shapes:** Large corner radii (24dp for cards) for a friendly, approachable feel.
- **Interaction:** Use of Bottom Sheets for inputs to keep the context visible.

## 5. Technical Stack
- **Language:** Kotlin
- **UI Framework:** Jetpack Compose (Modern, declarative UI)
- **Design Pattern:** MVVM (Model-View-ViewModel) for clean separation of concerns.
- **Local Storage:** Room Database (for persistent transaction storage).
- **Theming:** Material 3 with Custom Tonal Palettes.

## 6. Future Scope
- **Cloud Sync:** Backup data across multiple devices.
- **Budgeting Goals:** Set limits for specific categories and receive alerts.
- **Receipt Scanning:** OCR-based expense entry.
- **Shared Ledgers:** For roommates or couples to track shared expenses.
