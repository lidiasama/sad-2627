<img width="575" height="137" alt="image" src="https://github.com/user-attachments/assets/e4c4a77a-43f5-4133-8c39-2d165f33ecd4" /># Práctica 2 (v2) · Pasarela de acceso con OpenVPN y Easy-RSA
## Módulo 0378 Seguridad y Alta Disponibilidad · 2º ASIX · RA3 (criterios d, e y f)
El técnico externo de Torrent S.L. necesita llegar al HMI de la planta desde fuera. En la Práctica 1 decidiste que el HMI no se publica en Internet. Ahora montas una CA propia con Easy-RSA y la pasarela VPN que le deja entrar solo si presenta un certificado emitido por esa CA, y compruebas que no llega a nada más.
## Parte 0 · La red del laboratorio
### 0.1 Adaptadores en VirtualBox
Cada VM conserva el adaptador que ya usabas (NAT o solo anfitrión). Lo llamamos gestión: sirve para instalar paquetes y pasar ficheros. Añade estos adaptadores de tipo Red interna:

VM | Adaptador de red interna
---|------------------------
dmz-vpn | Uno en net-externa y otro en net-lan
srv-hmi | Uno en net-lan
svr-ca | Uno en net-lan
Cliente | 	Uno en net-extern

Los nombres de interfaz (enp0s3, enp0s8…) cambian de una máquina a otra. Averigua los tuyos con:
- ```ip -br a```

### 0.2 Direcciones IP
En cada máquina, pon la IP de la tabla en el adaptador que corresponda (sustituye IFACE por el nombre de tu interfaz)
- ```sudo ip addr add 203.0.113.10/24 dev IFACE_EXTERNA```    # dmz-vpn, interfaz de net-externa
- ```sudo ip addr add 10.0.20.1/24 dev IFACE_LAN```       # dmz-vpn, interfaz de net-lan
- ```sudo ip addr add 10.0.20.20/24 dev IFACE_LAN```      # srv-hmi
- ```sudo ip addr add 10.0.20.30/24 dev IFACE_LAN```      # srv-ca
- ```sudo ip addr add 203.0.113.50/24 dev IFACE_EXTERNA```    # cliente
- ```sudo ip link set IFACE_EXTERNA up```

Estas direcciones se pierden al reiniciar. Para que persistan, añádelas a la configuración de red de tu distribución (netplan o /etc/network/interfaces).

Comprueba la conectividad dentro de cada red:
- ```ping -c 2 203.0.113.10```    # desde el cliente
- ```ping -c 2 10.0.20.20```      # desde dmz-vpn

### 0.3 Ruta de retorno en srv-hmi
Para que srv-hmi sepa cómo contestar a los clientes de la VPN, dile que la red 10.8.0.0/24 está detrás de la pasarela:
- ```sudo ip route add 10.8.0.0/24 via 10.0.20.1```

### 0.4 Antes de montar nada: sin VPN no se llega
Desconecta los adaptadores de gestión de todas las máquinas (en VirtualBox, desmarca «Cable conectado»). Si no lo haces, el cliente podría llegar al HMI por esa vía y la prueba no valdría.

Volverás a conectarlos solo para instalar paquetes y copiar ficheros (Partes 1, 2, 4 y 6.3). Antes de la Parte 5, déjalos desconectados otra vez.

Desde el cliente:
- ```ping -c 2 10.0.20.20```

## Entrega 0. Captura del ping fallando (sin ruta o sin respuesta) y de ip -br a en el cliente.
  <img width="847" height="232" alt="image" src="https://github.com/user-attachments/assets/1daaa0e4-fb00-4401-975e-9bac12f0adf2" />


## Parte 1 · Montar la CA con Easy-RSA y emitir los certificados
En la UD3 montaste una CA a mano con openssl. Easy-RSA es un conjunto de scripts del propio proyecto OpenVPN que automatiza esos mismos comandos: tú indicas qué quieres (build-ca, gen-req, sign-req…) y él lanza por debajo los openssl necesarios, en la estructura de carpetas correcta y llevando el registro de todo lo emitido. Es la herramienta habitual para montar la PKI de una VPN.

**Qué hace Easy-RSA por debajo**
Nada de lo que hace es nuevo para ti. Esta tabla relaciona cada orden con lo que hacías en la UD3:

