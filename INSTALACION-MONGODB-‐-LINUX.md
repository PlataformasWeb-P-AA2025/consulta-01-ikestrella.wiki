# INSTALACION MONGO

## PASO 1

Antes de instalar MongoDB es una buena práctica actualizar la lista de paquetes y los paquetes

```bash
sudo apt-get update
```


## PASO 2

MongoDB usa GPG para firmar sus paquetes. Por lo cual se debe instalar gnupg para ello

```bash 
sudo apt-get install gnupg
```

![imagen](https://github.com/user-attachments/assets/713a84e4-824e-42b2-8d48-a616efb76d29)


## PASO 3

Se debe importar la Clave Pública GPG de MongoDB, este sirve para verificar la autenticidad de los paquetes de MongoDB

```bash 
curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | \ sudo gpg --dearmor -o /usr/share/keyrings/mongodb-server-8.0.gpg
```

![imagen](https://github.com/user-attachments/assets/c531ae01-d4ba-4220-999d-e9f57b3fdb10)



## PASO 4

Se debe crear el List-File adecuado para la versión de Ubuntu. Para poder ver que version tenemos se debe hacer el siguiente comando:

```bash 
lsb_release -a
```

![imagen](https://github.com/user-attachments/assets/d58e3bdd-3d49-468e-88d2-f723f73471d5)


 Si la version de ubuntu es otra se lo debera cambiar.

```bash 
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | \ sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```

![imagen](https://github.com/user-attachments/assets/fc4b86d9-aff6-4ece-824e-d0f527201024)


## PASO 5

Despues hay que recargar el sistema para que los cambios surtan efecto y el repositorio MongoDB se añada

```bash 
sudo apt-get update
```

![imagen](https://github.com/user-attachments/assets/63485804-6ae8-470e-8fee-3e0733dd3bb3)


## PASO 6

Instalar la última versión de MongoDB

```bash 
sudo apt-get install -y mongodb-org
```

![imagen](https://github.com/user-attachments/assets/1f92ffe4-67ca-4c6a-b2e3-a99e3c87f6cd)


# COMANDOS MONGODB SHELL

## Iniciar Mongo

El siguiente comando con start inicia el servicio de mongo en el terminal

```bash 
sudo systemctl start mongod
```


## Verificar Estado

Para verificar el estado del servicio

```bash 
sudo systemctl status mongod
```

![imagen](https://github.com/user-attachments/assets/df969bb4-7010-4f9b-98ad-64b9fc5fa4c8)


## Shell mongo

Desde la terminal se debe usar

```bash 
mongosh
```

![imagen](https://github.com/user-attachments/assets/0c2f1632-127a-43fe-87e2-6e63ecf75a51)

  



# BIBLIOGRAFIA

[Instalación MongoDB Página Oficial - Última Versión](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/)

[Instalación MongoDB Versión 6 - Ubuntu 20.04](https://www.ionos.com/es-us/digitalguide/paginas-web/desarrollo-web/install-mongodb-en-ubuntu/) (Para Versiones Anteriores)

[Comandos Shell MongoDB](https://www.ionos.com/es-us/digitalguide/paginas-web/desarrollo-web/mongodb-create-database/) (Conceptos de bases de datos y colecciones)

[Comandos Shell MongoDB - Página Oficial](https://www.mongodb.com/docs/mongodb-shell/run-commands/)