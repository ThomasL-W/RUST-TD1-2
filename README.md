# 🦀 Rust TD — Stock Aggregator + WebSocket Live Dashboard

This repository contains a complete Rust async project based on two workshop specifications:
- rust-1.md: a multi-source stock price aggregator (Tokio, SQLx, tracing)
- rust-2.md: a WebSocket broadcast server with a real-time browser dashboard

The system works as follows:
1) the aggregator fetches stock prices and writes them to PostgreSQL
2) it emits a NOTIFY new_price event
3) the WebSocket server LISTENs to database notifications and broadcasts updates
4) the dashboard receives and displays data instantly (auto-reconnect and filtering)

--------------------------------------------------------------------------------

Repository layout

rust-td/
├── src/
│   ├── main.rs               # Aggregator (rust-1.md)
│   └── websocket_server.rs   # WebSocket Server (rust-2.md)
├── dashboard.html            # Real-time browser dashboard
├── Cargo.toml
├── .env                      # Create locally
├── rust-1.md
└── rust-2.md

--------------------------------------------------------------------------------

Features

Aggregator (src/main.rs):
- Async foundations with mock fetching and timing
- Parallel API calls per symbol using tokio::join!
- PostgreSQL persistence with sqlx and connection pooling
- Periodic execution every 60 seconds using tokio::time::interval
- Graceful shutdown with Ctrl+C (tokio::signal::ctrl_c)
- Structured logging with tracing
- Extra: --fetch-once flag for quick single-run testing
- Bonus: emits NOTIFY new_price for real-time propagation to the WebSocket server

WebSocket server (src/websocket_server.rs):
- Handles multiple concurrent WebSocket clients
- Broadcasts updates using tokio::sync::broadcast
- Event-driven updates via PostgreSQL LISTEN/NOTIFY
- Client subscriptions:
  {"type":"subscribe","symbols":["AAPL","MSFT"]}
  {"type":"unsubscribe"}
- Optional price change indicators (direction + percentage)

Dashboard (dashboard.html):
- Connects to ws://127.0.0.1:8080
- Displays one card per (symbol, source)
- “NEW” badge on first-time updates
- Price change indicators (if provided by the server)
- Automatic reconnection on disconnect
- Symbol filtering (client-side + subscription messages)

--------------------------------------------------------------------------------

Prerequisites

You need:
- Rust + Cargo
- PostgreSQL

Check installation:

rustc --version
cargo --version
psql --version

--------------------------------------------------------------------------------

Installation

Clone the repository and build:

git clone <your-repo-url>
cd rust-td
cargo build --release

--------------------------------------------------------------------------------

PostgreSQL setup

Start PostgreSQL:

Linux:
sudo service postgresql start

macOS (Homebrew):
brew services start postgresql

Create a user:

sudo -u postgres psql
CREATE USER your_username WITH PASSWORD 'yourpassword' SUPERUSER;
\q

Create the database:

createdb -U your_username stock_prices_db

If permission is denied:

sudo -u postgres createdb stock_prices_db
sudo -u postgres psql -c "ALTER DATABASE stock_prices_db OWNER TO your_username;"

Create the table:

psql -U your_username -d stock_prices_db
CREATE TABLE stock_prices (
    id SERIAL PRIMARY KEY,
    symbol VARCHAR(10) NOT NULL,
    price DOUBLE PRECISION NOT NULL,
    source VARCHAR(50) NOT NULL,
    timestamp BIGINT NOT NULL
);
CREATE INDEX idx_symbol_timestamp ON stock_prices(symbol, timestamp DESC);
\q

--------------------------------------------------------------------------------

Environment variables

Create a .env file at the project root:

touch .env

Example content:

DATABASE_URL=postgresql://your_username:yourpassword@localhost/stock_prices_db
ALPHA_VANTAGE_KEY=your_key
FINNHUB_KEY=your_key

Notes:
- Replace credentials with your own.
- Depending on the workshop version, the project may use mock data or real API calls.

--------------------------------------------------------------------------------

Running the system

There are two binaries:
- main → stock price aggregator
- websocket_server → WebSocket server

Quick test (single execution):

cargo run --release -- --fetch-once

Verify data:

psql -U your_username -d stock_prices_db -c "SELECT symbol, price, source, timestamp FROM stock_prices ORDER BY id DESC LIMIT 12;"

Run the aggregator in periodic mode:

cargo run --release

Run the WebSocket server in a second terminal:

cargo run --release --bin websocket_server

Open the dashboard:

Linux:
xdg-open dashboard.html

macOS:
open dashboard.html

Windows:
start dashboard.html

Expected behavior:
- Connected status
- Live stock cards updating
- Automatic reconnection if the server restarts
- Symbol filtering working

--------------------------------------------------------------------------------

Manual real-time test (LISTEN/NOTIFY)

Insert a test row and trigger a notification:

psql -U your_username -d stock_prices_db -c "
INSERT INTO stock_prices (symbol, price, source, timestamp)
VALUES ('TEST', 999.99, 'Manual', EXTRACT(EPOCH FROM NOW())::BIGINT);
NOTIFY new_price;
"

Expected:
- WebSocket server reacts immediately
- Dashboard updates instantly (no 60s delay)

--------------------------------------------------------------------------------

Troubleshooting

Database does not exist:
createdb -U your_username stock_prices_db

Password authentication failed:
sudo -u postgres psql
ALTER USER your_username WITH PASSWORD 'newpassword';
\q

Cannot connect to PostgreSQL:
sudo service postgresql status
sudo service postgresql start

Table does not exist:
Re-run the CREATE TABLE statements in stock_prices_db.

WebSocket shows “Disconnected”:
- Ensure cargo run --release --bin websocket_server is running
- Check that port 8080 is free
- Inspect server logs

No updates arriving:
- Verify the aggregator inserts data
- Check that NOTIFY new_price is emitted
- Test with a manual NOTIFY

--------------------------------------------------------------------------------

Technology stack

- Rust
- Tokio (async runtime)
- SQLx (PostgreSQL async)
- tokio-tungstenite (WebSocket)
- serde / serde_json
- chrono
- tracing + tracing-subscriber
- tokio broadcast channels (pub/sub)

--------------------------------------------------------------------------------

Author

Thomas Leonelli-Wendling — ESILV Fintech A4