Easy-RSA |	Qué hace por debajo
---------|-------------------
init-pki	| Crea la carpeta pki/ donde irá todo
build-ca	| Genera la clave de la CA (protegida con contraseña) y su certificado autofirmado, con CA:TRUE
gen-req	| Genera una clave privada y una petición de firma (CSR), como openssl genrsa + openssl req -new
import-req	| Copia la petición a la carpeta pki/reqs/ de la CA
sign-req server / sign-req client	| Firma con openssl ca, aplicando las extensiones del fichero x509-types/server o x509-types/client, y lo anota en el registro pki/index.txt
revoke	| Marca el certificado como revocado (R) en el registro
gen-crl	| Genera la lista de revocación (pki/crl.pem) a partir del registro

**Dónde se hace cada cosa**
Cada máquina tiene su propia carpeta pki/, y solo la de srv-ca es una CA:
```mermaid
  flowchart LR
    G["dmz-vpn<br/>gen-req<br/>(clave + vpn-gw.req)"] -- "vpn-gw.req" --> CA["srv-ca<br/>import-req<br/>sign-req"]
    T["Cliente<br/>gen-req<br/>(clave + tecnico01.req)"] -- "tecnico01.req" --> CA
    CA -- "vpn-gw.crt<br/>ca.crt<br/>crl.pem" --> G
    CA -- "tecnico01.crt<br/>ca.crt" --> T
```
- Cada máquina genera su propia clave privada y solo envía a la CA la petición (.req), que es pública. Las claves privadas no viajan nunca.
- La CA devuelve el certificado firmado y su ca.crt (público).

### 1.1 Instalar Easy-RSA y preparar la PKI de la CA
En srv-ca:
- ```sudo apt update```
- ```sudo apt install -y easy-rsa```
- ```make-cadir ~/easy-rsa-ca```
- ```cd ~/easy-rsa-ca```
- ```./easyrsa version```

make-cadir crea una carpeta de trabajo con el script easyrsa y los ficheros de configuración. 
Necesitas Easy-RSA 3.1 o superior (Debian 12 y Ubuntu 24.04 la traen). Si ./easyrsa version te da una versión anterior (por ejemplo Ubuntu 22.04), descarga una reciente:

- ```wget https://github.com/OpenVPN/easy-rsa/releases/download/v3.2.1/EasyRSA-3.2.1.tgz```
- ```mkdir ~/easy-rsa-ca && tar xzf EasyRSA-3.2.1.tgz -C ~/easy-rsa-ca --strip-components=1```
- ```cd ~/easy-rsa-ca```
- ```./easyrsa version```

Inicializa la PKI:
- ```./easyrsa init-pki```

Esto crea la carpeta pki/. Cuidado: init-pki borra una pki/ que ya exista. Se ejecuta una sola vez en srv-ca. Si lo lanzas después de crear la CA, la pierdes.

### 1.2 Crear la CA
- ```./easyrsa build-ca```

Te hará dos preguntas:
1. Contraseña de la clave de la CA (dos veces). Protege ca.key: quien la robe necesitará además esta contraseña. Anótala: si la pierdes, la CA no sirve.
2. Common Name de la CA. Escribe Torrent S.L. VPN CA.

Comprueba qué has creado:
- ```openssl x509 -in pki/ca.crt -noout -subject -dates -ext basicConstraints,keyUsage```
- ```find pki -maxdepth 2 | sort```

Debes ver CA:TRUE y Certificate Sign, CRL Sign, y una validez de unos 10 años. En pki/ aparecen, entre otros:
Fichero o carpeta |	Qué es
------------------|----------
ca.crt|	Certificado de la CA. Público: es lo que se reparte
private/ca.key	| Clave privada de la CA. No sale nunca de srv-ca
index.txt	1 El registro: una línea por certificado emitido (V válido, R revocado, E caducado)
reqs/	| Peticiones de firma recibidas
issued/	| Certificados emitidos

Es el mismo tipo de registro que lleva openssl ca: aquí lo crea y lo mantiene Easy-RSA por ti. Los números de serie de los certificados son aleatorios en las versiones recientes.

