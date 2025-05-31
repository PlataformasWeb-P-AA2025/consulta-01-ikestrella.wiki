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

``echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list``

![imagen](https://github.com/user-attachments/assets/2749ab70-a365-4bbe-a4ff-664c2811f7e7)


## PASO 4

Se debe crear el List-File adecuado para la versión de Ubuntu. Para poder ver que version tenemos se debe hacer el siguiente comando:

``lsb_release -a``

![imagen](https://github.com/user-attachments/assets/d58e3bdd-3d49-468e-88d2-f723f73471d5)


 Si la version de ubuntu es otra se lo debera cambiar.

``echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list``

![imagen](https://github.com/user-attachments/assets/5962334c-27ac-4eb0-bc0f-4c1bcb062ca3)


## PASO 5

Despues hay que recargar el sistema para que los cambios surtan efecto y el repositorio MongoDB se añada

``sudo apt-get update``

![imagen](https://github.com/user-attachments/assets/1d69d4b7-faa6-4cd1-ae5f-0e69ac2a107a)


## PASO 6

Instalar la última versión de MongoDB

``sudo apt-get install -y mongodb-org``

![imagen](https://github.com/user-attachments/assets/b3a36bd2-0abe-49a0-80d3-25b6e5eb355f)

