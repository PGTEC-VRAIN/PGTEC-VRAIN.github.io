## Identificadores descentralizados

En el espacio de datos de PGTEC, los identificadores descentralizados (DID) representan identidades de forma portable y verificable criptográficamente. Son especialmente útiles para identificar organizaciones, servicios o componentes sin depender de una autoridad central.

Esta página es una introducción práctica a los DID y muestra cómo generar identificadores did:web y did:key con Docker, tal como se hizo en los experimentos de PGTEC.

Para una descripción general del uso de identidades y credenciales, consulta la página de identidades y credenciales verificables de la sección Espacio de datos.

## ¿Qué es un DID?

Un identificador descentralizado (DID) es un identificador con forma de URI que:

- Es único a nivel global y persistente
- Está vinculado a una o varias claves públicas
- Se resuelve a un documento DID, un fichero JSON con claves públicas (para autenticación y verificación) y endpoints de servicio (para la comunicación).

Un DID tiene tres partes:

- El esquema, siempre `did:`
- El nombre del método DID
- El identificador específico del método

Por ejemplo, en:

```text
did:web:example.com
```

## Método did:web
El método did:web aprovecha la infraestructura web existente, en concreto HTTPS y el sistema de nombres de dominio (DNS), para crear y resolver DID.

Un DID did:web se construye directamente a partir de un nombre de dominio (y una ruta opcional), por lo que es muy legible. Por ejemplo: ```did:web:example.com```

Resolución: el documento DID se aloja en el servidor web correspondiente, en una ubicación *well-known* como esta: ```https://example.com/.well-known/did.json```

## Método did:key
El método did:key es la forma más simple de DID, ya que el identificador se deriva directamente de una clave pública.

El identificador específico del método es una codificación de la clave pública. Por ejemplo: ```did:key:z6MkjBWPPa1njEKygyr3LR3pRKkqv714vyTkfnUdP6ToFSH5```

Resolución: el documento DID se puede generar por completo a partir del propio DID, sin consultas de red externas. Es autocontenido.

## Configuración automatizada con Docker

Usamos una imagen de Docker para crear los DID a partir de un par de claves y un certificado.

El par de claves y el certificado se crean así:

```sh
mkdir example

# Create a key pair.
openssl ecparam -genkey -name prime256v1 -noout -out example/key-pair.pem

# That can be read like this:
openssl ec -in example/key-pair.pem -text -noout

# Create a self-signed certificate from the key pair.
openssl req -x509 -new -key example/key-pair.pem -out example/cert.pem -days 365 -nodes

# That can be read like this:
openssl x509 -in example/cert.pem -text -noout
```

### Configuración de did:web

Con el certificado asociado al par de claves, podemos generar el did.json ejecutando un contenedor Docker:

```sh
docker run -p 8080:8080 -v ./example/cert.pem:/certs/tls.crt -it mortega5/did-helper:0.0.1 -didType web -hostUrl example.com -outputFormat json_jwk -certPath /certs/tls.crt
```

Esto imprime el contenido de un fichero JSON. Si usamos una página principal como example.com, ese contenido debe ser accesible en ```example.com/.well-known/did.json```.

Si queremos usar un enlace profundo, hay que ejecutar el contenedor con el enlace completo:

```sh
docker run -p 8080:8080 -v ./example/cert.pem:/certs/tls.crt -it mortega5/did-helper:0.0.1 -didType web -hostUrl example.com/specific/page -outputFormat json_jwk -certPath /certs/tls.crt
```

Y publicar el JSON resultante en ```example.com/specific/page/did.json```. En este caso el identificador sería did:web:example.com:specific:page

### Configuración de did:key

Con el certificado asociado al par de claves, podemos generar el did:key y el did.json ejecutando un contenedor Docker:

```sh
docker run -p 8080:8080 -v ./example/cert.pem:/certs/tls.crt -v ./example/key-pair.pem:/certs/tls.key -it mortega5/did-helper:0.0.2 -didType key -certPath /certs/tls.crt -keyPath /certs/tls.key
```

Si aparece el error ```exec /did-helper/did-helper: exec format error```, hay que ejecutar:

```sh
docker run --rm --privileged multiarch/qemu-user-static --reset -p yes
```

antes de volver a lanzar el contenedor.

No hace falta alojar el did.json de un did:key. Basta con usar el identificador y la clave privada (guardada en example/key-pair.pem) para demostrar que somos los titulares de ese did:key.


## Licencia

Distribuido bajo la licencia AGPL-3.0. Consulta `LICENSE` para más información.

<!-- CONTACT -->

## Contacto

Enlace del proyecto: [https://github.com/PGTEC-VRAIN](https://github.com/PGTEC-VRAIN)