### 1.3 Certificado de la pasarela (servidor)
#### Paso A · En dmz-vpn: generar la clave y la petición. Aprovecha para instalar ya todo lo que usarás en la práctica:
- ```sudo apt update```
- ```sudo apt install -y easy-rsa openvpn nftables```
- ```make-cadir ~/easy-rsa```
- ```cd ~/easy-rsa```
- ```./easyrsa init-pki```
- ```./easyrsa gen-req vpn-gw nopass```

(Si tu versión de Easy-RSA es anterior a la 3.1, usa la descarga del apartado 1.1 en lugar de make-cadir.)

Cuando pregunte el Common Name, escribe vpn.torrent.local. Se crean dos ficheros:
- pki/private/vpn-gw.key: la clave privada de la pasarela. Se queda aquí.
- pki/reqs/vpn-gw.req: la petición de firma. Contiene la clave pública y el nombre, y va firmada con la clave privada para probar que quien la pide la posee. Es lo único que viaja a la CA.

nopass deja la clave sin contraseña. Un servicio tiene que poder arrancar solo, sin que nadie escriba nada, así que se protege con permisos de fichero (apartado 2.2) y no con contraseña.

#### Paso B · Llevar la petición a srv-ca. 
Copia ~/easy-rsa/pki/reqs/vpn-gw.req a srv-ca (por ejemplo, a /tmp/) con scp o con una carpeta compartida de VirtualBox. Recuerda que solo se conecta el adaptador de gestión mientras copias.

#### Paso C · En srv-ca: importar y firmar.
- ```cd ~/easy-rsa-ca```
- ```./easyrsa import-req /tmp/vpn-gw.req vpn-gw```
- ```./easyrsa --subject-alt-name="DNS:vpn.torrent.local,IP:203.0.113.10" sign-req server vpn-gw```

sign-req te pide escribir yes y la contraseña de la CA. El resultado es pki/issued/vpn-gw.crt.

Comprueba el resultado:
- ```openssl verify -CAfile pki/ca.crt pki/issued/vpn-gw.crt```
- ```openssl x509 -in pki/issued/vpn-gw.crt -noout -ext extendedKeyUsage,subjectAltName```
- ```cat x509-types/server```


Debes ver OK, TLS Web Server Authentication y la IP 203.0.113.10 en el subjectAltName.

### 1.4 Certificado del cliente (el técnico)
Es el mismo proceso que en 1.3, con el papel contrario, en el cliente.
#### Paso A · En el cliente: generar clave y petición.
- ```sudo apt update```
- ```sudo apt install -y easy-rsa openvpn```
- ```make-cadir ~/easy-rsa```
- ```cd ~/easy-rsa```
- ```./easyrsa init-pki```
- ```./easyrsa gen-req tecnico01 nopass```

Common Name: tecnico01. Ese nombre aparecerá en el registro de la pasarela cada vez que conecte, así que se sabe quién entró y no solo desde qué IP. La clave privada (pki/private/tecnico01.key) se queda en el cliente. Solo viaja pki/reqs/tecnico01.req.

(En una empresa real, la clave del técnico llevaría contraseña. Aquí usamos nopass para que la práctica no te pida la contraseña en cada conexión.)

#### Paso B · Llevar la petición a srv-ca. Igual que en 1.3.
- ```scp ~/easy-rsa/pki/reqs/tecnico01.req asix@IP_GESTION_SRV_CA:/tmp/```
  - Verificación: Introduce yes si pide huella SSH y la contraseña de asix; al terminar, tecnico01.req aparecerá en /tmp/ de srv-ca
  
#### Paso C · En srv-ca: importar y firmar como client.
- ```cd ~/easy-rsa-ca```
- ```./easyrsa import-req /tmp/tecnico01.req tecnico01```
- ```./easyrsa sign-req client tecnico01```
  - Escribe yes para confirmar y pon la contraseña de tu CA. Verificación: Se habrá generado pki/issued/tecnico01.crt

