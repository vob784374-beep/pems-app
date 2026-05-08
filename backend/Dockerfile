# =============================================================================
# PHP Composer & Laravel Backend Dockerfile
# Service: child-schedule-backend
# =============================================================================

# Base image with PHP and Composer
FROM composer:2.7 AS composer

# =============================================================================
# Build Stage: Install PHP dependencies
# =============================================================================
FROM php:8.3-fpm AS backend-builder

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    curl \
    libpng-dev \
    libonig-dev \
    libxml2-dev \
    zip \
    unzip \
    libzip-dev \
    nodejs \
    npm \
    && rm -rf /var/lib/apt/lists/*

# Install PHP extensions
RUN docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) \
    pdo \
    pdo_mysql \
    mbstring \
    exif \
    pcntl \
    bcmath \
    gd \
    zip

# Install Redis extension for caching
RUN pecl install redis \
    && docker-php-ext-enable redis

# Get Composer
COPY --from=composer /usr/bin/composer /usr/bin/composer

# Set working directory
WORKDIR /var/www

# Copy composer files first for better caching
COPY backend/composer.json backend/composer.lock* ./

# Install Laravel dependencies
RUN composer install --no-dev --optimize-autoloader --no-interaction

# Copy application code
COPY backend/ ./

# Generate application key
RUN php artisan key:generate --force

# Set proper permissions
RUN chown -R www-data:www-data /var/www \
    && chmod -R 755 /var/www/storage \
    && chmod -R 755 /var/www/bootstrap/cache

# =============================================================================
# Production Stage: Final image
# =============================================================================
FROM php:8.3-fpm AS backend-production

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    curl \
    libpng-dev \
    libonig-dev \
    libxml2-dev \
    zip \
    unzip \
    libzip-dev \
    && rm -rf /var/lib/apt/lists/*

# Install PHP extensions
RUN docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) \
    pdo \
    pdo_mysql \
    mbstring \
    exif \
    pcntl \
    bcmath \
    gd \
    zip

# Install Redis extension
RUN pecl install redis \
    && docker-php-ext-enable redis

# Copy Composer
COPY --from=composer /usr/bin/composer /usr/bin/composer

# Set working directory
WORKDIR /var/www

# Copy built application
COPY --from=backend-builder /var/www .

# Expose port 9000 (PHP-FPM default)
EXPOSE 9000

# Start PHP-FPM
CMD ["php-fpm"]
