# INSTALACION MONGO

## PASO 1

Antes de instalar MongoDB es una buena práctica actualizar la lista de paquetes y los paquetes

``
sudo apt-get update
``


## PASO 2

MongoDB usa GPG para firmar sus paquetes. Por lo cual se debe instalar gnupg para ello

``sudo apt-get install gnupg``

![imagen](https://github.com/user-attachments/assets/713a84e4-824e-42b2-8d48-a616efb76d29)


## PASO 3

Se debe importar la Clave Pública GPG de MongoDB, este sirve para verificar la autenticidad de los paquetes de MongoDB

``wget -qO - https://www.mongodb.org/static/pgp/server-6.0.asc | sudo apt-key add -``

![imagen](https://github.com/user-attachments/assets/2749ab70-a365-4bbe-a4ff-664c2811f7e7)


## PASO 4

Se debe crear el List-File adecuado para la versión de Ubuntu. Para poder ver que version tenemos se debe hacer el siguiente comando:

``lsb_release -a``

 Si la version de ubuntu es otra se lo debera cambiar.

``echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list``


## PASO 5

Despues hay que recargar el sistema para que los cambios surtan efecto y el repositorio MongoDB se añada

``sudo apt-get update``

## PASO 6

Instalar la última versión de MongoDB

``sudo apt-get install -y mongodb-org``