Comprueba y revisa el registro:
- ```openssl verify -CAfile pki/ca.crt pki/issued/tecnico01.crt```
- ```openssl x509 -in pki/issued/tecnico01.crt -noout -ext extendedKeyUsage```
- ```cat x509-types/client```
- ```cat pki/index.txt```
  - Verificación: Debe devolver OK, mostrar TLS Web Client Authentication y listar dos líneas válidas (V) en pki/index.txt (una para vpn-gw y otra para tecnico01)
    <img width="910" height="192" alt="image" src="https://github.com/user-attachments/assets/4191f91b-431a-43c3-bb0d-61f71d3d968f" />
    

Comprueba también que cada certificado solo vale para su papel. Las dos primeras órdenes deben fallar con unsuitable certificate purpose, y las dos últimas deben dar OK:
- ```openssl verify -purpose sslclient -CAfile pki/ca.crt pki/issued/vpn-gw.crt```       # la pasarela como cliente: falla
- ```openssl verify -purpose sslserver -CAfile pki/ca.crt pki/issued/tecnico01.crt```    # el técnico como servidor: falla
- ```openssl verify -purpose sslserver -CAfile pki/ca.crt pki/issued/vpn-gw.crt```       # la pasarela como servidor: OK
- ```openssl verify -purpose sslclient -CAfile pki/ca.crt pki/issued/tecnico01.crt```    # el técnico como cliente: OK
    <img width="501" height="100" alt="image" src="https://github.com/user-attachments/assets/dbd53e35-47c4-4a58-a291-45562b27281c" />

  - Verificación: Las dos primeras órdenes deben fallar con unsuitable certificate purpose y las dos últimas deben dar OK
La diferencia con el de la pasarela, vista al revés: si la pasarela cayera en manos de un atacante, su certificado (serverAuth) no le serviría para entrar como técnico, y un certificado de técnico no sirve para hacerse pasar por la pasarela. Por eso x509-types/client dice extendedKeyUsage = clientAuth y keyUsage = digitalSignature, y no lleva subjectAltName: un cliente no tiene que demostrar un nombre de red.

### 1.5 Lista de revocación (CRL) inicial
En srv-ca:
- ```./easyrsa gen-crl```
- ```openssl crl -in pki/crl.pem -noout -nextupdate```

La CRL caduca (180 días por defecto en Easy-RSA; los certificados que emite duran 825 días). Si caduca, OpenVPN rechaza todas las conexiones. Hay que renovarla antes con otro ./easyrsa gen-crl y copiarla a la pasarela.

## Entrega 1. (a) Salida de openssl verify y de -ext extendedKeyUsage para los dos certificados; (b) el contenido de pki/index.txt; (c) en dos líneas, qué diferencias hay entre x509-types/server y x509-types/client y por qué importan.
A) <img width="880" height="156" alt="image" src="https://github.com/user-attachments/assets/158e48ef-337d-4891-8873-0e70e602caf4" />

B) <img width="862" height="48" alt="image" src="https://github.com/user-attachments/assets/bff1b498-ab06-40cc-8be0-2668112ba92f" />

C) x509-types/server define extendedKeyUsage = serverAuth (junto con firma digital y cifrado de claves), mientras que x509-types/client fija extendedKeyUsage = clientAuth (solo firma digital) y omite el Subject Alternative Name.
Esta separación es fundamental para evitar suplantaciones (Man-in-the-Middle): impide que un técnico use su certificado válido para montar una pasarela VPN falsa y engañar a otros clientes, o que un certificado de servidor se utilice para autenticarse como usuario.

### 1.6 Qué se copia a cada máquina
Copia los ficheros con scp usando el adaptador de gestión (conéctalo solo mientras copias) o con una carpeta compartida de VirtualBox

  <img width="640" height="292" alt="image" src="https://github.com/user-attachments/assets/fed05173-d09c-4ce6-b410-7ba7fa8029e8" />

  <img width="452" height="97" alt="image" src="https://github.com/user-attachments/assets/2bda6eeb-07b9-4598-a8cc-5776a7b5729a" />


Máquina	| Recibe (de srv-ca)	|Se queda en la máquina |	Nota
---------|--------------------|------------------------|------
dmz-vpn |	pki/ca.crt, pki/issued/vpn-gw.crt, pki/crl.pem	| vpn-gw.key (la generó ella)	| ca.crt y crl.pem son públicos
Cliente |	pki/ca.crt, pki/issued/tecnico01.crt	| tecnico01.key (lo generó él) |	La clave es privada
srv-ca |	Las peticiones vpn-gw.req y tecnico01.req	| ca.key	| ca.key no sale nunca
Nadie |	ca.key, vpn-gw.key, tecnico01.key	| |	Cada clave privada se queda donde se generó

