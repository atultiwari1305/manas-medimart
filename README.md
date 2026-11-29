# MediMart

MediMart is a MERN application for online pharmacy shopping and related
healthcare workflows. Patients can browse medicines, manage a cart, place and
review orders, and communicate with pharmacists. Pharmacists can manage
medicine stock and sales, respond to patients, and submit registration details.
Administrators can manage users, medicines, pharmacist applications, and sales
reports.

## Project status

The repository contains a React frontend and an Express/MongoDB backend. The
frontend production build currently completes. Some application areas still
have lint warnings.

Known limitations documented by the project include:

- Users cannot top up their wallet balance.
- Email addresses are not verified during registration.
- Orders do not have live delivery tracking.
- There is no dedicated delivery staff interface.

## Features

### Guest

- Register as a patient.
- Submit a pharmacist registration request with supporting documents.

### Patient

- Browse, search, and filter medicines.
- Add medicines to a cart and update or remove cart items.
- Place orders using credit card, cash on delivery, or wallet balance.
- View orders and cancel eligible orders.
- Manage delivery addresses.
- Save and use prescription information.
- Chat with pharmacists.
- Reset a forgotten password using an emailed OTP.

### Pharmacist

- Add medicines and update medicine information, price, and status.
- Review stock and sales information.
- Chat with patients and clinic doctors.
- Reset a forgotten password using an emailed OTP.

### Administrator

- View users and remove patient, pharmacist, or administrator accounts.
- Review and accept or reject pharmacist registration requests.
- View medicines and change their availability status.
- Create administrator accounts.
- View sales reports and statistics.
- Reset a forgotten password using an emailed OTP.

## Technology

- **Frontend:** React 18, React Router, Chakra UI, Axios, and related UI
  libraries.
- **Backend:** Node.js, Express, Mongoose, MongoDB, and Socket.IO.
- **Payments:** Stripe integration for credit card checkout.
- **Authentication:** JWT stored in an HTTP-only cookie.

## Requirements

- Node.js and npm.
- A MongoDB database and connection string.
- Email credentials/configuration for OTP email flows.
- Stripe configuration for credit card payments.

## Setup

Clone the repository and open two terminals in the project directory.

### Backend

```sh
cd backend
npm install
```

Create or update `backend/.env` with the configuration used by the backend.
At minimum, set `MongoURI` to the MongoDB connection string. Set `PORT` if the
backend should listen on a port other than `8001`. Email and Stripe-related
settings are needed for the corresponding features.

Start the backend from the `backend` directory:

```sh
npm start
```

The start script runs `backend/App.js`. The server connects to MongoDB before
it begins listening. The default backend URL is `http://localhost:8001`.

### Frontend

In the second terminal, from the project directory:

```sh
cd frontend
npm install
npm start
```

Create React App uses port `3000` by default. During development, the frontend
connects to `http://localhost:8001`. In production, its configured API URL is
`https://manasmedimart.onrender.com`.

To create a production build:

```sh
cd frontend
npm run build
```

## API overview

The backend mounts these routers:

| Prefix | Purpose |
| --- | --- |
| `/` | Authentication, registration, password reset, and session endpoints |
| `/admin` | User, medicine, pharmacist application, and reporting administration |
| `/patient` | Patient profile, addresses, orders, prescriptions, medicine search, and chat |
| `/pharmacist` | Medicine management, pharmacist profile, and chat |
| `/cart` | Authenticated cart operations |
| `/order` | Orders, checkout, cancellation, and sales reports |

Protected endpoints use the `userVerification` middleware and require the
session cookie. The route list below reflects the Express routers currently in
`backend/src/Routers`.

### Authentication (`/`)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/current-user` | Get the current user |
| POST | `/login` | Sign in |
| POST | `/register` | Register a patient |
| POST | `/admin` | Create an administrator |
| POST | `/logout` | Sign out; authenticated |
| POST | `/change-password` | Change password; authenticated |
| POST | `/send-otp` | Send password reset OTP |
| POST | `/reset-password` | Reset password using OTP |
| POST | `/reset-pass` | Reset password directly |
| POST | `/check-otp` | Check OTP validity |
| POST | `/pharma-register` | Submit pharmacist registration and documents |

`/pharma-register` accepts multipart form data with `IDDocument`,
`pharmacyDegreeDocument`, and `workingLicenseDocument` file fields.

