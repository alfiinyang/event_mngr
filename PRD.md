# Product Requirements Document (PRD)

## 1. App Overview
*   **App Name / Working Title:** EventCenter Scheduler (Demo)
*   **Short Summary:** A simple, mobile-responsive web application that allows customers to request event bookings on a shared calendar and allows the venue manager to approve or reject those requests from a dedicated admin dashboard.
*   **Problem Statement:** Booking an event venue manually via phone or email often leads to accidental double-bookings (overbooking) and high administrative effort. 
*   **Purpose of the App:** To provide a single source of truth (the calendar) where customers can see booked dates and request time slots, and where management can instantly block out approved dates to prevent overbooking.

---

## 2. User and Audience
*   **Who the app is for:**
    *   **Event Hosts (Customers):** Individuals or businesses looking to rent the event center for a specific date and time.
    *   **Center Management (You/Owners):** The venue administrators who review and manage bookings.
*   **Main User Needs:**
    *   *Customers:* Need to quickly see if a date is free and submit a request without the hassle of creating an account.
    *   *Managers:* Need a simple way to view requests and accept or decline them, automatically updating the public calendar.
*   **User Journey (Simple Steps):**
    1.  The **Customer** visits the website on their phone or laptop.
    2.  They view the calendar to check available dates.
    3.  They fill out a quick form (Name, Email, Phone, Event Name, Date, Time Slot) and submit it.
    4.  The request goes into a "Pending" state.
    5.  The **Manager** goes to the private `/admin` web page.
    6.  The Manager clicks "Approve" on the request.
    7.  The calendar instantly updates, showing that slot as "Booked" to the public, preventing anyone else from requesting it.

---

## 3. Goals and Success
*   **Main Goals:**
    *   Zero overbookings on approved dates.
    *   A frictionless booking request experience for customers (no login required).
    *   A responsive design that works equally well on mobile browsers and desktop browsers.
*   **What Success Looks Like:** A user can submit a request from their phone, and the manager can approve it on their laptop, instantly marking the time slot as unavailable.

---

## 4. Scope

### In-Scope (Version 1 / Demo)
*   **Public-facing Page:**
    *   An interactive calendar displaying booked dates/times.
    *   A simple booking request form.
*   **Admin-facing Page (`/admin`):**
    *   An unlisted, separate page showing a list of all requests.
    *   "Approve" and "Reject" buttons for each request.
*   **Core Logic:**
    *   Preventing multiple approved bookings for the exact same date and time slot.
    *   Mobile-responsive layouts for both pages.

### Out-of-Scope (Not in Version 1)
*   User accounts/login registration for customers.
*   Secure login/passwords for the admin dashboard (skipped for this demo version).
*   Online payment processing.
*   Automatic email/SMS dispatch engines (can be simulated or mocked).

---

## 5. Features and Functionality

### Feature 1: Public Availability Calendar
*   **What it does:** Displays a monthly/weekly calendar view. Days with approved bookings are clearly marked as "Booked" or "Unavailable."
*   **Who uses it:** Customers (Event Hosts).
*   **Why it matters:** Lets customers see if their desired date is free before they waste time applying.
*   **Inputs & Outputs:** 
    *   *Input:* Calendar loads approved bookings from the database.
    *   *Output:* A visual calendar display on the screen.

### Feature 2: Booking Request Form
*   **What it does:** A simple web form placed next to or below the calendar.
*   **Who uses it:** Customers.
*   **Inputs required from customer:**
    *   Full Name
    *   Email Address
    *   Phone Number
    *   Event Name / Type (e.g., "Wedding Reception", "Birthday Party")
    *   Date Selected
    *   Time Slot (e.g., Morning: 8 AM - 2 PM, Evening: 4 PM - 10 PM, or custom times)
*   **Acceptance Criteria:**
    *   Form cannot be submitted if any field is empty.
    *   A customer cannot submit a request for a time slot that is already "Approved" for someone else.

