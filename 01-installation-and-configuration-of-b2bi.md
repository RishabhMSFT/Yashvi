# Installation and Configuration of B2BI

## What this topic covers

IBM B2B Integrator (B2BI) is an enterprise platform for integrating business documents between trading partners. Installation and configuration is about preparing the software, database, network, security, and runtime environment so the platform can process documents reliably.

## Why installation matters

If the platform is not installed and configured correctly, later topics such as partner setup, protocol communication, and business process execution will fail in confusing ways. A weak installation usually shows up later as connection problems, database errors, missing services, or certificate failures.

## Core ideas

- B2BI is usually deployed in a server or cluster setup rather than as a single desktop app.
- It depends on a supported database for metadata, process state, and configuration.
- It requires a Java runtime, application server components, storage, and network connectivity.
- Configuration is not only “install software”; it also includes certificates, keys, adapters, partner profiles, mailboxes, communication channels, and system parameters.

## Typical installation flow

1. Verify hardware, OS, database, and Java prerequisites.
2. Install the base product binaries.
3. Configure the database connection and create the platform schema.
4. Set up runtime services and node parameters.
5. Configure security artifacts such as certificates and keys.
6. Enable communication adapters and channels.
7. Validate the console, logs, and service health.

## Detailed walkthrough

### 1. Prerequisite validation

Before installation, confirm that the operating system version, Java version, database version, and storage layout are supported together. Check firewall rules, DNS resolution, service accounts, and permission access to the intended directories. If the environment is containerized, also confirm cluster access, image registry access, and resource quotas.

### 2. Product installation

Install the product binaries and supporting files into the expected directory structure. This phase usually lays down the application runtime, command-line utilities, and installation utilities. The output should be predictable and repeatable so the same build can be deployed to non-production and production environments.

### 3. Database configuration

The database is central to B2BI because it stores configuration, process state, and operational metadata. During setup, create the schema, configure the JDBC connection, validate credentials, and verify that the platform can read and write without latency or permission problems. A misconfigured database often causes startup failures or unexpected runtime instability.

### 4. Runtime and node setup

Configure node names, cluster membership, memory settings, log locations, and service definitions. In larger environments, multiple nodes may share the workload, so consistent node configuration is important. Any mismatch between nodes can produce inconsistent behavior during failover or load balancing.

### 5. Security configuration

Import certificates, private keys, and trust chains required by partners or internal services. Decide which keys are used for transport security, signing, encryption, or both. Set up password policies, keystore protection, and renewal ownership.

### 6. Adapter and channel setup

Enable the adapters needed for the business use case, such as SFTP, FTP/S, or HTTP/S. Each adapter needs endpoint details, credentials, path rules, retry behavior, and logging configuration. A good configuration also defines how failed transfers are retried or escalated.

### 7. Validation

Start with a simple health check: can the console open, can the database connect, can the adapter initialize, and are logs writing in the expected location? Then run a tiny test document through the platform to confirm that configuration, routing, and persistence all work end to end.

## Step-by-step installation example

### Scenario
You are installing B2BI on a Linux server in a test environment. The machine has 16 GB RAM, Java 11 is already installed, and PostgreSQL is running on the same machine.

### Step 1: Verify prerequisites

Before you start, confirm:

```
# Check Java version (should be 11 or higher)
java -version

# Check disk space (B2BI needs ~10 GB minimum)
df -h

# Check that PostgreSQL is running
systemctl status postgresql

# Verify network connectivity to the server
curl http://localhost:5432 || echo "PostgreSQL not accessible on this port"

# Check PostgreSQL version (should be 12 or higher)
psql --version
```

If any check fails, fix it before proceeding.

### Step 2: Create a service account

B2BI should run under its own user account, not as root:

```
# Create the B2BI user
sudo useradd -m -s /bin/bash b2bi

# Create directories owned by this user
sudo mkdir -p /opt/b2bi
sudo mkdir -p /var/log/b2bi
sudo mkdir -p /var/data/b2bi
sudo chown -R b2bi:b2bi /opt/b2bi /var/log/b2bi /var/data/b2bi
sudo chmod 755 /opt/b2bi /var/log/b2bi /var/data/b2bi

# Verify
ls -la /opt/b2bi
```

### Step 3: Prepare the database

Create a database and user for B2BI:

```
# Connect to PostgreSQL as the admin user
sudo su - postgres
psql

# Create the database and user (in psql)
CREATE DATABASE b2bidb;
CREATE USER b2biuser WITH PASSWORD 'SecurePassword123';
GRANT ALL PRIVILEGES ON DATABASE b2bidb TO b2biuser;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO b2biuser;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON SEQUENCES TO b2biuser;

# Verify
\l
\du
\q

# Exit the postgres user shell
exit
```

### Step 4: Download and extract B2BI binaries

Assume the B2BI installation file is `b2bi-11.0.0-linux-x86_64.tar.gz`:

```
# Download or copy the file to a temporary location
cd /tmp
tar -xzf b2bi-11.0.0-linux-x86_64.tar.gz

# Move to the installation directory
sudo mv b2bi-11.0.0/* /opt/b2bi/
sudo chown -R b2bi:b2bi /opt/b2bi
cd /opt/b2bi
```

### Step 5: Run the installer

B2BI typically provides an installer script:

```
# Switch to the b2bi user
sudo su - b2bi

# Navigate to the installation directory
cd /opt/b2bi

# Run the installer (usually called install.sh or similar)
./install.sh

# Follow the prompts:
# - Installation directory: /opt/b2bi
# - Data directory: /var/data/b2bi
# - Log directory: /var/log/b2bi
# - Database host: localhost
# - Database port: 5432
# - Database name: b2bidb
# - Database user: b2biuser
# - Database password: SecurePassword123
# - Enable HTTPS: yes (if certificate available)
# - Node name: b2bi-node-1
# - Memory: 4GB (leave 4 GB for the OS)
```

