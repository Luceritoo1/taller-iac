Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/bionic64"
  config.vm.network "forwarded_port", guest: 80, host: 8080
  config.vm.provision "shell", inline: <<-SHELL
    echo "=== Iniciando automatizacion del servidor ==="
    sudo apt-get update -y
    sudo apt-get install -y apache2
    echo "<h1>Hola Mundo! Servidor web desplegado con IaC en Windows 10</h1>" | sudo tee /var/www/html/index.html
    sudo systemctl restart apache2
    echo "=== Servidor web listo y configurado ==="
  SHELL
end
