# BuyerSellerapp(Second Hand bookd marketplace)
Second Hand Book Marketplace
Project Documentation

This project is a Second Hand Book Marketplace where users can buy and sell used books online. The application provides separate interfaces for buyers and sellers, allowing sellers to manage book inventory and buyers to browse and order books.

The project is currently focused on UI implementation and system design planning.

Task 1 – UI Implementation

The user interface of the application is developed using HTML, CSS, and JavaScript. The goal of this stage is to create a working prototype interface that demonstrates the main functionality of the marketplace.

HTML Structure

HTML is used to define the overall structure of the application.

Main components include:

Navigation bar

Content container

Dynamic application area

Example:

<div class="navbar">
    <b>Second Hand Book Marketplace</b>
</div>

<div class="container" id="app"></div>

The navigation bar allows users to navigate between pages such as:

Home

Browse Books

Login

The container element dynamically loads different pages of the application.

CSS Styling

CSS is used to improve the visual appearance and user experience.

The design focuses on:

clean layout

card-based book display

responsive grid layout

consistent color theme

Example styling:

.card {
    background: white;
    padding: 15px;
    border-radius: 10px;
}

Books are displayed using card components, making it easier for users to browse items.

The grid layout automatically adjusts based on screen size.

JavaScript Application Logic

JavaScript controls the application behavior and page navigation.

A central state object stores application data.

Example:

const state = {
page: "home",
role: null,
books: [],
orders: [],
messages: []
};

This state object manages:

current page

logged-in user role

available books

orders

messages

Page Navigation

Navigation is handled using a function that updates the current page.

Example:

function setPage(page) {
    state.page = page;
    render();
}

The render() function dynamically loads the correct interface depending on the selected page.

Features Implemented in the UI

The current UI prototype includes the following features:

Buyer Features

Browse available books

Search books

Place book orders

View personal orders

Contact sellers

Seller Features

Seller dashboard

Add new books

Manage inventory

View customer orders

Read buyer messages

Task 2 – Code Smells and Refactoring

During development, we analyzed the code to identify code smells that could cause maintenance problems in the future.

Refactoring techniques were applied to improve code quality.

Code Smell 1 – Long Functions

Some functions perform multiple tasks, making them difficult to understand and maintain.

Example:

function render(){
    renderNav();
    switch(state.page){
        case "home": app.innerHTML=renderHome(); break;
        case "login": app.innerHTML=loginPage(); break;
        case "catalog": app.innerHTML=renderCatalog(); break;
    }
}
Refactoring Solution

We separated UI logic into multiple smaller functions such as:

renderHome()

renderCatalog()

renderInventory()

renderOrders()

This improves readability and makes the system easier to maintain.

Code Smell 2 – Hardcoded Credentials

The login system currently uses hardcoded usernames and passwords.

Example:

seller / admin123
buyer / buyer123
Refactoring Solution

In future versions, authentication will be handled through a database authentication service, removing hardcoded credentials and improving security.

Code Smell 3 – Centralized Global State

All application data is stored inside one global object.

Example:

const state = {
books: [],
orders: [],
messages: []
};
Refactoring Solution

The application can be improved by separating responsibilities into modules such as:

BookService

OrderService

UserService

MessageService

This modular structure improves scalability and maintainability.

Benefits of Refactoring

Refactoring reduces technical debt and provides several long-term benefits:

improved code readability

easier debugging

faster feature development

reduced maintenance cost

This ensures the application remains manageable as it grows.

Task 3 – Software Quality and Metrics

To ensure long-term system stability, we focused on three main software quality attributes:

Performance

Reliability

Maintainability

Performance

Performance measures how quickly the system responds to user actions.

The following actions are optimized:

browsing books

loading inventory

placing orders

adding new books

Performance Target
Page response time < 2 seconds

Techniques used to improve performance:

efficient DOM rendering

minimal loops

optimized UI updates

lightweight interface design

Reliability

Reliability ensures that the system works correctly without failures.

Techniques used:

Input Validation

User inputs are checked before processing.

Example:

preventing empty messages

preventing orders when stock is zero

Error Prevention

The system prevents invalid actions such as ordering unavailable books.

Reliability Goal
Crash rate < 1%

This ensures consistent and stable application behavior.

Maintainability

Maintainability focuses on how easily the system can be updated and improved.

To improve maintainability, we propose a layered architecture.

System Structure
UI Layer
↓
Service Layer
↓
Repository / Data Layer
Proposed Project Structure
project
│
├── ui
├── services
├── repository
└── assets

Benefits of this structure:

clear separation of responsibilities

easier debugging

faster feature development

minimal impact on existing code when adding new features

Conclusion

The Second Hand Book Marketplace project demonstrates the development of a UI-based marketplace prototype. Through code analysis and refactoring, we improved code structure and reduced technical debt. Additionally, software quality metrics for performance, reliability, and maintainability ensure that the system can scale efficiently in future development phases.
