# Ponchoneta Store

Ponchoneta Store is a full-stack football merchandise store built with a static HTML/CSS/JavaScript frontend and a Node.js/Express backend backed by MySQL. The project includes MySQL schema dumps and AWS CloudFormation templates for deploying the application with an Application Load Balancer, EC2 Auto Scaling, RDS, CloudWatch alarms, and SNS notifications.

## Features

- Browse football merchandise from a MySQL product catalog.
- Filter products by category and search by name or description.
- Add, remove, and update products in a cart stored in browser `localStorage`.
- Collect buyer and shipping information before checkout.
- Generate Wompi integrity signatures on the backend.
- Open the Wompi payment widget from the browser.
- Create customer and order records after payment approval.
- Reduce product stock transactionally.
- Receive a Wompi webhook endpoint.
- Deploy two or more EC2 instances behind an Application Load Balancer.
- Receive CPU and unhealthy-host alerts through Amazon SNS.

## Technology

- HTML5, CSS3, and vanilla JavaScript
- Bootstrap Icons and Font Awesome
- Toastify and SweetAlert2
- Node.js 16
- Express 5
- MySQL2
- dotenv
- CORS
- Wompi Widget and integrity signatures
- Amazon EC2 and Auto Scaling
- Amazon RDS MySQL
- Application Load Balancer
- Amazon CloudWatch and SNS
- AWS CloudFormation

## Project Structure

```text
PonchonetaStore/
├── back/
│   ├── server.js          Express API and static frontend server
│   └── .env               Local database and Wompi configuration
├── front/
│   ├── index.html         Product catalog
│   ├── carrito.html       Shopping cart and checkout
│   ├── css/main.css       Responsive store styles
│   └── js/
│       ├── main.js        Product loading, filtering, and search
│       ├── carrito.js     Cart and Wompi checkout flow
│       └── menu.js        Mobile navigation
├── db/
│   └── ponchonetaDB.sql   MySQL schema and seed data
├── cloudformation/
│   ├── infraestructura.yaml  VPC, subnets, routes, and gateway
│   ├── db.yml                RDS MySQL database
│   └── app.yml               EC2, ALB, Auto Scaling, SNS, alarms
├── script.sh              Deploys all three CloudFormation stacks
├── package.json           Node.js dependencies
└── PLAN-PROYECTO.md       Original project plan and AWS scope
```

## Application Flow

```mermaid
flowchart LR
    User[Customer]
    Frontend[Static HTML/JS Frontend]
    Express[Express Backend]
    RDS[(MySQL RDS)]
    Wompi[Wompi Widget/API]

    User -->|Browse| Frontend
    Frontend -->|GET /api/products| Express
    Express -->|SQL| RDS
    Frontend -->|Generate integrity signature| Express
    Express -->|SHA-256 signature| Frontend
    Frontend -->|Open checkout widget| Wompi
    Wompi -->|Approved result/webhook| Frontend
    Frontend -->|POST /api/orders| Express
    Express -->|Transaction and stock update| RDS
```

The backend serves both the REST API and the static files in `front/`.

## Database Model

The MySQL dump creates two application tables and an order relationship.

### `products`

Stores catalog items with:

- ID and name
- Description and price
- Size, shirt type, category, team, and season
- League or country
- Stock and availability
- Image URL
- Creation and update timestamps

### `clientes`

Stores buyer information:

- Name, email, and phone number
- City and shipping address
- Creation timestamp

### `orders`

Stores completed or approved orders with:

- Buyer JSON
- Product JSON
- Order date
- Foreign key to `clientes`

The order creation endpoint inserts the customer and order in the same MySQL transaction and updates stock for every product.

## REST API

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/products` | Returns all catalog products |
| `POST` | `/api/generate-signature` | Generates a Wompi integrity signature |
| `POST` | `/api/orders` | Creates a customer, order, and stock updates |
| `POST` | `/api/webhook` | Receives Wompi webhook events |

### Create an Order

```json
{
  "productos": [
    {
      "id": 1,
      "cantidad": 2
    }
  ],
  "comprador": {
    "nombre": "Customer Name",
    "email": "customer@example.com",
    "celular": "3991111111",
    "ciudad": "Cali",
    "direccion": "Shipping Address",
    "region": "Valle del Cauca",
    "legalIdType": "CC",
    "legalId": "123456789"
  }
}
```

The server requires `productos` and `comprador` in the request body.

## Run Locally

### Requirements

- Node.js 16 or later
- npm
- MySQL 8 or compatible MySQL database
- Optional: ngrok for a public Wompi callback/webhook URL

### 1. Install dependencies

```bash
cd PonchonetaStore
npm install
```

### 2. Start MySQL

macOS with Homebrew:

```bash
brew services start mysql
mysql -u root -p
```

Create the application database and user as needed:

```sql
CREATE DATABASE ponchonetaDB;
CREATE USER 'poncho'@'localhost' IDENTIFIED BY 'change-this-password';
GRANT ALL PRIVILEGES ON ponchonetaDB.* TO 'poncho'@'localhost';
FLUSH PRIVILEGES;
```

Import the database dump:

```bash
mysql -u poncho -p ponchonetaDB < db/ponchonetaDB.sql
```

### 3. Configure environment variables

Create or update `back/.env`:

```dotenv
DB_HOST=127.0.0.1
DB_USER=poncho
DB_PASSWORD=change-this-password
DB_NAME=ponchonetaDB
PORT=3000

