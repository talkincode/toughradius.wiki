## Quick start

[中文](quickstart_cn)

### System environment dependencies

- Operating System：Support cross-platform deployment (Linux, Windows, MacOS, etc.)
- Database server: PostgreSQL 14+

### Database initialization

> Please do the installation and configuration yourself, first make sure your database server is running. [Database Setup](https://github.com/talkincode/toughradius/wiki/Database-Setup)

Running database creation scripts and creating dedicated users

```
CREATE USER toughradius WITH PASSWORD 'toughradius';
CREATE DATABASE toughradius WITH OWNER toughradius;
GRANT ALL PRIVILEGES ON DATABASE toughradius TO toughradius;
```

### Installation and Configuration

Let's take v8.0.1 as an example

Download the software distribution from [Releases Page](https://github.com/talkincode/toughradius/releases)

> If you have some development skills, you can compile your own version

```
curl https://github.com/talkincode/toughradius/releases/download/v8.0.6/toughradius_amd64 -O /tmp/toughradius

chmod +x /tmp/toughradius && /tmp/toughradius -install

```

Before proceeding, make sure that you have created the database and that the database server is running

Modifying configuration file [/etc/toughradius.yml](Configuration.md)


> The following installation method will download and build the latest toughradius version (Support for v8.0.2 and later)

```bash
# If you don't have golang installed on your server, use the following method to install it 

wget https://go.dev/dl/go1.21.6.linux-amd64.tar.gz
rm -rf /usr/local/go && tar -C /usr/local -xzf go1.21.6.linux-amd64.tar.gz
export PATH=$PATH:/usr/local/go/bin

# Install toughradius using the go command
go install github.com/talkincode/toughradius/v8@latest

toughradius -install
```

Start the service with the following commands

    systemctl enable toughradius
    systemctl start toughradius

### Access the console

Open the browser and enter the URL: `http://your-ip:1816`

The default username and password are `admin/toughradius`