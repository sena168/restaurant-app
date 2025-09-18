# 🍽️ Foody - Restaurant Delivery App

A modern, responsive restaurant delivery application built with React, TypeScript, and Tailwind CSS. This app provides a complete food ordering experience with user authentication, restaurant browsing, cart management, and order processing.

## ✨ Features

### 🏠 **Homepage & Discovery**

#### **Hero Section & Search**
- **Dynamic Hero Banner** - Eye-catching main banner with call-to-action
- **Global Search Functionality** - Search restaurants and menu items
- **Real-time Search Results** - Instant filtering and suggestions
- **Geolocation Integration** - Location-based restaurant discovery

#### **Category Browsing**
- **Interactive Food Categories** - Browse by cuisine type and food categories
- **Category Cards** - Visual category representation with images
- **Category Filtering** - Filter restaurants by selected categories
- **Responsive Category Grid** - Adaptive layout for all screen sizes

#### **Restaurant Discovery**
- **Featured Restaurants** - Curated restaurant recommendations
- **Distance Calculation** - Real-time distance from user location
- **Restaurant Ratings** - Star ratings and review counts
- **Restaurant Cards** - Rich information cards with images and details

### 🍕 **Restaurant Experience**

#### **Restaurant Detail Pages**
- **Comprehensive Restaurant Info** - Name, description, ratings, and contact details
- **Interactive Image Gallery** - Slidable restaurant photo carousel
- **Menu Categories** - Organized menu sections and categories
- **Real-time Distance Display** - GPS-based distance calculation
- **Share Functionality** - Social sharing capabilities

#### **Menu System**
- **Categorized Menu Items** - Organized by food categories
- **Interactive Menu Cards** - Add/remove items with quantity controls
- **Menu Item Details** - Descriptions, prices, and nutritional information
- **Image Optimization** - Lazy loading and fallback images
- **Real-time Availability** - Live menu item availability status

#### **Reviews & Ratings**
- **Customer Review System** - Read and write restaurant reviews
- **Star Rating System** - 5-star rating with half-star precision
- **Review Management** - Edit and delete user reviews
- **Review Filtering** - Sort and filter reviews by rating and date
- **Review Statistics** - Average ratings and review counts

### 🛒 **Shopping & Cart Experience**

#### **Shopping Cart Management**
- **Real-time Cart Updates** - Instant cart synchronization with Redux
- **Multi-Restaurant Support** - Handle items from multiple restaurants
- **Quantity Controls** - Increase/decrease item quantities
- **Cart Persistence** - Cart state maintained across sessions
- **Cart Validation** - Automatic validation and error handling

#### **Checkout Process**
- **Comprehensive Checkout Flow** - Complete order placement process
- **Multiple Payment Methods** - Support for various payment options (BNI, BCA, Mandiri, etc.)
- **Delivery Address Management** - Address input and validation
- **Order Summary** - Detailed breakdown of costs and items
- **Order Confirmation** - Success page with order details

#### **Order Management**
- **Order History** - Complete order tracking and history
- **Order Status Tracking** - Real-time order status updates
- **Order Filtering** - Filter orders by status (pending, processing, done)
- **Order Search** - Search through order history
- **Reorder Functionality** - Quick reorder from previous orders

### 👤 **User Management & Authentication**

#### **Authentication System**
- **JWT Token Authentication** - Secure token-based authentication
- **Login/Registration** - Complete user onboarding flow
- **Password Management** - Secure password handling
- **Session Management** - Automatic token refresh and validation
- **Social Authentication** - Ready for social login integration

#### **User Profile Management**
- **Profile Information** - Manage personal details and preferences
- **Address Management** - Multiple delivery addresses support
- **Profile Picture** - User avatar upload and management
- **Account Settings** - Privacy and notification preferences
- **Data Persistence** - Profile data synchronization

### 📱 **Mobile & Responsive Design**

#### **Mobile-First Experience**
- **Fully Responsive Design** - Optimized for all screen sizes (mobile, tablet, desktop)
- **Touch-Friendly Interface** - Intuitive mobile interactions and gestures
- **Mobile Navigation** - Collapsible sidebar and mobile-optimized menus
- **Swipe Gestures** - Touch-based interactions for galleries and lists
- **Mobile Checkout** - Streamlined mobile checkout experience

#### **Progressive Web App (PWA)**
- **Fast Loading** - Optimized performance and caching
- **Offline Capabilities** - Basic functionality without internet
- **App-like Experience** - Native app feel in browser
- **Push Notifications** - Order updates and promotional messages
- **Install Prompt** - Add to home screen functionality

