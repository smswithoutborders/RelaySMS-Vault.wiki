RelaySMS Vault is a core security component of the RelaySMS ecosystem. It ensures secure handling of:

- **Authentication & Authorization**: Managing user access and permissions
- **Access Token Grants**: Securely storing and managing access tokens for various protocols
- **Data Security**: Encrypting sensitive user data and ensuring secure message transmission

## Getting Started

### Requirements

- **Database**: [MySQL](https://www.mysql.com/) (≥ 8.0.28), [MariaDB](https://mariadb.org/), or [SQLite](https://www.sqlite.org/)
- **Python**: [Python](https://www.python.org/) (≥ [3.8.10](https://www.python.org/downloads/release/python-3810/))
- **Virtual Environments**: [Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html)

### Dependencies (Ubuntu)

Install required system packages:

```bash
sudo apt update
sudo apt install python3-dev libmysqlclient-dev apache2 apache2-dev make libapache2-mod-wsgi-py3
```

### Installation

1. Create and activate a virtual environment:

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
