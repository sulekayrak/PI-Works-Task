# User Interface Specification: User Management Screen

## 1. Overview
This document outlines the functional and technical specifications for the User Management interface. The screen allows administrators to view, filter, and create/edit users within the system.

## 2. Page Layout & Initial State
- **Left Panel:** A data grid displaying the list of existing users.
- **Right Panel:** A form for creating a "New User" or editing an existing one.
- **Initial State:** - The user list should be populated via an API call.
    - The "Hide Disabled User" checkbox should be checked by default.
    - The "New User" form should be empty or show placeholder text.

## 3. UI Components & Behavior

### 3.1. Top Toolbar
- **[+ New User] Button:** - **Type:** Primary Button.
    - **Action:** Clears the right-hand form to allow entry for a new record.
- **"Hide Disabled User" Checkbox:**
    - **Behavior:** When checked, the data grid filters out rows where `Enabled == false`. When unchecked, all users are displayed.

### 3.2. User Data Grid (Left Table)
- **Columns:** ID, User Name, Email, Enabled.
- **Features:**
    - **Sorting:** Each column header includes up/down arrows for sorting.
    - **Filtering:** Each column header has a filter icon to search/filter specific data within that column.
    - **Selection:** Clicking a row highlights it and populates the right-hand form with that user's details for editing.

### 3.3. User Detail Form (Right Panel)
- **Header:** Dynamic title (e.g., "New User" or "Edit User: [Username]").
- **Input Fields:**
    - **Username:** Required text field.
    - **Display Name:** Required text field.
    - **Phone:** Optional numeric/text field.
    - **Email:** Required; must validate for email format (`example@domain.com`).
    - **User Roles:** A multi-select dropdown menu. Options include: `Guest`, `Admin`, `SuperAdmin`.
    - **Enabled Checkbox:** Boolean toggle to set account status.
- **[Save User] Button:**
    - **Type:** Success Action Button.
    - **Behavior:** Validates fields, sends a POST/PUT request to the backend, and refreshes the left-hand grid upon success.

## 4. Technical Requirements
- **Responsive Design:** The layout should adjust for different screen resolutions.
- **Validation:** Show inline error messages if required fields are empty or the email format is invalid.
- **API Integration:**
    - `GET /api/users` to fetch the list.
    - `POST /api/users` for new user creation.
    - `PUT /api/users/{id}` for updating existing users.