Apaga srv-ca cuando termines de firmar. Una CA apagada no se puede atacar.

## Parte 2 · La pasarela dmz-vpn
### 2.1 Instalar OpenVPN y activar el reenvío
Si en el apartado 1.3 ya instalaste openvpn y nftables, este paso solo lo comprueba. Necesitas conexión a Internet para instalar paquetes, así que haz esto con el adaptador de gestión conectado y desconéctalo después.
- ```sudo apt update```
- ```sudo apt install -y openvpn nftables
- ```openvpn --version | head -1

    <img width="912" height="111" alt="image" src="https://github.com/user-attachments/assets/a526ad38-af87-4f3a-9e4e-597f1eefdfb7" /> 

Activa el reenvío de paquetes entre interfaces (la pasarela tiene que encaminar tráfico):
- ```echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-forward.conf```
- ```sudo sysctl --system```
- ```sysctl net.ipv4.ip_forward```

    <img width="392" height="31" alt="image" src="https://github.com/user-attachments/assets/367b1973-8322-42f6-8bd6-cf3a8f349848" />


### 2.2 Colocar los ficheros
Copia a tu carpeta personal de dmz-vpn los tres ficheros que te devuelve srv-ca (ca.crt, vpn-gw.crt y crl.pem; mira el apartado 1.6). La clave privada de la pasarela ya está aquí, en ~/easy-rsa/pki/private/.
- ```sudo mkdir -p /etc/openvpn/server```
- ```sudo cp ca.crt vpn-gw.crt crl.pem /etc/openvpn/server/```
- ```sudo cp ~/easy-rsa/pki/private/vpn-gw.key /etc/openvpn/server/```
-  ```sudo chmod 600 /etc/openvpn/server/vpn-gw.key```
-  ```sudo chmod 644 /etc/openvpn/server/crl.pem```
    <img width="647" height="85" alt="image" src="https://github.com/user-attachments/assets/d3a564e1-d85f-4879-837e-ccd3c43f4137" />

  La CRL debe poder leerla el usuario sin privilegios con el que se ejecutará OpenVPN, por eso va con permisos de lectura.
  
**Qué estás colocando y por qué**

Fichero	| De dónde viene |	Para qué lo usa la pasarela	| ¿Secreto?
--------|----------------|------------------------------|----------
ca.crt |	srv-ca	| Para verificar los certificados de los técnicos: «¿esta firma es de la CA en la que confío?»	| No
vpn-gw.crt	| srv-ca	| Es lo que enseña a cada cliente para demostrar quién es	| No
vpn-gw.key |	Generada aquí en el apartado 1.3	| Con ella firma durante el handshake y demuestra que el certificado es suyo. Sin esta clave, el certificado no sirve de nada	| Sí
crl.pem	| srv-ca |	Para rechazar certificados que seguían vigentes pero se han anulado (por ejemplo, un portátil robado) |	No

Fíjate en que vpn-gw.key no ha salido nunca de dmz-vpn: la CA solo vio la petición.

Los comandos:
- ```mkdir -p /etc/openvpn/server``` crea la carpeta donde el servicio openvpn-server@server busca su configuración. Si dejas todo ahí, los nombres de fichero de server.conf no necesitan ruta.
- ```chmod 600 vpn-gw.key``` deja la clave privada legible solo por root.
- ```chmod 644 crl.pem``` la deja legible por todos.

¿Por qué la CRL es legible y la clave no? OpenVPN arranca como root, lee las claves y luego renuncia a sus privilegios (user nobody en la configuración). Así, si alguien explota un fallo del servicio, entra como un usuario sin poderes y no como root. La clave se lee una vez al arrancar y queda en memoria (persist-key). Pero la CRL se vuelve a leer en cada conexión nueva, ya sin privilegios, y por eso debe poder leerla nobody.

### 2.3 Clave de protección del canal de control
- ```cd /etc/openvpn/server```
- ```sudo openvpn --genkey secret ta.key```
- ```sudo chmod 600 ta.key```
  
    <img width="612" height="50" alt="image" src="https://github.com/user-attachments/assets/1391ed1d-b052-40cc-b948-d25131efa0bc" />