### 🔍 **Search & Discovery Features**

#### **Advanced Search**
- **Multi-criteria Search** - Search by restaurant name, cuisine, or menu items
- **Real-time Filtering** - Instant results as you type
- **Search History** - Remember recent searches
- **Popular Searches** - Trending and popular search terms
- **Location-based Results** - Prioritize nearby restaurants

#### **Filtering & Sorting**
- **Multiple Filter Options** - Price range, rating, distance, cuisine type
- **Sort Functionality** - Sort by rating, distance, price, popularity
- **Filter Persistence** - Remember user filter preferences
- **Clear Filters** - Easy filter reset functionality

### 💳 **Payment & Financial Features**

#### **Payment Processing**
- **Multiple Payment Methods** - Credit cards, bank transfers, digital wallets
- **Secure Payment Gateway** - PCI-compliant payment processing
- **Payment Validation** - Real-time payment method validation
- **Payment History** - Complete transaction history
- **Refund Management** - Handle refunds and payment disputes

#### **Pricing & Fees**
- **Dynamic Pricing** - Real-time menu pricing
- **Delivery Fee Calculation** - Distance-based delivery charges
- **Service Fees** - Transparent fee structure
- **Tax Calculation** - Automatic tax computation
- **Promotional Pricing** - Discount and coupon support

## 🛠️ Tech Stack

### **Core Technologies**

#### **Frontend Framework**
- **React 19.1.1** - Latest React with concurrent features and improved performance
- **TypeScript 5.8.3** - Static type checking for enhanced development experience
- **JSX/TSX** - React component syntax with TypeScript support

#### **Build Tools & Development**
- **Vite 7.1.2** - Next-generation frontend build tool with HMR (Hot Module Replacement)
- **@vitejs/plugin-react 5.0.0** - Official Vite plugin for React support
- **ES2022/ESNext** - Modern JavaScript features and module system

### **Styling & UI**

#### **CSS Framework**
- **Tailwind CSS 3.3.6** - Utility-first CSS framework
- **PostCSS 8.4.31** - CSS post-processor
- **Autoprefixer 10.4.16** - Automatic vendor prefixing

#### **UI Components & Icons**
- **Lucide React 0.544.0** - Beautiful, customizable SVG icons
- **@radix-ui/react-toast 1.2.15** - Accessible toast notifications
- **Custom UI Components** - Reusable component library

#### **Styling Utilities**
- **clsx 2.1.1** - Conditional className utility
- **tailwind-merge 3.3.1** - Merge Tailwind CSS classes without conflicts

### **State Management & Data Fetching**

#### **Global State Management**
- **Redux Toolkit 2.9.0** - Modern Redux with simplified API
- **React Redux 9.2.0** - Official React bindings for Redux

#### **Server State Management**
- **TanStack React Query 5.87.4** - Powerful data synchronization for React
- **Axios 1.11.0** - Promise-based HTTP client

#### **State Slices**
- **Cart Management** - Shopping cart state and operations
- **Filters Management** - Search and filter state
- **Orders Management** - Order history and status

### **Routing & Navigation**
- **React Router DOM 7.8.2** - Declarative routing for React applications
- **Client-side Routing** - SPA navigation with history API

### **Authentication & Context**
- **React Context API** - Authentication state management
- **JWT Token Authentication** - Secure token-based auth
- **Local/Session Storage** - Token persistence

### **Utilities & Helpers**

#### **Date & Time**
- **Day.js 1.11.18** - Lightweight date manipulation library

#### **Custom Utilities**
- **Distance Calculation** - Geolocation-based distance utils
- **Image Upload Utilities** - File handling and processing
- **API Configuration** - Centralized API endpoint management

### **Development Tools & Quality**

#### **Code Quality**
- **ESLint 9.33.0** - JavaScript/TypeScript linting
- **@eslint/js 9.33.0** - ESLint JavaScript configurations
- **typescript-eslint 8.39.1** - TypeScript-specific ESLint rules

#### **React-Specific Linting**
- **eslint-plugin-react-hooks 5.2.0** - React Hooks linting rules
- **eslint-plugin-react-refresh 0.4.20** - React Fast Refresh linting

#### **TypeScript Configuration**
- **@types/react 19.1.10** - React type definitions
- **@types/react-dom 19.1.7** - React DOM type definitions
- **Strict TypeScript** - Enhanced type checking enabled

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd restaurantapp/restaurant-frontend
   ```

2. **Install dependencies**

   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start development server**

   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173`

