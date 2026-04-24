# FlipMed - Healthcare Appointment Booking System

A comprehensive Java-based healthcare appointment booking system that connects doctors with patients through an efficient slot-based scheduling mechanism.

## 🏥 Overview

FlipMed is a modern appointment booking platform designed to streamline the process of scheduling medical appointments. The system features a robust architecture with support for multiple specializations, intelligent slot ranking strategies, and an automated waitlist management system.

## ✨ Key Features

- **Doctor Management**: Register doctors with specializations and ratings
- **Slot Scheduling**: 30-minute interval-based availability management
- **Patient Registration**: Simple and secure patient onboarding
- **Smart Search**: Search doctors by specialization with configurable ranking strategies
- **Booking System**: Real-time appointment booking with instant confirmation
- **Waitlist Management**: Automatic waitlist for fully booked slots with notification system
- **Trending Doctors**: Real-time popularity tracking based on appointment counts
- **Multiple Ranking Strategies**: Pluggable algorithms for slot ranking (start time, rating, trending)

## 🏗️ Architecture

The system follows a clean, layered architecture:

```
├── Model Layer          // Domain entities (Doctor, Patient, Booking)
├── Repository Layer     // Data access and storage
├── Service Layer        // Business logic implementation
├── Strategy Layer       // Pluggable ranking algorithms
└── Main Application     // Demo and entry point
```

### Core Components

- **Models**: `Doctor`, `Patient`, `Booking`, `DoctorSlot`
- **Repositories**: `DoctorRepo`, `PatientRepo`, `BookingRepo`
- **Services**: `DoctorService`, `PatientService`, `BookingService`
- **Strategies**: `StartTimeRankingStrategy`, `RatingRankingStrategy`, `SlotRankingStrategy`

## 🚀 Getting Started

### Prerequisites

- Java 21 or higher
- Maven 3.6 or higher

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/FlipMed.git
cd FlipMed
```

2. Build the project:
```bash
mvn clean compile
```

3. Run the application:
```bash
mvn exec:java -Dexec.mainClass="com.ap.Main"
```

## 📋 Supported Specializations

- **Cardiologist**: Heart and cardiovascular system specialists
- **Dermatologist**: Skin, hair, and nail specialists
- **Orthopedic**: Bone, joint, and muscle specialists
- **General Physician**: Primary care and general health practitioners

## 🔧 Usage Example

The application includes a comprehensive demo that showcases:

1. Doctor registration with specialization
2. Availability declaration (30-minute slots)
3. Patient registration
4. Slot search and booking
5. Waitlist management
6. Booking cancellation and automatic reassignment

### Running the Demo

Simply run the `Main` class to see a complete demonstration of the system's capabilities:

```bash
java com.ap.Main
```

The demo will walk through:
- Registering a doctor (Dr. Smith, Cardiologist)
- Declaring available slots (09:00, 10:00, 11:00, 14:00)
- Patient registration and booking
- Waitlist functionality
- Booking cancellation and reassignment

## 🎯 Ranking Strategies

The system implements a Strategy pattern for flexible slot ranking:

### Start Time Ranking (Default)
- Primary: Chronological order of slot start times
- Secondary: Available slots first, then earliest

### Rating Ranking
- Doctors ranked by their average ratings
- Higher-rated doctors appear first in search results

### Extensible Architecture
Easy to add new ranking strategies:
- Distance-based ranking
- Price optimization
- Experience level ranking
- Personalized recommendations

## 🔄 Waitlist System

Automatic waitlist management with:

- **FIFO Queue**: First-in-first-out waitlist for each slot
- **15-minute Window**: Response time for waitlist notifications
- **Auto-Expiry**: Unresponsive waitlist entries automatically expire
- **Real-time Updates**: Instant slot reassignment upon cancellation

## 📊 Trending Doctors

Real-time popularity tracking:

- **Appointment Count**: Live tracking of total appointments per doctor
- **Dynamic Ranking**: Automatic updates with each booking/cancellation
- **Specialty-wise Trending**: Popular doctors within each specialization
- **Trending Indicators**: Visual indicators in search results

## 🛠️ Technology Stack

- **Java 21**: Modern Java features and performance
- **Maven**: Dependency management and build automation
- **Lombok**: Boilerplate code reduction
- **Strategy Pattern**: Flexible ranking algorithms
- **Repository Pattern**: Clean data access layer

## 📁 Project Structure

```
FlipMed/
├── src/main/java/com/ap/
│   ├── model/           # Domain entities
│   ├── repo/            # Data repositories
│   ├── service/         # Business logic
│   ├── strategy/        # Ranking strategies
│   ├── dto/             # Data transfer objects
│   ├── enums/           # Enumerations
│   └── Main.java        # Application entry point
├── FlipMed_Requirements.md    # Detailed requirements
├── Data_Storage_Architecture.md # Storage design
├── class_diagram.puml          # UML class diagram
├── pom.xml                     # Maven configuration
└── README.md                   # This file
```

## 🔮 Future Enhancements

Planned features for future releases:

- **Video Consultation**: Telemedicine capabilities
- **Prescription Management**: Digital prescription system
- **Insurance Integration**: Insurance verification and claims
- **Advanced Analytics**: Predictive analytics for demand forecasting
- **Multi-location Support**: Chain hospitals and clinics
- **Mobile Application**: Native iOS and Android apps
- **Payment Gateway**: Integrated payment processing
- **Calendar Integration**: Google Calendar, Outlook sync

## 📈 Performance Metrics

The system is designed to handle:

- **Response Time**: Search results within 2 seconds
- **Concurrent Users**: Support for 1000+ simultaneous users
- **Availability**: 99.9% uptime during business hours
- **Scalability**: Handle 10,000+ daily appointments

## 🔒 Security Features

- **HIPAA Compliance**: Medical data protection standards
- **Secure Authentication**: Password hashing and secure login
- **Role-based Access**: Doctor/Patient/Admin roles
- **Data Encryption**: TLS for all data transmission