Esta clave la tendrá también el cliente, así que es secreta. Con ella, la pasarela ignora cualquier paquete que no la conozca, antes de empezar a negociar TLS.

**Qué es esta clave y qué protege**
OpenVPN usa dos canales dentro del mismo puerto UDP:
- El canal de control, donde cliente y servidor hacen el handshake TLS: se muestran los certificados, se comprueban y se acuerdan las claves de sesión
- El canal de datos, por donde viajan los paquetes del técnico, cifrados con esas claves de sesión.

ta.key es una clave compartida (la misma en los dos extremos) que protege el canal de control desde el primer paquete. Con la opción tls-crypt, cada paquete de control va cifrado y firmado con ella. Esto tiene tres efectos:
1. La pasarela se vuelve silenciosa. Un paquete que llega al puerto 1194 sin la firma correcta se descarta sin responder. Un escáner no recibe nada que le diga que ahí hay un OpenVPN.
2. Se reduce la superficie de ataque. Quien no conoce la clave no llega a la parte TLS del servidor, que es la más compleja y donde históricamente han aparecido fallos. Los paquetes malformados se descartan antes.
3. El handshake no se ve. Los certificados no viajan en claro, así que un observador de la red no ve ni a qué certificado corresponde la conexión.

Lo que no hace: no autentica al usuario. Eso lo hace el certificado. Tampoco cifra los datos del técnico: eso lo hace el canal de datos con las claves de sesión. Conocer ta.key no basta para entrar, solo permite llegar hasta la puerta del handshake, donde sigue haciendo falta un certificado válido. Es una capa extra de defensa en profundidad. Si se filtra, se pierde esa capa, pero la autenticación y el cifrado del túnel siguen intactos.

```openvpn --genkey secret ta.key``` genera el fichero con la clave y ```chmod 600``` lo protege. Se copia al cliente por un medio seguro (nunca por correo).

### 2.4 Configuración del servidor
Crea /etc/openvpn/server/server.conf:
  <img width="835" height="422" alt="image" src="https://github.com/user-attachments/assets/da3fc75b-c5aa-45c4-bb7c-14e446b14c26" />

Línea |	Qué hace
-------|----------
port 1194 y proto udp	| Escucha en UDP 1194, el puerto estándar de OpenVPN. Se usa UDP (y no TCP) porque un túnel que lleva tráfico TCP dentro de otro TCP duplica retransmisiones y rinde peor
dev tun	| Crea una interfaz virtual de capa 3 (tun0) por la que viajan paquetes IP. La alternativa, tap, lleva tramas Ethernet y sirve para unir redes como si fueran un único segmento. Aquí no hace falta
topology subnet	| Cada cliente recibe una IP dentro de la subred del túnel, con su máscara. Es la forma moderna y la más sencilla de entender
server 10.8.0.0 255.255.255.0 |	Atajo que activa varias cosas: define la red del túnel, la pasarela toma 10.8.0.1 y los clientes reciben las siguientes direcciones. También pone OpenVPN en modo servidor
push "route …" |	Le dice al cliente que la red 10.0.20.0/24 está detrás del túnel. Es una indicación de ruta, no un permiso: quien decide si llega es el filtro de la Parte 3
ca, cert, key	| La CA de confianza, el certificado de la pasarela y su clave privada
dh none	| No usa parámetros Diffie-Hellman clásicos de un fichero. Las claves de sesión se acuerdan con curvas elípticas, que son más rápidas y no necesitan ese fichero
tls-crypt ta.key	|Protege y oculta el canal de control con la clave compartida (apartado 2.3)
remote-cert-tls client	| Solo acepta certificados con clientAuth (apartado 1.3)
crl-verify crl.pem	| Rechaza los certificados que figuran en la lista de revocación
data-ciphers AES-256-GCM:AES-128-GCM |	Algoritmos admitidos para el canal de datos, por orden de preferencia. Son de tipo AEAD: cifran y garantizan la integridad. Cliente y servidor eligen el primero que tengan en común
tls-version-min 1.2	| No acepta versiones de TLS anteriores a la 1.2
user nobody, group nogroup |	OpenVPN renuncia a root una vez arrancado (apartado 2.2)
persist-key, persist-tun |	Mantiene las claves y la interfaz tun0 al reiniciar el túnel. Hace falta porque, sin privilegios, OpenVPN ya no podría volver a abrirlas
keepalive 10 120	| Envía un aviso cada 10 s y, si pasan 120 s sin noticias del otro extremo, lo da por caído y reinicia la conexión
verb 3	| Nivel de detalle del registro. Con 3 se ven los eventos útiles sin ruido

