# Savorya — Next-Gen Cloud Food Delivery Platform

A modular, production-oriented online food delivery platform built with **Python Flask**, **Bootstrap 5**, **Amazon DynamoDB**, **Amazon SNS**, **AWS IAM**, and **AWS EC2**.

---

## 1. Architecture & Technology Stack

- **Frontend:** HTML5, CSS3 (custom enterprise SaaS design system), ES6+ JavaScript, Bootstrap 5, Chart.js
- **Backend:** Python 3.11+ / Flask Application Factory (`create_app`), Blueprints, Repository + Service Layer pattern, `Flask-WTF` CSRF protection
- **Storage Abstraction (`STORAGE_BACKEND`):**
  - `local` — persistent SQLite database (`instance/food_delivery.db`) for zero-dependency local development and verification
  - `dynamodb` — Amazon DynamoDB via `boto3` across 4 tables (`Users`, `Restaurants`, `FoodItems`, `Orders`) with targeted GSIs
- **Notifications (`SNS_ENABLED`):**
  - Amazon SNS (`boto3`) publishing order lifecycle events (**Placed / Pending**, **Confirmed**, **Dispatched / Out for Delivery**, **Delivered**) with non-fatal error handling and per-order audit logging
- **Cloud Hosting & Security:** AWS EC2 (Gunicorn + `systemd` + Nginx reverse proxy), least-privilege EC2 IAM Instance Profile role (no hardcoded credentials)

---

## 2. Project Structure

```text
food delivery/
├── app/
│   ├── __init__.py                 # Flask app factory, extensions, filters, error handlers
│   ├── config.py                   # Environment-driven configuration
│   ├── extensions.py               # Shared CSRFProtect instance
│   ├── aws/
│   │   ├── clients.py              # Boto3 DynamoDB & SNS factories (IAM role aware)
│   │   ├── dynamodb_setup.py       # Idempotent DynamoDB table & GSI provisioning
│   │   └── sns_notifier.py         # Configurable SNS publisher + failure handling
│   ├── repositories/
│   │   ├── __init__.py             # Storage backend factory (local vs dynamodb)
│   │   ├── base.py                 # Repository interfaces & domain exceptions
│   │   ├── local_sqlite.py         # SQLite repository implementation
│   │   └── dynamodb_repo.py        # Amazon DynamoDB repository implementation
│   ├── services/
│   │   ├── auth_service.py         # Registration, login, hashing, session helpers
│   │   ├── catalog_service.py      # Restaurant/menu search & admin catalog CRUD
│   │   ├── cart_service.py         # Session cart with server-side price resolution
│   │   ├── order_service.py        # Checkout, history, status transitions, notifications
│   │   └── analytics_service.py    # Admin KPI & revenue aggregations
│   ├── routes/
│   │   ├── main.py                 # Homepage, restaurants, menu pages, /health
│   │   ├── auth.py                 # Customer register, login, logout, profile
│   │   ├── cart.py                 # Cart view & AJAX JSON endpoints
│   │   ├── orders.py               # Checkout, order history, tracking, cancel
│   │   └── admin.py                # Admin login, dashboard, CRUD, order status mgmt
│   ├── utils/
│   │   ├── decorators.py           # @login_required, @admin_required
│   │   └── validators.py           # Input validators & domain constants
│   ├── static/                     # css/, js/, img/
│   └── templates/                  # base.html, main/, auth/, orders/, admin/, errors/
├── deploy/
│   ├── iam-policy.json             # Least-privilege EC2 IAM policy template
│   ├── food-delivery.service       # Gunicorn systemd service definition
│   └── nginx.conf                  # Nginx reverse-proxy configuration
├── scripts/
│   ├── seed_data.py                # Seeds sample restaurants, dishes, optional admin
│   ├── create_admin.py             # Secure CLI admin account creator
│   └── create_dynamodb_tables.py   # Provisions the 4 DynamoDB tables + GSIs
├── tests/                          # Pytest suite (phases 1–6)
├── .env.example
├── requirements.txt
└── run.py
```

---

## 3. Local Development Setup

