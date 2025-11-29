# fleet-management-app
This project contains two pages: index.html (Login) and admin.html (Dashboard).

## Login Page
- Enter Email and Password
- Valid credentials:
  Email: admin@gmail.com
  Password: admin1234
- If correct → shows “Login success” and redirects to admin.html
- If incorrect → shows “Wrong email or password”

## Admin Dashboard
- Add Fleet: Reg No, Category, Driver, Availability
- Shows vehicle cards (3 per row)
- Each card has:
  - Update Driver (uses prompt)
  - Change Availability (toggle)
  - Delete Vehicle (uses confirm)
- Filters:
  - Category filter (All, Car, Truck, Bus)
  - Availability filter (All, Available, Unavailable)
  - Clear Filters button
- Handles validation and instant UI updates.

## Technologies Used
HTML, CSS, JavaScript