### 2.5 Arrancar y comprobar
- ```sudo systemctl enable --now openvpn-server@server```
- ```systemctl status openvpn-server@server --no-pager```
- ```ip -br a show tun0```
- ```sudo ss -ulpn | grep 1194```
- ```sudo journalctl -u openvpn-server@server -n 20 --no-pager```

Debes ver el servicio activo, una interfaz tun0 con 10.8.0.1 y el puerto UDP 1194 escuchando.

## Entrega 2. Capturas de systemctl status, ip -br a show tun0 y ss -ulpn.

## Parte 3 · Cortafuegos mínimo en la pasarela
Aún no hemos estudiado cortafuegos (es el RA4), pero la VPN sin filtro sería un agujero: un cliente con certificado llegaría a cualquier máquina de la LAN. Aquí aplicamos un filtro sencillo que solo deja pasar lo imprescindible.

Sustituye los nombres de interfaz de las cinco primeras líneas por los tuyos (ip -br a) y guarda el fichero como /etc/nftables.conf:

```#!/usr/sbin/nft -f
flush ruleset

define EXT  = "enp0s8"
define LAN  = "enp0s9"
define MGMT = "enp0s3"
define VPN  = "tun0"
define HMI  = 10.0.20.20

table inet filter {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    iif "lo" accept
    iifname $EXT udp dport 1194 accept
    iifname { $LAN, $MGMT } tcp dport 22 accept
    iifname $VPN icmp type echo-request accept
  }

  chain forward {
    type filter hook forward priority 0; policy drop;
    ct state established,related accept
    iifname $VPN oifname $LAN ip daddr $HMI tcp dport 22 accept
    iifname $VPN oifname $LAN ip daddr $HMI icmp type echo-request accept
  }
}```

Aplícalo con la consola de VirtualBox abierta por si te quedas sin acceso. Para deshacerlo: ``sudo nft flush ruleset```

- ```sudo nft -c -f /etc/nftables.conf```     # solo comprueba la sintaxis
- ```sudo nft -f /etc/nftables.conf```
- ```sudo systemctl enable --now nftables```
- ```sudo nft list ruleset```

Entrega 3. Salida de sudo nft list ruleset.

## Parte 4 · El cliente
### 4.1 Colocar los ficheros
OpenVPN y Easy-RSA ya los instalaste en el apartado 1.4. Prepara la carpeta de trabajo:
- ```mkdir -p ~/vpn-torrent && cd ~/vpn-torrent```
- ```cp ~/easy-rsa/pki/private/tecnico01.key```

Copia aquí también ca.crt y tecnico01.crt (de srv-ca) y ta.key (de dmz-vpn). Protege las claves:
- ```chmod 600 tecnico01.key ta.key```

### 4.2 Configuración del cliente
Crea ~/vpn-torrent/cliente.conf:
- ```client
dev tun
proto udp
remote 203.0.113.10 1194
nobind
persist-key
persist-tun

ca ca.crt
cert tecnico01.crt
key tecnico01.key
tls-crypt ta.key
remote-cert-tls server

data-ciphers AES-256-GCM:AES-128-GCM
verb 3 ```

### 4.3 Conectar
Con los adaptadores de gestión desconectados:
- ```cd ~/vpn-torrent```
- ```sudo openvpn --config cliente.conf```
Debes ver al final Initialization Sequence Completed. Deja esa terminal abierta y abre otra para las pruebas.

## Parte 5 · Comprobar que funciona
En una segunda terminal del cliente:
-```ip -br a show tun0```
- ```ip route```
- ```ping -c 2 10.8.0.1```
- ```ping -c 2 10.0.20.20```
- ```ssh USUARIO@10.0.20.20```