### Windows (PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt

Copy-Item .env.example .env
# Edit .env and set a strong SECRET_KEY

# Seed sample restaurants and dishes into local SQLite
python scripts/seed_data.py

# Create an admin account for /admin/login
python scripts/create_admin.py --email admin@example.com --name "Platform Admin"

# Run the development server
python run.py
```

### Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
python scripts/seed_data.py
python scripts/create_admin.py --email admin@example.com --name "Platform Admin"
python run.py
```

Visit `http://127.0.0.1:5000` for the customer storefront and `http://127.0.0.1:5000/admin/login` for the Admin Console.

---

## 4. Testing Instructions

Run the complete automated test suite (`pytest`):

```powershell
.venv\Scripts\python.exe -m pytest -v
```

Test coverage across modules:
- [test_phase1_foundation.py](file:///c:/Users/Vishnu/Videos/food%20delivery/tests/test_phase1_foundation.py): App factory, `/health`, error handlers, security headers, validators, SQLite repositories
- [test_phase2_auth.py](file:///c:/Users/Vishnu/Videos/food%20delivery/tests/test_phase2_auth.py): Customer registration, password hashing, login/logout, open-redirect prevention, profile updates, CSRF
- [test_phase3_catalog_cart.py](file:///c:/Users/Vishnu/Videos/food%20delivery/tests/test_phase3_catalog_cart.py): Idempotent seeding, restaurant/dish/category search, menu filters, cart pricing, single-restaurant conflict `409`, CSRF on AJAX APIs
- [test_phase4_orders.py](file:///c:/Users/Vishnu/Videos/food%20delivery/tests/test_phase4_orders.py): Checkout validation, server-side total recalculation, order history, live tracking API, IDOR `403` enforcement, `Pending`-only cancellation
- [test_phase5_admin.py](file:///c:/Users/Vishnu/Videos/food%20delivery/tests/test_phase5_admin.py): Admin RBAC, restaurant & food CRUD, order status transitions, revenue analytics
- [test_phase6_aws.py](file:///c:/Users/Vishnu/Videos/food%20delivery/tests/test_phase6_aws.py): DynamoDB `Decimal` roundtrip, GSI queries, pagination, `botocore.stub.Stubber` table creation, SNS publish success/failure handling, non-fatal checkout/admin resilience

---

## 5. AWS Integration Setup

### A. Amazon DynamoDB Schema

| Table | Partition Key | Global Secondary Indexes |
| :--- | :--- | :--- |
| `Users` | `user_id` (`S`) | `email-index` (`email` HASH) |
| `Restaurants` | `restaurant_id` (`S`) | — |
| `FoodItems` | `item_id` (`S`) | `restaurant-index` (`restaurant_id` HASH, `category` RANGE), `category-index` (`category` HASH, `item_id` RANGE) |
| `Orders` | `order_id` (`S`) | `user-orders-index` (`user_id` HASH, `created_at` RANGE), `status-orders-index` (`status` HASH, `created_at` RANGE) |

Provision all 4 tables in `PAY_PER_REQUEST` mode using:

```bash
STORAGE_BACKEND=dynamodb AWS_REGION=us-east-1 python scripts/create_dynamodb_tables.py
```

*(Optional: set `DYNAMODB_TABLE_PREFIX=Prod_` in `.env` if hosting multiple environments in one AWS account.)*

### B. Amazon SNS Notifications

1. Open **Amazon SNS Console** → **Topics** → **Create topic** (`Standard`, e.g., `savorya-order-updates`).
2. Copy the Topic ARN (`arn:aws:sns:<region>:<account-id>:savorya-order-updates`).
3. Create subscriptions (Email, SMS, or SQS/Lambda) and confirm the subscription.
4. Set in `.env`:
   ```dotenv
   SNS_ENABLED=true
   SNS_TOPIC_ARN=arn:aws:sns:us-east-1:123456789012:savorya-order-updates
   ```
5. Notifications are triggered automatically on **Pending (Placed)**, **Confirmed**, **Out for Delivery (Dispatched)**, and **Delivered**. Any AWS error is caught, logged, and recorded in the order's `notification_log` without blocking order placement or status updates.

### C. AWS IAM Least-Privilege Configuration

Never place `AWS_ACCESS_KEY_ID` or `AWS_SECRET_ACCESS_KEY` on your EC2 server.

1. Open **IAM Console** → **Policies** → **Create policy** → **JSON**.
2. Paste `deploy/iam-policy.json` and replace `<AWS_REGION>`, `<AWS_ACCOUNT_ID>`, `<TABLE_PREFIX>` (empty string if unused), and `<SNS_TOPIC_NAME>`.
3. Name the policy `SavoryaEC2LeastPrivilegePolicy`.
4. Create an **IAM Role** (`SavoryaEC2Role`) with trusted entity **AWS service → EC2** and attach `SavoryaEC2LeastPrivilegePolicy`.
5. Attach `SavoryaEC2Role` to your EC2 instance (**Actions → Security → Modify IAM role**). Boto3 will automatically obtain short-lived credentials via EC2 IMDSv2.

---

## 6. AWS EC2 Deployment Instructions (Ubuntu 22.04 / 24.04)

1. **Launch EC2 Instance:**
   - AMI: Ubuntu Server 24.04 LTS (`t3.small` or `t3.micro`)
   - IAM Instance Profile: `SavoryaEC2Role`
   - Security Group inbound rules:
     - `HTTP (80)` from `0.0.0.0/0`
     - `SSH (22)` from **My IP** only

2. **Install System Packages:**
   ```bash
   sudo apt update && sudo apt install -y python3-venv python3-pip nginx git
   ```

3. **Deploy Application to `/opt/savorya`:**
   ```bash
   sudo mkdir -p /opt/savorya
   sudo chown $USER:www-data /opt/savorya
   # Copy or git clone your project files into /opt/savorya
   cd /opt/savorya
   python3 -m venv .venv
   .venv/bin/pip install --upgrade pip
   .venv/bin/pip install -r requirements.txt
   ```

4. **Configure Production `.env`:**
   ```bash
   cp .env.example .env
   python3 -c "import secrets; print(secrets.token_hex(32))"
   ```
   Edit `/opt/savorya/.env`:
   ```dotenv
   FLASK_ENV=production
   FLASK_DEBUG=false
   SECRET_KEY=<paste-generated-64-char-hex-secret>
   SESSION_COOKIE_SECURE=false   # Set to true once HTTPS/TLS is configured
   STORAGE_BACKEND=dynamodb
   AWS_REGION=us-east-1
   DYNAMODB_TABLE_PREFIX=
   SNS_ENABLED=true
   SNS_TOPIC_ARN=arn:aws:sns:us-east-1:<account-id>:<topic-name>
   ```

5. **Create Tables, Seed Sample Data & Create Admin:**
   ```bash
   cd /opt/savorya
   set -a && source .env && set +a
   .venv/bin/python scripts/create_dynamodb_tables.py
   .venv/bin/python scripts/seed_data.py
   .venv/bin/python scripts/create_admin.py --email admin@yourdomain.com
   ```

6. **Configure `systemd` (Gunicorn) and Nginx:**
   ```bash
   sudo cp /opt/savorya/deploy/food-delivery.service /etc/systemd/system/food-delivery.service
   sudo systemctl daemon-reload
   sudo systemctl enable --now food-delivery
   sudo systemctl status food-delivery

   sudo cp /opt/savorya/deploy/nginx.conf /etc/nginx/sites-available/savorya
   sudo ln -sf /etc/nginx/sites-available/savorya /etc/nginx/sites-enabled/savorya
   sudo rm -f /etc/nginx/sites-enabled/default
   sudo nginx -t && sudo systemctl restart nginx
   ```

7. **Verify Live Deployment:**
   - Open `http://<EC2_PUBLIC_IP>/health` — verify `"status": "healthy"`, `"backend": "dynamodb"`, `"sns_enabled": true`.
   - Open `http://<EC2_PUBLIC_IP>/` to browse restaurants and place a test order.
