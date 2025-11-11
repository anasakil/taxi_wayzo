# ZipGo Flutter App - Screen Documentation

## Overview
This document provides a comprehensive list of all screens in the ZipGo Flutter application and their respective roles.

---

## 📱 Authentication Screens (`lib/auth_screen/`)

### 1. **Splase_Screen** (`splase_screen.dart`)
**Role:** Initial splash screen that appears when the app launches
- Displays app logo
- Checks user login status
- Checks location permissions
- Routes to appropriate screen based on authentication state
- Handles dark mode initialization

### 2. **OnbordingScreen** (`onbording_screen.dart`)
**Role:** Onboarding/welcome screen with authentication
- Displays 3 onboarding slides with Lottie animations
- Phone number input for login/signup
- Password input for existing users
- OTP verification flow initiation
- Forgot password functionality
- Terms & Conditions acceptance

### 3. **Onmobile1Screen** (`onmobile1_screen.dart`)
**Role:** Mobile number entry screen (part of authentication flow)

### 4. **Onmobile2Screen** (`onmobile2_screen.dart`)
**Role:** OTP verification screen
- Displays OTP input fields
- Verifies OTP sent to user's phone number
- Handles OTP resend functionality

### 5. **Onmobile3Screen** (`onmobile3_screen.dart`)
**Role:** Alternative authentication screen (used when no SMS service is configured)

---

## 🗺️ Main App Screens (`lib/app_screen/`)

### 6. **MapScreen** (`map_screen.dart`)
**Role:** Main map interface and navigation hub
- Displays Google Maps with user location
- Shows available vehicles on map
- Vehicle type selection
- Navigation to pickup/drop point selection
- Access to profile, notifications, rides, and other features
- Dark mode support

### 7. **PickupDropPoint** (`pickup_drop_point.dart`)
**Role:** Location selection screen for ride booking
- Pickup location search and selection
- Drop location search and selection
- Multiple destination support (add additional stops)
- Google Places autocomplete integration
- Location selection on map option
- Calculates distance and fare

### 8. **CustomLocationSelectScreen** (`custom_location_select_screen.dart`)
**Role:** Map-based location picker
- Interactive map for selecting exact pickup/drop locations
- Pin placement on map
- Address geocoding

### 9. **HomeScreen** (`home_screen.dart`)
**Role:** Main ride booking and vehicle selection screen
- Displays route on map with polyline
- Shows available drivers/vehicles with pricing
- Vehicle type selection (Auto, Car, Bike, etc.)
- Real-time driver locations on map
- Payment method selection
- Coupon code application
- Wallet balance display
- Socket.io integration for real-time updates
- Driver acceptance handling

### 10. **DriverListScreen** (`driver_list_screen.dart`)
**Role:** Driver bidding/selection screen
- Displays list of available drivers with bids
- Shows driver ratings, vehicle info, and pricing
- Accept/Decline driver offers
- Countdown timer for driver responses
- Real-time bidding system

### 11. **DriverDetailScreen** (`driver_detail_screen.dart`)
**Role:** Detailed driver information display
- Driver profile, photo, and rating
- Vehicle details and number
- Contact driver (call/message)
- OTP display for ride start
- Real-time ride status updates
- Timer for driver arrival/wait time

### 12. **DriverStartrideScreen** (`driver_startride_screen.dart`)
**Role:** Active ride tracking screen
- Live map showing driver location
- Real-time route tracking
- Driver information display
- Ride status updates (on the way, arrived, in transit)
- Timer for ride duration
- Multiple drop point support

### 13. **MyRideScreen** (`my_ride_screen.dart`)
**Role:** User's ride history and management
- Tabbed interface: Upcoming, Completed, Cancelled
- List of all user rides
- Ride details (pickup, drop, price, date)
- Payment method used
- Navigate to ride details
- Handle active rides

### 14. **MyRideDetailScreen** (`my_ride_detail_screen.dart`)
**Role:** Detailed view of a specific ride
- Complete ride information
- Driver details
- Route map
- Payment breakdown
- Ride status
- Support for completed/cancelled rides

### 15. **RideCompletePaymentScreen** (`ride_complete_payment_screen.dart`)
**Role:** Final payment and ride completion screen
- Payment summary
- Final fare calculation
- Additional charges (waiting time, platform fee, etc.)
- Coupon discount display
- Payment processing
- Rating driver option

### 16. **ProfileScreen** (`profile_screen.dart`)
**Role:** User profile management
- Display and edit user information
- Name, email, phone number
- Profile picture upload
- Password change
- Update profile data