### Admin (`/admin`)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/applications` | List pharmacist applications |
| GET | `/applications/view/:id` | View an application |
| POST | `/applications/accept-registeration/:id` | Accept an application |
| POST | `/applications/reject-registeration/:id` | Reject an application |
| GET | `/allUsers` | List users |
| GET | `/myInfo/:username` | Get administrator information |
| POST | `/removeUser` | Remove a user |
| GET | `/MedNames` | List medicine names |
| GET | `/availableMedicines` | List medicines |
| GET | `/availableMedicinesPH` | List available medicines with stock |
| GET | `/filter-medicines` | Filter medicines by medicinal use |
| GET, POST | `/searchMedicine` | Render search page or search medicines |
| GET | `/PatientDetails` | Render patient details page |
| GET | `/PatientDetailsResults` | Get patient details results |
| GET | `/PharmacistDetails` | Render pharmacist details page |
| GET | `/PharmacistDetailsResults` | Get pharmacist details results |

### Patient (`/patient`)

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/Patientregister` | Register a patient |
| GET | `/Address` | Get delivery addresses; authenticated |
| GET | `/orderDetails` | Get order details; authenticated |
| GET | `/myInfo/:username` | Get user information |
| GET | `/filter-medicines` | Filter medicines |
| POST | `/searchMedicine` | Search medicines |
| POST | `/addDeliveryAddress/:username` | Add an address for a username |
| POST | `/addDeliveryAddress` | Add an address; authenticated |
| GET | `/getDoctorUsername/:username` | Get pharmacist usernames |
| POST | `/Chat/:username/:doctorUsername` | Join or create a patient chat |
| POST | `/sendMessage/:patientUsername/:selectedDoctor` | Send a chat message |
| POST | `/medicine/details` | Get medicine and related product details |
| POST | `/PrescribedMedicene` | Get prescription medicine information; authenticated |
| POST | `/Prescriptions` | Save prescription information; authenticated |

### Pharmacist (`/pharmacist`)

| Method | Path | Purpose |
| --- | --- | --- |
| PUT | `/editmedResults` | Update medicine details |
| PUT | `/changeMedicineStatus/:id` | Change medicine status |
| POST | `/createMedicine` | Create a medicine; accepts an `image` upload |
| GET, POST | `/searchMedicine` | Render search page or search medicines |
| GET | `/filter-medicines` | Filter medicines |
| GET | `/myInfo/:username` | Get pharmacist information |
| GET | `/getPatientUsername/:username` | Get patient usernames |
| POST | `/ChatDoctor/:doctorUsername/:username` | Join or create a patient chat |
| POST | `/sendMessage/:patientUsername/:doctorUsername` | Send a chat message |
| GET | `/getDoctorUsername/:username` | Get clinic doctor usernames |
| POST | `/ChatDoctor2/:doctorUsername/:docClinUsername` | Join or create a clinic chat |
| POST | `/sendMessage2/:docClinUsername/:doctorUsername` | Send a clinic chat message |

### Cart (`/cart`)

All listed cart endpoints require authentication.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/` | Get cart items |
| POST | `/` | Add a cart item |
| POST | `/update` | Update a cart item quantity |
| DELETE | `/:itemId` | Remove a cart item |

### Orders (`/order`)

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/` | Get orders; authenticated |
| GET | `/recent` | Get the latest order; authenticated |
| GET | `/config` | Get payment configuration; authenticated |
| POST | `/orderCredit` | Start credit card checkout; authenticated |
| POST | `/orderCredit/confirm` | Confirm credit card checkout; authenticated |
| POST | `/orderCash` | Place cash on delivery order; authenticated |
| POST | `/orderWallet` | Place wallet order; authenticated |
| POST | `/cancel-order` | Cancel an order; authenticated |
| POST | `/sales` | Generate medicine sales report |
| POST | `/salesStats` | Get sales statistics |
| POST | `/salesDaily` | Get daily revenue |
| POST | `/salesOrder` | Get orders for sales reporting |
| POST | `/salesExtraStats` | Get payment and cancellation statistics |
| POST | `/salesChanges` | Get monthly sales changes |

## Contributing

For bug reports or feature requests, contact `medimartacl@gmail.com`. To submit
code changes, fork the repository, create a focused branch, and open a pull
request describing the change.

## Credits

The original project documentation credits learning resources for Node.js,
Express, React, React Hooks, JWT authentication, and Stripe.

## License

The original project documentation identifies the Stripe component as licensed
under the Apache License 2.0. Refer to the individual dependencies and assets
for their applicable licenses.
