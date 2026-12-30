# HotelPro | Hotel Property Management System
## Overview

**HotelPro** is a frontend-based Hotel Property Management System designed to simplify and organize everyday hotel operations through a centralized web dashboard.

The application provides an interactive interface for managing hotel reservations, rooms, guests, billing, restaurant orders, staff, housekeeping, inventory, and promotional offers.

Built using HTML5, CSS3, and Vanilla JavaScript, HotelPro offers a responsive user interface and browser-based data persistence without requiring a backend server or database setup.

## Key Features

- **Dashboard:** Hotel statistics, revenue overview, occupancy information, and recent activity.
- **Booking Management:** Create, update, search, filter, and manage reservations.
- **Booking Calendar:** Monthly calendar displaying guest arrivals and departures.
- **Room Management:** Manage room details, categories, pricing, and availability.
- **Guest Management:** Maintain guest profiles and customer records.
- **Billing & Invoices:** Track payments, outstanding balances, and print invoices.
- **Restaurant Management:** Manage restaurant orders and their status.
- **Staff Management:** Maintain employee records, departments, and attendance.
- **Housekeeping:** Assign and track room cleaning tasks.
- **Inventory Management:** Maintain stock records and identify low-stock items.
- **Offers & Discounts:** Manage promotional offers and coupon information.
- **Reports & Analytics:** View hotel performance summaries and revenue visualizations.
- **Notifications:** View application activity and notifications.
- **Settings:** Manage application preferences, themes, and data backups.

## Technology Stack

| Technology         | Purpose                                    |
| ------------------ | ------------------------------------------ |
| HTML5              | Application structure                      |
| CSS3               | Styling, layouts, and responsive design    |
| Vanilla JavaScript | Application logic and interactivity        |
| LocalStorage       | Browser-based data persistence             |
| SVG                | Charts and visual elements                 |
| Git & GitHub       | Version control and source code management |
| Netlify            | Static website hosting and deployment      |

## Project Structure

```text
HotelPro/
│
├── index.html       # Main application page
├── styles.css       # Styling and responsive layouts
├── app.js           # Application functionality
├── README.md        # Project documentation
└── .gitignore       # Git ignored files
```

## Getting Started

Follow these instructions to run the project locally.

### Prerequisites

- Visual Studio Code
- Google Chrome or any modern web browser
- Live Server extension for VS Code (recommended)
- Git (optional)

### Installation

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd HotelPro
```

**3. Open the project in Visual Studio Code**

```bash
code .
```

**4. Run the application**

- Open `index.html` in VS Code.
- Right-click the file.
- Select **Open with Live Server**.
- The application will open in your browser.

You can also open `index.html` directly in a modern web browser.

> No additional dependencies, npm packages, or build commands are required.

## Application Modules

| Module        | Description                                 |
| ------------- | ------------------------------------------- |
| Dashboard     | Overview of hotel operations and statistics |
| Bookings      | Reservation creation and management         |
| Calendar      | Monthly booking and arrival/departure view  |
| Rooms         | Room availability and room information      |
| Guests        | Guest profile and record management         |
| Billing       | Payment tracking and printable invoices     |
| Restaurant    | Food order management                       |
| Staff         | Employee and attendance records             |
| Housekeeping  | Cleaning task management                    |
| Inventory     | Stock and supplier information              |
| Offers        | Promotional offers and discounts            |
| Reports       | Hotel performance summaries                 |
| Notifications | Application notifications and activity      |
| Settings      | Theme preferences and data management       |

## Data Storage and Backup

HotelPro uses the browser's **LocalStorage API** to maintain application records between browser sessions.

**Storage key:**

```javascript
hotelpro-v2024-india
```

The application includes:

- JSON data backup.
- JSON backup restoration.
- Browser-based record persistence.
- Theme preference persistence.

**Important:** Application records are stored locally in the current browser. They are not automatically synchronized between different devices or users. Clearing browser storage may remove saved records, so regular backups are recommended.

## Deployment

HotelPro can be deployed as a static website using Netlify.

### Netlify Configuration

| Setting           | Value       |
| ----------------- | ----------- |
| Framework Preset  | None        |
| Build Command     | Leave empty |
| Publish Directory | `.`         |

### Deployment Steps

1. Push the project to a GitHub repository.
2. Open [Netlify](https://www.netlify.com/).
3. Sign in to your account.
4. Select **Add new project**.
5. Choose **Import an existing project**.
6. Connect your GitHub account.
7. Select the HotelPro repository.
8. Configure the deployment settings shown above.
9. Click **Deploy**.

After deployment, Netlify will provide a public URL for your application.

## User Interface

The application includes:

- Modern dashboard layout.
- Sidebar navigation.
- Interactive data tables.
- Search and filtering functionality.
- Modal-based forms.
- Status indicators.
- Revenue and occupancy visualizations.
- Light and dark themes.
- Responsive page layouts.
- Toast notifications.

## Screenshots

Add screenshots of the actual application to a `screenshots` directory and update the paths below.

```text
screenshots/
├── dashboard.png
├── bookings.png
├── rooms.png
├── guests.png
└── billing.png
```

Example:

```markdown
![HotelPro Dashboard](screenshots/dashboard.png)
```

## Future Enhancements

Potential improvements for future versions:

- Backend development using Node.js and Express.js.
- MongoDB database integration.
- Secure authentication and authorization.
- Role-based access for administrators and staff.
- Multi-user data synchronization.
- Real-time room availability.
- Online payment gateway integration.
- Email and SMS notifications.
- Advanced financial reporting.
- Cloud-based data management.

## Project Limitations

HotelPro is currently a frontend demonstration project.

- Uses browser LocalStorage instead of a centralized database.
- Does not include secure server-side authentication.
- Does not process real online payments.
- Does not provide multi-user synchronization.
- Some dashboard analytics use predefined demonstration values.

It is intended for educational, demonstration, and portfolio purposes rather than as a complete production-ready hotel management platform.

## Project Information

| Detail       | Information                      |
| ------------ | -------------------------------- |
| Project Name | HotelPro                         |
| Project Type | Hotel Property Management System |
| Category     | Web Development                  |
| Frontend     | HTML, CSS, JavaScript            |
| Storage      | Browser LocalStorage             |
| Deployment   | Netlify                          |
| Version      | 1.0.0                            |

## Developer

**Kshitij Maurya**

BCA (Artificial Intelligence & Machine Learning)
T.S. Mishra University

- GitHub: [@KshtijMaurya30](https://github.com/KshtijMaurya30)

## License

This project is available under the MIT License. See the `LICENSE` file for details.

---

\<p align="center">
&#x20; \*\*HotelPro | Simplifying Hotel Management Through Technology\*\*
\</p>

\<p align="center">
&#x20; Developed with ❤️ by Kshitij Maurya
\</p>

\<p align="center">
&#x20; If you find this project useful, consider giving it a ⭐ on GitHub!
\</p>
