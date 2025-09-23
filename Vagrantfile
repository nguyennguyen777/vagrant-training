# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Box Ubuntu 20.04
  config.vm.box = "ubuntu/focal64"
  config.vm.box_version = "20240821.0.1"

  # Mạng private
  config.vm.network "private_network", ip: "192.168.33.10"

  # Mạng public (tắt để tránh prompt chọn adapter khi chạy non-interactive)
  # config.vm.network "public_network"

  # Đồng bộ mã nguồn vào web root của Apache
  config.vm.synced_folder "./sources", "/var/www/html", create: true, owner: "www-data", group: "www-data"

  # Cấu hình VirtualBox
  config.vm.provider "virtualbox" do |vb|
    vb.gui = true
    vb.memory = "4096"
    vb.cpus = 2
  end

  # Provision cài đặt ban đầu
  config.vm.provision "shell", inline: <<-SHELL
    apt-get update
    # Cài Apache, PHP, MySQL và tiện ích
    DEBIAN_FRONTEND=noninteractive apt-get install -y \
      apache2 \
      php \
      libapache2-mod-php \
      php-mysql \
      php-cli \
      php-curl \
      php-xml \
      php-mbstring \
      mysql-server \
      unzip \
      git \
      make \
      net-tools

    # Bật mod_rewrite cho Apache
    a2enmod rewrite

    # Cấu hình VirtualHost mặc định trỏ đến /var/www/html và bật AllowOverride
    cat >/etc/apache2/sites-available/000-default.conf <<'EOVHOST'
    <VirtualHost *:80>
      ServerAdmin webmaster@localhost
      DocumentRoot /var/www/html

      <Directory /var/www/html>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
      </Directory>

      ErrorLog ${APACHE_LOG_DIR}/error.log
      CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>
EOVHOST

    systemctl restart apache2

    # Tạo quyền sở hữu cho thư mục web root (đề phòng đồng bộ lần đầu)
    chown -R www-data:www-data /var/www/html || true
  SHELL

  config.vm.boot_timeout = 600
end
