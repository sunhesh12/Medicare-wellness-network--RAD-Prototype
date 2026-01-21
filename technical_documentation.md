# Medicare Wellness Network - Technical Documentation

## 1. System Architecture

The Application is built using a modern Single Page Application (SPA) architecture.

### Technology Stack
- **Frontend Framework**: React 18
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **UI Components**: Shadcn UI (Radix Primitives)
- **State Management**: React Context (Auth), TanStack Query (Server State)
- **Animations**: Framer Motion
- **Icons**: Lucide React

## 2. Core Modules

### 2.1 Authentication Module
- **Path**: `src/contexts/AuthContext.tsx`
- **Logic**: Handles user sessions using React Context.
- **Roles**: Admin, Doctor, Staff, Patient.
- **Security**: Mock implementation for prototype (accepts any password).

### 2.2 Appointment Module
- **Path**: `src/pages/AppointmentsPage.tsx`
- **Features**:
    - Generates available time slots dynamically.
    - Prevents double booking (simulated).
    - Filters appointments by status (Booked, Completed, Cancelled).

### 2.3 Billing Module
- **Path**: `src/pages/BillingPage.tsx`
- **Features**:
    - Invoice generation and tracking.
    - Automated tax and discount calculations.
    - Package-based income reporting.

## 3. Data Schema (TypeScript Interfaces)

The application uses strict TypeScript interfaces to define data models.

### 3.1 User & Roles
```typescript
interface User {
  id: string;
  email: string;
  name: string;
  role: 'admin' | 'doctor' | 'staff' | 'patient';
  branchId?: string;
}
```

### 3.2 Appointment
```typescript
interface Appointment {
  id: string;
  patientId: string;
  doctorId: string;
  serviceType: string;
  appointmentDateTime: string;
  status: 'booked' | 'completed' | 'cancelled';
}
```

### 3.3 Bill
```typescript
interface Bill {
  id: string;
  grossAmount: number;     // Pre-discount total
  packageDiscountRate: number; // e.g., 0.10 for 10%
  membershipDiscountRate: number; // e.g., 0.05 for Gold
  taxAmount: number;       // 8% NHS Wellness Tax
  finalAmount: number;     // Payable amount
  paymentStatus: 'pending' | 'paid' | 'void' | 'refunded';
}
```

## 4. Algorithms & Business Logic

### 4.1 Billing Calculation
The system uses a tiered calculation engine to determine the final invoice amount.

**Formula:**
1. **Net Price**: `Gross Amount - (Gross Amount * (Package Discount + Membership Discount))`
2. **Tax**: `Net Price * 0.08` (Fixed 8% NHS Wellness Tax)
3. **Final Total**: `Net Price + Tax`

### 4.2 Time Slot Generation
- **Function**: `generateTimeSlots` (in `src/data/mockData.ts`)
- **Logic**: Creates 30-minute intervals from 08:00 to 17:30.
- **Availability**: Randomly assigns `isAvailable` status (70% probability) for prototype demonstration.