WOMPI_PUBLIC_KEY=replace-with-your-public-key
WOMPI_PRIVATE_KEY=replace-with-your-private-key
WOMPI_SECRET_KEY=replace-with-your-integrity-secret
```

Never commit real Wompi or database credentials.

### 4. Start the server

```bash
cd back
node server.js
```

Open:

```text
http://localhost:3000
```

The Express server serves both `front/` and the API on port `3000`.

### 5. Test Wompi locally

For a public callback suitable for local payment testing:

```bash
ngrok http 3000
```

Use the generated HTTPS URL in the Wompi configuration and payment redirect. The frontend uses `window.location.origin` for its redirect URL.

## AWS Architecture

```mermaid
flowchart TB
    Internet[Internet]
    ALB[Application Load Balancer]
    ASG[EC2 Auto Scaling Group]
    EC2A[EC2 Instance A]
    EC2B[EC2 Instance B]
    RDS[(RDS MySQL)]
    SNS[SNS Topic]
    CW[CloudWatch Alarms]

    Internet -->|HTTP port 80| ALB
    ALB --> EC2A
    ALB --> EC2B
    EC2A --> RDS
    EC2B --> RDS
    CW --> SNS
    CW -->|CPU / unhealthy targets| ASG
```

## CloudFormation Infrastructure

The deployment is divided into three CloudFormation stacks.

### 1. `WebAppNetwork`

Template:

```text
cloudformation/infraestructura.yaml
```

Creates:

- VPC with CIDR `10.0.0.0/16`
- Two public subnets
- Two private subnets
- Internet Gateway and public routes
- RDS DB subnet group
- Cross-stack exports for VPC and subnet IDs

### 2. `WebAppDatabase`

Template:

```text
cloudformation/db.yml
```

Creates:

- RDS MySQL instance
- Instance class `db.t3.micro`
- 20 GB allocated storage
- Private database subnet group
- Database security group allowing MySQL port `3306` from `10.0.0.0/16`
- Exported RDS endpoint `WebAppDatabase-RDSHost`

The RDS instance is not publicly accessible.

### 3. `WebAppApp`

Template:

```text
cloudformation/app.yml
```

Creates:

- EC2 Launch Template
- Amazon Linux 2 instance configuration
- Node.js 16 installation
- MySQL client installation
- Application repository clone
- Database initialization and SQL import
- Backend environment file
- Internet-facing Application Load Balancer
- Target group using port `3000`
- Auto Scaling Group in public subnets
- Minimum size `2`, maximum size `4`
- SNS alert topic
- CPU and unhealthy-target CloudWatch alarms

The application instances are currently in public subnets and allow SSH port `22` from `0.0.0.0/0`. This should be restricted to a trusted CIDR or replaced with AWS Systems Manager Session Manager.

## Deploy to AWS

### Prerequisites

- AWS CLI configured with valid credentials
- Permission to create VPC, RDS, EC2, ALB, Auto Scaling, SNS, and CloudWatch resources
- An existing EC2 key pair
- The key pair name must match the value used in `script.sh`
- `chmod +x script.sh` permission if needed

Create or verify the EC2 key pair in AWS. The script currently expects:

```text
llave
```

Deploy all stacks:

```bash
chmod +x script.sh
./script.sh
```

The script creates the stacks in this order:

```text
WebAppNetwork
WebAppDatabase
WebAppApp
```

It waits for each stack and prints the final Application Load Balancer URL.

## AWS Deployment Parameters

The deployment script uses:

```text
Region: us-east-1
Key pair: llave
Database user: poncho
Database password: password
SNS email: felipevelasco753@gmail.com
```

The database password appears in `script.sh`, CloudFormation parameters, and test environment setup. Replace the default value before deploying and rotate it after exposure.

## CloudFormation Operations

Show stack status:

```bash
aws cloudformation describe-stacks --stack-name WebAppApp --region us-east-1
```

Get the load balancer URL:

```bash
aws cloudformation describe-stacks \
  --stack-name WebAppApp \
  --query 'Stacks[0].Outputs[?OutputKey==`ALBURL`].OutputValue' \
  --output text \
  --region us-east-1
