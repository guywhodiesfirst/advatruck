# Advatruck — Transport Management System (TMS)

Advatruck is a full-stack Transport Management System (TMS) built to streamline cargo logistics, freight distribution, and driver coordination. The architecture and workflows were designed around first-hand experience working as a logistics dispatcher.

## Key Features
* **Freight Auction Platform:** Allows brokers/dispatchers to post loads and distribute freight through an auction-style bidding flow.
* **Instant Driver Notifications:** Integrates with the **Telegram Bot API** to push real-time load alerts and updates directly to drivers.
* **Automated Geocoding & Location Tracking:** Uses the **Nominatim API** to resolve addresses, calculate locations, and track shipments.
* **Containerized Setup:** Full multi-service environment orchestrated with **Docker**.

## Architecture Overview
1. Clients interact with the Blazor frontend, which communicates with the ASP.NET Core REST API.
2. Redis used for low-latency Telegram bot session bindings, TTL-bounded auth step state (email/password prompts), and live tracking metadata.
3. Events (such as assigned loads) are published to **RabbitMQ** and consumed asynchronously to trigger **Telegram** notifications and geocoding lookups via **Nominatim**.

## Getting Started

### Prerequisites
* [Docker](https://www.docker.com/) & Docker Compose

### Running Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/guywhodiesfirst/advatruck.git](https://github.com/guywhodiesfirst/advatruck.git)
   cd advatruck```
2. Configure environment variables:
    - ```cp .env.example .env```
    - Replace placeholders for **JWT_SECRET_KEY, NGROK_AUTHTOKEN, TELEGRAM_TOKEN** and **TELEGRAM_WEBHOOK_URL** with your actual values
3. Build and start the application:
    ```docker compose up --build -d```