### Build for Production

```bash
npm run build
# or
yarn build
```

## 📁 Project Structure

```
restaurant-frontend/
├── public/
│   └── assets/           # Static assets (images, logos)
├── src/
│   ├── components/       # Reusable UI components
│   │   ├── AuthModal.tsx
│   │   ├── CheckoutBar.tsx
│   │   ├── Footer.tsx
│   │   ├── MenuCard.tsx
│   │   ├── Navbar.tsx
│   │   ├── OrdersCard.tsx
│   │   ├── ProfileCard.tsx
│   │   ├── RestaurantCard.tsx
│   │   └── ReviewModal.tsx
│   ├── pages/            # Main application pages
│   │   ├── CategoryPage.tsx
│   │   ├── CheckoutPage.tsx
│   │   ├── HomePage.tsx
│   │   ├── MyCartPage.tsx
│   │   ├── PaymentSuccessPage.tsx
│   │   ├── ProfilePage.tsx
│   │   └── RestaurantDetailPage.tsx
│   ├── features/         # Redux store slices
│   │   ├── cart/
│   │   └── orders/
│   ├── services/         # API services
│   │   └── api/
│   ├── types/            # TypeScript type definitions
│   ├── utils/            # Utility functions
│   ├── App.tsx           # Main application component
│   └── main.tsx          # Application entry point
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── vite.config.ts
```

## 🎨 Design System

### **Color Palette**

- **Primary Red**: `#C12116` - Main brand color
- **Dark Text**: `#0A0D12` - Primary text color
- **Light Gray**: `#F5F5F5` - Background and decorative elements
- **Border Gray**: `#D5D7DA` - Borders and dividers
- **Success Green**: `#44AB09` - Success states

### **Typography**

- **Font Family**: Nunito - Clean and modern sans-serif
- **Font Weights**: 400 (normal), 500 (medium), 600 (semibold), 700 (bold), 800 (extrabold)

### **Spacing System**

- **Mobile-First**: Responsive design with Tailwind breakpoints
- **Consistent Spacing**: 4px base unit system
- **Component Spacing**: Harmonious spacing between elements

## 📱 Responsive Design

### **Breakpoints**

- **Mobile**: `< 768px` - Optimized for phones
- **Tablet**: `768px - 1024px` - Medium screens
- **Desktop**: `> 1024px` - Large screens

### **Mobile Features**

- **Touch-Friendly**: Large tap targets and gestures
- **Swipe Navigation**: Image galleries and carousels
- **Collapsible Menus**: Space-efficient navigation
- **Optimized Forms**: Mobile-friendly input fields

## 🔧 Key Components

### **Navigation**

- **Navbar**: Main navigation with logo, search, and user menu
- **Mobile Profile Sidebar**: Slide-out profile navigation
- **Footer**: Links and company information

### **Content Pages**

- **HomePage**: Landing page with hero, categories, and restaurants
- **CategoryPage**: Filtered restaurant listings
- **RestaurantDetailPage**: Detailed restaurant view with menu
- **MyCartPage**: Shopping cart management
- **CheckoutPage**: Order completion and payment
- **ProfilePage**: User account management

### **Interactive Elements**

- **AuthModal**: Login and registration forms
- **ReviewModal**: Rating and review submission
- **CheckoutBar**: Persistent cart summary
- **MenuCard**: Interactive menu item cards

## 🚀 Performance Optimizations

- **Code Splitting**: Lazy loading of components
- **Image Optimization**: Optimized images and lazy loading
- **State Management**: Efficient Redux state updates
- **API Caching**: TanStack Query for data caching
- **Bundle Optimization**: Vite's optimized build process

## 🔒 Security Features

- **JWT Authentication**: Secure token-based authentication
- **Input Validation**: Form validation and sanitization
- **CORS Handling**: Proper cross-origin request handling
- **Error Boundaries**: Graceful error handling

## 🧪 Development Guidelines

### **Code Style**

- **TypeScript**: Strict type checking enabled
- **ESLint**: Code quality and consistency
- **Prettier**: Automatic code formatting
- **Component Structure**: Functional components with hooks

### **Best Practices**

- **Responsive Design**: Mobile-first approach
- **Component Reusability**: DRY principle implementation
- **State Management**: Centralized Redux store
- **API Integration**: Consistent error handling

---

**Built with ❤️ using React, TypeScript, and Tailwind CSS**