### 17. **NotificationScreen** (`notification_screen.dart`)
**Role:** User notifications display
- List of all notifications
- Notification details (title, message, date)
- Image notifications support
- Empty state handling

### 18. **LanguageScreen** (`language_screen.dart`)
**Role:** App language selection
- List of available languages
- Language switching functionality
- Persist language preference

### 19. **FaqScreen** (`faq_screen.dart`)
**Role:** Frequently Asked Questions
- Expandable FAQ list
- Question and answer display
- Help and support information

### 20. **ReferAndEarn** (`refer_and_earn.dart`)
**Role:** Referral program screen
- Display referral code
- Share referral code functionality
- Referral benefits information
- Wallet credits for referrals

### 21. **TopUpScreen** (`top_up_screen.dart`)
**Role:** Wallet top-up/payment screen
- Add money to wallet
- Payment gateway selection
- Amount input
- Payment processing (Razorpay, WebView, etc.)
- Wallet transaction history
- Multiple payment method support

### 22. **DetailsScreen** (`details_screen.dart`)
**Role:** Additional details screen (specific purpose to be determined from usage)

### 23. **CounterBottomSheet** (`counter_bottom_sheet.dart`)
**Role:** Bottom sheet component for counter/quantity selection
- Used for passenger count or similar selections

### 24. **PermisiionScreen** (`permisiion_scren.dart`)
**Role:** Location permission request screen
- Requests location permissions
- Explains why permissions are needed
- Handles permission denial scenarios

---

## 💬 Communication Screens

### 25. **ChatScreen** (`lib/chat_code/chat_screen.dart`)
**Role:** In-app messaging with driver
- Real-time chat functionality
- Message history
- Driver-customer communication

---

## ⏱️ Utility Screens

### 26. **TimerScreen** (`lib/timer_screen.dart`)
**Role:** Timer display component
- Countdown timer for various ride states
- Used in driver detail and ride tracking screens

### 27. **HourliRideScreen** (`lib/hourli_ride_screen.dart`)
**Role:** Hourly ride booking screen
- For booking rides by the hour
- Different pricing model

---

## 💳 Payment Screens (`lib/payment_screen/`)

### 28. **Razorpay** (`razorpay.dart`)
**Role:** Razorpay payment integration
- Payment gateway initialization
- Payment processing
- Success/error handling

### 29. **Webview** (`webview.dart`)
**Role:** WebView for payment gateways
- Loads payment gateway URLs
- Handles payment redirects
- Payment completion handling

---

## 🔄 Screen Flow Summary

### Authentication Flow:
1. Splash Screen → Onboarding → Phone Number → OTP Verification → Map Screen

### Ride Booking Flow:
1. Map Screen → Pickup/Drop Selection → Home Screen (Vehicle Selection) → Driver Selection → Driver Detail → Active Ride → Payment → Completion

### Profile & Settings Flow:
1. Map Screen → Profile/Notifications/Language/FAQ/Refer & Earn/Top Up

### Ride History Flow:
1. Map Screen → My Rides → Ride Details

---

## 📊 Key Features by Screen Category

### **Navigation & Location:**
- Map Screen
- Pickup Drop Point
- Custom Location Select
- Home Screen

### **Ride Management:**
- Home Screen
- Driver List
- Driver Detail
- Driver Start Ride
- My Ride Screen
- My Ride Detail
- Ride Complete Payment

### **User Account:**
- Profile Screen
- Notification Screen
- Language Screen
- FAQ Screen
- Refer & Earn
- Top Up Screen

### **Authentication:**
- Splash Screen
- Onboarding Screen
- OTP Screens (Onmobile2, Onmobile3)

### **Communication:**
- Chat Screen

---

## 🎯 Screen Roles Summary

| Screen | Primary Role | Key Functionality |
|--------|-------------|-------------------|
| Splash | Entry Point | App initialization, routing |
| Onboarding | First-time UX | User introduction, authentication |
| Map | Main Hub | Navigation, vehicle selection |
| Pickup/Drop | Location Input | Address selection, route planning |
| Home | Booking | Vehicle selection, payment setup |
| Driver List | Driver Selection | Bidding, driver choice |
| Driver Detail | Driver Info | Contact, OTP, status |
| Active Ride | Tracking | Real-time location, status |
| My Rides | History | Past/upcoming rides |
| Profile | Account | User information management |
| Payment | Transactions | Wallet, payment processing |

---

*This documentation is based on code analysis of the ZipGo Flutter application v1.1*