```

List EC2 instances:

```bash
aws ec2 describe-instances \
  --query 'Reservations[*].Instances[*].[InstanceId,Tags[?Key==`Name`]|[0].Value,PublicIpAddress]' \
  --output table
```

SSH to an instance:

```bash
chmod 400 llave.pem
ssh -i llave.pem ec2-user@<PUBLIC_IP>
```

If SSH access is no longer required, remove the SSH ingress rule or restrict it to an administrative network.

## Managing the EC2 Backend

View logs:

```bash
tail -f /home/ec2-user/server.log
```

Stop Node.js:

```bash
sudo pkill node
```

Restart the backend:

```bash
cd /home/ec2-user/app/back
nohup node server.js > /home/ec2-user/server.log 2>&1 &
```

Update environment variables on an instance:

```bash
cd /home/ec2-user/app/back
sudo vim .env
```

Required values:

```dotenv
DB_HOST=<RDS endpoint>
DB_USER=poncho
DB_PASSWORD=<database password>
DB_NAME=ponchonetaDB
WOMPI_PUBLIC_KEY=<public key>
WOMPI_PRIVATE_KEY=<private key>
WOMPI_SECRET_KEY=<integrity secret>
```

Restart Node.js after changing `.env`.

## CloudWatch and Scaling

The application includes:

- A CPU utilization alarm above `60%` for one 30-second sample.
- An unhealthy-host alarm when the target group has an unhealthy host count above `0` for two periods.
- An SNS email subscription for alerts.

The Auto Scaling Group is configured between `2` and `4` instances. CPU stress testing can be simulated locally or on an EC2 instance:

```bash
yes > /dev/null &
yes > /dev/null &
```

Stop stress processes later with:

```bash
pkill yes
```

## Wompi Payment Integration

The frontend uses the Wompi Widget and generates an integrity signature on the backend.

Signature data is assembled as:

```text
reference + amountInCents + currency + expirationTime + WOMPI_SECRET_KEY
```

The resulting SHA-256 digest is sent to the frontend and included in the widget checkout.

Important behavior:

- The frontend currently checks `transaction.status === "APPROVED"` and then creates the order.
- The webhook endpoint currently logs events but does not verify or process payment state in the database.
- Production payment logic should verify webhook signatures and maintain an immutable payment/transaction state.
- Wompi test credentials should not be used in production.

## Security Recommendations

- Rotate every credential present in `back/.env`, `app.yml`, `script.sh`, and Git history.
- Remove real Wompi keys from source files and CloudFormation scripts.
- Store secrets in AWS Secrets Manager or Parameter Store with `SecureString` parameters.
- Replace SSH port `22` exposure with AWS Systems Manager Session Manager or a restricted CIDR.
- Add HTTPS to the ALB with ACM and redirect HTTP to HTTPS.
- Restrict RDS access to the EC2 application security group instead of the VPC-wide CIDR.
- Add authentication or authorization if administrative operations are added.
- Validate and verify Wompi webhooks server-side.
- Create the order only after verified payment approval rather than from client callback alone.
- Validate the database schema and dump before production restoration.

## Known Limitations

- The frontend uses browser `localStorage` as the cart store.
- The order endpoint trusts the product data submitted by the browser for the cart, rather than recalculating prices and totals from the database.
- The stock update is transactional, but the order does not store payment or webhook status.
- The webhook does not currently persist or verify approved transactions.
- The EC2 launch template clones the public GitHub repository during first boot.
- The ALB serves HTTP without TLS.
- The database security group uses a VPC-wide CIDR instead of the EC2 instance security group.
- SSH is open to `0.0.0.0/0`.
- The deployment script contains fixed credentials and an email address.

## Cleanup

Delete the application, database, and network stacks in reverse order:

```bash
aws cloudformation delete-stack --stack-name WebAppApp --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name WebAppApp --region us-east-1

aws cloudformation delete-stack --stack-name WebAppDatabase --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name WebAppDatabase --region us-east-1

aws cloudformation delete-stack --stack-name WebAppNetwork --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name WebAppNetwork --region us-east-1
```



# Images
![Frontend](images/PonchonetaWebApp2.png)
![Cart](images/PonchonetaWebApp1.png)

