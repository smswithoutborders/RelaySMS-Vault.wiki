# RelaySMS Vault Documentation

## Table of Contents

- [Overview](#overview)
- [Quick Development Setup](#quick-development-setup)
- [System Requirements](#system-requirements)
- [Installing System Dependencies (Ubuntu)](#installing-system-dependencies-ubuntu)
- [Manual Installation](#manual-installation)
- [Configuration](#configuration)

## Overview

RelaySMS Vault is a core security component of the RelaySMS ecosystem. It ensures secure handling of:

- **Authentication & Authorization**: Managing user access and permissions
- **Access Token Grants**: Securely storing and managing access tokens for various protocols
- **Data Security**: Encrypting sensitive user data and ensuring secure message transmission

## Quick Development Setup

> [!NOTE]
>
> **Before running the quick setup scripts, make sure you have installed all required system dependencies as described in the [Installing System Dependencies (Ubuntu)](#installing-system-dependencies-ubuntu) section below.**

For rapid development setup, you can use the provided scripts:

```bash
source scripts/quick-setup
./scripts/quick-start
```

- `quick-setup` will:

  - Create a Python virtual environment if one does not exist
  - Install all required Python dependencies
  - Set up a simple `.env` file configured to use SQLite as the database
  - Export the `.env` variables to the current shell
  - Generate hashing and encryption keys

- `quick-start` will:
  - Start the gRPC server, gRPC internal server, and REST server

> [!NOTE]
>
> This setup is intended for development only. Do not use in production.

## System Requirements

- **Database**: [MySQL](https://www.mysql.com/) (≥ 8.0.28), [MariaDB](https://mariadb.org/), or [SQLite](https://www.sqlite.org/)
- **Python**: [Python](https://www.python.org/) (≥ [3.8.10](https://www.python.org/downloads/release/python-3810/))
- **Virtual Environments**: [Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html)

## Installing System Dependencies (Ubuntu)

Install required system packages:

```bash
sudo apt update
sudo apt install python3-dev libmysqlclient-dev apache2 apache2-dev make libapache2-mod-wsgi-py3
```

## Manual Installation

1. **Create and activate a virtual environment:**

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Configuration

Below are the main environment variables used to configure RelaySMS Vault. These can be set individually in your shell or loaded automatically from a `.env` file.  
If using a `.env` file, ensure it is sourced or loaded so the variables are exported to your environment.

**Example:**

To load variables from a `.env` file:

```bash
set -a
source .env
set +a
```

Or set variables individually:

```bash
export HOST=localhost
export PORT=19000
# ...and so on
```

### Server Configuration

- `SSL_SERVER_NAME`: The server name for SSL certificates (default: `localhost`)
- `HOST`: Host address for the REST server (default: `localhost`)
- `PORT`: Port for the REST server (default: `19000`)
- `SSL_PORT`: SSL port for the REST server (default: `19001`)
- `SSL_CERTIFICATE`: Path to the SSL certificate file (optional)
- `SSL_KEY`: Path to the SSL key file (optional)
- `SSL_PEM`: Path to the SSL PEM file (optional)

### gRPC Configuration

- `GRPC_HOST`: Host address for the gRPC server (default: `localhost`)
- `GRPC_PORT`: Port for the gRPC server (default: `8000`)
- `GRPC_SSL_PORT`: SSL port for the gRPC server (default: `8001`)
- `GRPC_INTERNAL_PORT`: Port for the internal gRPC server (default: `8443`)
- `GRPC_INTERNAL_SSL_PORT`: SSL port for the internal gRPC server (default: `8444`)

### Security Keys

- `SHARED_KEY`: Path to the encryption key file (default: `encryption.key`). **This file must contain a 32-byte key.**
- `HASHING_SALT`: Path to the hashing salt file (default: `hashing.key`). **This file must contain a 32-byte key.**

### Database Configuration

- `MYSQL_HOST`: MySQL server host (default: `127.0.0.1`)
- `MYSQL_USER`: MySQL username
- `MYSQL_PASSWORD`: MySQL password
- `MYSQL_DATABASE`: MySQL database name (default: `relaysms_vault`)
- `SQLITE_DATABASE_PATH`: Path to SQLite database file (default: `vault.db`)

### Twilio Configuration

- `TWILIO_ACCOUNT_SID`: Twilio Account SID
- `TWILIO_AUTH_TOKEN`: Twilio Auth Token
- `TWILIO_SERVICE_SID`: Twilio Service SID
- `TWILIO_PHONE_NUMBER`: Twilio phone number

### OTP

- `MOCK_OTP`: If `true`, enables mock OTP for development/testing (default: `true`)

### CORS

- `ORIGINS`: List of allowed CORS origins (default: `[]`)

### Keystore

- `KEYSTORE_PATH`: Path to the keystore directory (default: `keystore`)
- `STATIC_X25519_KEYSTORE_PATH`: Path to static X25519 keystore (default: `keystore/static_x25519`)

### Logging

- `LOG_LEVEL`: Logging level (default: `info`)

### Dummy Data

- `DUMMY_PHONENUMBERS`: Dummy phone numbers for development/testing (default: `+237123456789`)
- `DUMMY_PASSWORD`: Dummy password for development/testing (default: `dummy_password`)