### Step 6: Create the database schema

After the installer runs, initialize the database:

```
# Still as the b2bi user
cd /opt/b2bi/bin

# Run the schema creation tool
./dbsetup.sh create

# Output should show:
# "Schema created successfully"
# "Tables initialized"
```

### Step 7: Configure adapter endpoints

Edit the adapter configuration to enable SFTP (example):

```
# Edit the adapter configuration file
vi /opt/b2bi/config/adapters.xml

# Add or verify SFTP adapter is enabled:
<adapter name="SFTP" enabled="true">
  <property name="port" value="2222" />
  <property name="threads" value="10" />
  <property name="timeout" value="30" />
</adapter>

# Save and exit
```

### Step 8: Load initial certificates

If you have SSL certificates for HTTPS or partner communication, load them:

```
# Copy your certificate files to the config directory
cp /path/to/server.crt /opt/b2bi/config/certs/
cp /path/to/server.key /opt/b2bi/config/certs/
cp /path/to/ca-bundle.crt /opt/b2bi/config/certs/

# Set correct permissions
chmod 600 /opt/b2bi/config/certs/*.key
chmod 644 /opt/b2bi/config/certs/*.crt
```

### Step 9: Start the platform

Start B2BI for the first time:

```
# Still as the b2bi user
cd /opt/b2bi/bin

# Start the service
./startup.sh

# Monitor the startup logs
tail -f /var/log/b2bi/platform.log

# Wait for the message: "Platform started successfully"
# or "Ready to accept connections"
```

### Step 10: Verify the installation

Check that B2BI is running and responding:

```
# Open a new terminal (as any user)

# Check if the process is running
ps aux | grep b2bi

# Check if the console port is listening (usually 8080 or 8443 for HTTPS)
netstat -tlnp | grep java

# Test the console URL
curl -k https://localhost:8443/b2bi
# or
curl http://localhost:8080/b2bi

# If you see HTML content, the console is up
```

### Step 11: Log into the console

Open a browser and navigate to the console:

```
URL: https://localhost:8443/b2bi
or  http://localhost:8080/b2bi

Default credentials (change immediately):
Username: admin
Password: admin

After login:
- Go to Administration > System Health
- Verify that all services show "Running" in green
- Check that the database connection shows "Connected"
```

### Step 12: Run a simple test

Create a test document to verify end-to-end processing:

1. In the console, go to Trading Partners and create a test partner named "TEST_PARTNER".
2. Create a simple business process that receives an EDI file and logs it.
3. Use the console's Test Tool to send a small X12 850 file.
4. Verify that the file was picked up, processed, and stored.
5. Check `/var/log/b2bi/` for success logs.

### Post-installation checklist

- [ ] Database is accessible and responding.
- [ ] All services show as running in the console.
- [ ] Logs are being written to `/var/log/b2bi/`.
- [ ] SFTP adapter is enabled and listening.
- [ ] Certificates are loaded and trusted.
- [ ] Test document was processed successfully.
- [ ] Backup strategy is in place.
- [ ] Ownership and escalation are documented.

## End-to-end example

Suppose you are setting up B2BI for one partner who sends daily purchase orders through SFTP. The installation needs a working database, an SFTP adapter, a partner mailbox, and a process that receives the file, validates it, stores state, and routes it to the next system. If the database credentials are wrong, the process will not record state correctly. If the SFTP key is missing, no file will arrive. If the file directory permission is wrong, the adapter will see the file but fail to pick it up.

## Troubleshooting focus

- Startup fails: check database access, node configuration, and Java compatibility.
- Adapter does not come up: check protocol settings, certificates, and network reachability.
- File is not processed: check directory permissions, schedule settings, and process definitions.
- Console opens but functions fail: check backend services, DB connectivity, and schema integrity.

## What a beginner should understand

- The installation path may differ by organization, but the concepts stay the same.
- Configuration is split between platform-level settings and business-level settings.
- Many issues come from incorrect database setup, file permissions, certificate trust, or network access.

## Hands-on goals

- Identify all prerequisites before installing.
- Explain the purpose of the database in B2BI.
- Know where logs and configuration artifacts are stored.
- Understand how to verify whether the platform started correctly.

## Diagram

```mermaid
flowchart LR
	A[Prerequisites] --> B[Install binaries]
	B --> C[Configure database]
	C --> D[Set runtime services]
	D --> E[Load security artifacts]
	E --> F[Enable adapters]
	F --> G[Validate startup]
```

## Quiz

1. Why does B2BI depend on a supported database?
2. Which configuration items are platform-level versus partner-level?
3. What are two common causes of a failed startup after installation?

## Quiz answers

1. Because the database stores configuration, runtime state, partner data, and audit information needed for the platform to function.
2. Platform-level items include node settings, database connections, and runtime services. Partner-level items include protocols, endpoints, certificates, and document routing rules.
3. Common causes include bad database credentials or connectivity, incompatible Java or product versions, missing permissions, and invalid node or adapter settings.

## Common mistakes

- Ignoring version compatibility between OS, Java, database, and B2BI.
- Using weak certificate or key management practices.
- Skipping environment-specific configuration and copying production values into lower environments.
- Not validating permissions for file transfer directories and log locations.

## Checkpoint

You should be able to answer: what must be ready before B2BI can process one document end to end?