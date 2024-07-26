## Distribution Package

The easiest way to set up `rpxy-webui` is by using the pre-compiled distribution packages. While we do not have a package server yet, this will be available soon. Currently, the package depends on `apache24/httpd` and will make the web address `/rpxy-webui` available on all configured virtual hosts.

### Prerequisites

- **Package Manager**: `apt`` or dnf`_, depending on OS_

**Download and install it (Debian/Ubuntu)**

   ```bash
   wget https://github.com/Gamerboy59/rpxy-webui/releases/latest/download/rpxy-webui_all.deb && apt-get install -y rpxy-webui_all.deb --fix-broken
   ```

**Download and install it (RedHat/Alma/Rocky)**

   ```bash
   wget https://github.com/Gamerboy59/rpxy-webui/releases/latest/download/rpxy-webui.el9.noarch.rpm && dnf install -y rpxy-webui.el9.noarch.rpm
   ```

Once this has finished installing, you can access `rpxy-webui` at `http://<your-ip>/rpxy-webui`.

## Installation (pre-compiled)

To install and run rpxy-webui using the pre-build packages, follow these steps:

### Prerequisites

- **Webserver**: Apache 2.4.x with `mod_rewrite` enabled
- **PHP**: >= 8.2

1. **Download and extract latest release**

   ```bash
   curl -L https://github.com/Gamerboy59/rpxy-webui/releases/latest/download/rpxy-webui.tar.gz | tar -xzC /var/www/html/
   cd /var/www/html/
   ```
   Fix file permissions depending on your system (e.g. `chown -R www-data:www-data /var/www/html/`).  
   Do not forget to adopt the path in the commands above.

2. **Add empty database file**
   ```bash
   touch /var/www/html/database/database.sqlite
   ```

3. **Generate Application Key**
   ```bash
   php artisan key:generate
   ```

4. **Run Migrations and seed database**
   ```bash
   php artisan migrate --seed
   ```
   
5. **Start rpxy server**
   ```bash
   ./target/release/rpxy -w -c /var/www/html/rpxy-webui/storage/app/config.toml
   ```
   You should preferably run rpxy in a background process or service unit.

### Update

1. **Download new files**
   ```bash
   curl -L https://github.com/Gamerboy59/rpxy-webui/releases/latest/download/rpxy-webui.tar.gz | tar -xzC /var/www/html/
   cd /var/www/html/
   ```

2. **Generate Application Key**
   ```bash
   php artisan migrate
   ```

## Installation (self compile)

To install and run rpxy-webui compiling it yourself, follow these steps:

### Prerequisites

- **PHP**: >= 8.2
- **Composer**: Dependency Manager for PHP
- **Node.js**: >= 18.x and npm
- **MySQL**: >= 5.7

### Step-by-Step Guide

1. **Clone the Repository**

   ```bash
   git clone https://github.com/Gamerboy59/rpxy-webui.git
   cd rpxy-webui
   ```

2. **Install PHP Dependencies**
   ```bash
   composer install
   ```

3. **Install Node Dependencies**
   ```bash
   npm install
   npm run build
   ```

4. **Environment Configuration**
   ```bash
   cp .env.example .env
   ```
   If you want to use MySQL, update the following environment variables in the .env file:
   ```
   DB_CONNECTION=mysql
   DB_HOST=localhost
   #DB_PORT=3306
   DB_DATABASE=your_database
   DB_USERNAME=your_username
   DB_PASSWORD=your_password
   ```

5. **Generate Application Key**
   ```bash
   php artisan key:generate
   ```

6. **Run Migrations and seed database**
   ```bash
   php artisan migrate --seed
   ```
   
7. **Start rpxy server**
   ```bash
   ./target/release/rpxy -w -c /var/www/html/rpxy-webui/storage/app/config.toml
   ```
   You should preferably run rpxy in a background process or service unit.

8. **Start the Development Server** (optional)
   ```bash
   php artisan serve
   ```
   Make sure to only expose the /public/ path of your laravel webapp to the internet.

### Update

1. **Pull changes from Repository**

   ```bash
   cd /var/www/html/rpxy-webui
   git pull
   ```

2. **Update PHP Dependencies**
   ```bash
   composer install
   ```

3. **Update Node Dependencies**
   ```bash
   npm upgrade
   npm run build
   ```

4. **Run Migrations and seed database**
   ```bash
   php artisan migrate
   ```

## Container

You can use `rpxy-webui` in a container, either independently or in conjunction with `rpxy`. Special configuration is required if you intend to use `rpxy` with dynamically defined ports in the configuration, as then the container needs to be set up with host networking. However, this is not necessary if you plan to use only the pre-exposed ports 80 and 443.

### Prerequisites

- **Container Runtime**: Docker, Podman, K3s, K8s or similar
- **Container Manager**: Docker Compose or similar tools are needed if you want to run `rpxy-webui` and `rpxy` together as containers.

### Standalone

`rpxy-webui` can be run in its own container. You will need to ensure that the configuration file for `rpxy` is made available to the container.

**Start container from docker.io registry**

   ```bash
   docker run -d -p 80:80 -p 443:443 --name rpxy-webui Gamerboy59/rpxy-webui:latest
   ```


### Combined with rpxy

When used together with `rpxy` as container too, you can simplify the deployment process and also make sure they can share the configuration file. For dynamic port configuration, this configuration requires additional setup to ensure proper networking and integration between the containers.

**Download compose file and start containers**

   ```bash
   wget https://raw.githubusercontent.com/Gamerboy59/rpxy-webui/main/.build/Container/compose.yaml && docker compose up
   ```