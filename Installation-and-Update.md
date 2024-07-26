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