### Feature 3: Admin Dashboard (`/admin`)
*   **What it does:** A separate, unlinked dashboard page listing all submitted requests, sorted by submission date or event date.
*   **Who uses it:** Center Management.
*   **Functionality:**
    *   Displays a list or table of requests showing customer details, event details, and current status (Pending, Approved, Rejected).
    *   Features an "Approve" button and a "Reject" button next to each pending request.
    *   *Clicking "Approve":* Changes status to "Approved" and locks that date/time slot on the public calendar.
    *   *Clicking "Reject":* Changes status to "Rejected" and leaves the date/time slot open for others.

---

## 6. UI/UX Requirements
*   **Vibe:** Warm, welcoming, modern, and sleek.
*   **Color Palette:** Gold, Pink, and Purple. 
*   **Accessibility Note (Color Blindness):** 
    *   To ensure the app is usable for colorblind individuals, the app must not rely *only* on color (like green for approved and red for rejected) to convey information. 
    *   Use clear text labels (e.g., "Status: Booked" or "Status: Available") and icons (like a checkmark or a cross) alongside the colors.
    *   Ensure high contrast between the gold/pink/purple elements and the background text.
*   **Layout:** 
    *   **Desktop:** A clean side-by-side view (Calendar on the left, Request Form on the right).
    *   **Mobile:** A stacked view (Calendar on top, Request Form directly underneath it).
*   **Navigation:** No complex menus needed. The public page is a single page. The admin page is a single page reached only by entering the direct URL (e.g., `yourwebsite.com/admin`).

---

## 7. Platform and Compatibility
*   **Platform:** Responsive Web Application.
*   **Browser Support:** Must work on modern mobile and desktop browsers (Safari, Chrome, Firefox, Edge).
*   **Screen Sizes:** Must scale smoothly from small smartphone screens (e.g., iPhones) to large desktop monitors.

---

## 8. Technical Preferences (Simple Stack Suggestion)
For a quick, easy-to-build demo that is friendly for AI builders or beginner developers, the following open-source and simple tools are recommended:
*   **Frontend:** HTML5, CSS3, and JavaScript, styled using **Tailwind CSS** (makes handling the gold, pink, and purple color scheme and responsive layout very easy).
*   **Calendar Library:** **FullCalendar.js** (a highly customizable, lightweight, open-source calendar library).
*   **Database/Backend:** 
    *   *Option A (Simplest for Demo):* Use the browser's local storage (saves data directly on your computer for demonstration purposes).
    *   *Option B (Easy Cloud Storage):* **Supabase** or **Firebase** (both have generous free tiers and are very easy to hook up for storing actual booking requests without complex backend coding).

---

## 9. Data and Content
The app will collect and store a single table of data called `Bookings`:
*   `ID` (Unique identifier)
*   `Customer Name` (Text)
*   `Email` (Text)
*   `Phone` (Text)
*   `Event Name` (Text)
*   `Date` (Date format)
*   `Time Slot` (Text or start/end times)
*   `Status` (Text: defaults to "Pending", can change to "Approved" or "Rejected")

---

## 10. Risks and Constraints
*   **Security (Demo Limitation):** Because there is no admin login screen, anyone who guesses or finds the `/admin` web address can approve or reject bookings. *Note: This is perfect for a quick demo, but security should be added before using this for a live, real-world business.*
*   **Double-Booking Logic:** The code must be carefully written so that if two people request the same date, approving one automatically disables or rejects the other, or at least warns the administrator.

---

## 11. Open Questions
*   *Time Slots:* Are the event time slots fixed (such as "Full Day", "Morning Only", "Evening Only") or can customers type in any custom hours they want (e.g., "1:15 PM to 4:45 PM")? *(Fixed slots are much easier to program and prevent overlap errors).*

---

## 12. Final Build Summary (MVP Plan)
To get this up and running as quickly as possible:
1.  **Step 1:** Build the public responsive webpage showing a calendar using FullCalendar.js.
2.  **Step 2:** Add the simple booking form next to/below the calendar.
3.  **Step 3:** Set up a simple database (like Supabase) to save form submissions.
4.  **Step 4:** Build the `/admin` page to display those submissions with "Approve" and "Reject" buttons that update the database.
5.  **Step 5:** Connect the calendar to the database so that only "Approved" dates show up as blocked/colored-out on the public view.