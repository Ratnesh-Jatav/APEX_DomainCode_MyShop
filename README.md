# MERN Ecommerce 2024

A modern, full-stack ecommerce application built with the MERN stack (MongoDB, Express.js, React, Node.js). This project features a robust admin panel, user authentication, product management, shopping cart, order processing, and more.

## Features

- **User Authentication**: Register, login, and manage user accounts securely.
- **Admin Dashboard**: Manage products, orders, and users with a dedicated admin interface.
- **Product Management**: Add, edit, delete, and view products with image uploads.
- **Shopping Cart**: Add products to cart, update quantities, and checkout.
- **Order Management**: Place orders, view order history, and track order status.
- **Product Reviews**: Users can leave reviews and ratings for products.
- **Responsive UI**: Modern, mobile-friendly design using React and Tailwind CSS.
- **Search & Filter**: Search for products and filter by categories, price, and ratings.
- **Payment Integration**: Supports PayPal payments (can be extended).

## Tech Stack

- **Frontend**: React, Vite, Tailwind CSS
- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **Authentication**: JWT
- **Image Uploads**: Cloudinary

## Getting Started

### Prerequisites
- Node.js (v16+ recommended)
- MongoDB (local or Atlas)
- Cloudinary account (for image uploads)
- PayPal developer account (for payments)

### Installation

1. **Clone the repository:**
   ```sh
   git clone https://github.com/Ratnesh-Jatav/MyShop.git
   cd MyShop
   ```

2. **Install dependencies:**
   - For the server:
     ```sh
     cd server
     npm install
     ```
   - For the client:
     ```sh
     cd ../client
     npm install
     ```

3. **Set up environment variables:**
   - Create a `.env` file in the `server` directory with the following:
     ```env
     MONGODB_URI=your_mongodb_connection_string
     JWT_SECRET=your_jwt_secret
     CLOUDINARY_CLOUD_NAME=your_cloud_name
     CLOUDINARY_API_KEY=your_api_key
     CLOUDINARY_API_SECRET=your_api_secret
     PAYPAL_CLIENT_ID=your_paypal_client_id
     ```

4. **Run the development servers:**
   - Start the backend:
     ```sh
     cd server
     npm run dev
     ```
   - Start the frontend:
     ```sh
     cd ../client
     npm run dev
     ```

5. **Access the app:**
   - Frontend: [http://localhost:5173](http://localhost:5173)
   - Backend API: [http://localhost:5000](http://localhost:5000)

## Folder Structure

```
MyShop/
├── client/      # React frontend
├── server/      # Node.js/Express backend
```

## Contributing

Contributions are welcome! Please open issues and submit pull requests for improvements or bug fixes.

## License

This project is licensed under the MIT License.
