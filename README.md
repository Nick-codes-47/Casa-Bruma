# Casa Bruma — Coffee Shop

Casa Bruma is a small coffee shop website created as a project for Next Digital's AWS course and intended to be hosted as a static website on AWS S3. The page is built as a single `index.html` file with embedded CSS and JavaScript.

## Website features

- Browse a sample catalog of four coffees and their prices.
- Place an order by entering a name, email address, product, and quantity.
- Receive a unique order ID after submitting an order.
- Look up an order by ID and change its status.
- Use the responsive interface on desktop or mobile screens.

## Run locally

Open `index.html` in a modern web browser. No packages or build tools are required.

Orders are stored in the browser's `localStorage`. They remain available in that browser after a reload, but are not shared across browsers or devices. This project has no backend, shared database, authentication, or payment processing. Use sample information when trying the order flow.
