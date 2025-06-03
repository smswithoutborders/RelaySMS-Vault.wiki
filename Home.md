# RelaySMS Vault Documentation

## Table of Contents

- [Overview](#overview)
- [Quick Development Setup](#quick-development-setup)
- [System Requirements](#system-requirements)
- [Installing System Dependencies (Ubuntu)](#installing-system-dependencies-ubuntu)
- [Manual Installation](#manual-installation)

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
