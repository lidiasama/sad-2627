# Práctica 3 · Autenticación centralizada con RADIUS en la pasarela
## Fase 0: Preparación previa (antes de tocar RADIUS)
Antes de configurar nada, verifica que cumples los requisitos previos:
1. Práctica 2 operativa: El cliente conecta a dmz-vpn y llega por SSH a srv-hmi (10.0.20.20)
2. Certificado de cliente válido: En la Práctica 2 revocaste tecnico01, así que necesitas emitir uno nuevo (por ejemplo, tecnico03) desde srv-ca, copiarlo al cliente y actualizar cert y key en tu cliente.conf. Comprueba que conecta bien antes de seguir.
3. Instantánea (Snapshot): Haz un snapshot de dmz-vpn ahora mismo por si algo falla.
4. Nueva VM (srv-radius): Ubuntu Server mínimo con un adaptador de gestión (para instalar paquetes) y otro en la red interna net-lan. Verifica la hora con date en todas las máquinas.

### 1. En srv-ca (y Cliente) — Emitir un certificado nuevo (tecnico03)
Como en la Práctica 2 revocaste tecnico01, necesitas un certificado válido para poder trabajar.
- En Cliente: Genera la nueva clave y solicitud (Common Name: tecnico03):
  - ```cd ~/easy-rsa ```
  - ```./easyrsa gen-req tecnico03 nopass```
  - ```scp ~/easy-rsa/pki/reqs/tecnico03.req asix@IP_GESTION_SRV_CA:/tmp/```
- En srv-ca: Importa, firma como cliente y envía el certificado firmado al cliente (luego vuelve a apagar srv-ca con sudo poweroff):
  - ```cd ~/easy-rsa-ca```
  - ```./easyrsa import-req /tmp/tecnico03.req tecnico03```
  - ```./easyrsa sign-req client tecnico03```
  - ```scp pki/issued/tecnico03.crt asix@IP_GESTION_CLIENTE:~/```
  - ```sudo poweroff```
- En Cliente: Copia tecnico03.crt y tecnico03.key a ~/vpn-torrent/ (con chmod 600 a la .key), actualiza las líneas cert y key en ~/vpn-torrent/cliente.conf apuntando a tecnico03 y verifica que conecta como en la Práctica 2:
  - ```cp ~/tecnico03.crt ~/easy-rsa/pki/private/tecnico03.key ~/vpn-torrent/```
  - ```chmod 600 ~/vpn-torrent/tecnico03.key```

- Comprobación: Conecta un momento con sudo openvpn --config ~/vpn-torrent/cliente.conf y verifica que sale Initialization Sequence Completed y llegas por ssh a 10.0.20.20. Luego corta con Ctrl + C.

### 2. En VirtualBox — Instantánea y nueva VM srv-radius
- Instantánea: Haz un snapshot de dmz-vpn antes de modificarla.
- Crear srv-radius: Despliega una VM Ubuntu Server mínimo con Adaptador 1 en Gestión (NAT/Solo anfitrión) y Adaptador 2 en Red interna (net-lan).
- Hora sincronizada: Ejecuta date en dmz-vpn, srv-hmi, srv-ca (si la enciendes) y srv-radius para comprobar que todas marcan la misma fecha y hora.

## Parte 1: Montar y probar srv-radius
### Paso 1.1: Configurar la red en srv-radius
Averigua el nombre de tu tarjeta conectada a net-lan (normalmente enp0s8):
- ip -br a

Asígnale la IP 10.0.20.40/24 (o déjala fija en /etc/netplan/ igual que hiciste en la Práctica 2)
- ```sudo ip addr add 10.0.20.40/24 dev enp0s8```
- ```sudo ip link set enp0s8 up```

Comprobación: Verifica la interfaz y haz ping a la pasarela dmz-vpn
- ```ip -br a```
- ```ping -c 2 10.0.20.1```
  - Qué debes ver: enp0s8 en estado UP con 10.0.20.40/24 y 0% packet loss en el ping hacia 10.0.20.1

### Paso 1.2: Instalar FreeRADIUS y detener el servicio
En srv-radius, instala el servidor y sus utilidades de prueba
- ```sudo apt update```
- ```sudo apt install -y freeradius freeradius-utils```

Detén el servicio en segundo plano porque vamos a arrancarlo a mano en modo depuración:
- ```sudo systemctl stop freeradius```

Comprobación:
- ```systemctl status freeradius --no-pager```

### Paso 1.3: Declarar dmz-vpn y cambiar secreto local
Genera dos secretos aleatorios largos y anótalos fuera de tu repositorio GitHub (uno será para dmz-vpn y otro distinto para localhost)
- ```openssl rand -base64 24```
- ```openssl rand -base64 24```

Edita /etc/freeradius/3.0/clients.conf
- ```sudo nano /etc/freeradius/3.0/clients.conf```
  - Busca el bloque client localhost { ... } y sustituye secret = testing123 por tu segundo secreto aleatorio.
  - Baja hasta el final del archivo y añade el cliente de la pasarela con tu primer secreto aleatorio
    ```
    client dmz-vpn {
      ipaddr = 10.0.20.1
      secret = EL_PRIMER_SECRETO_QUE_HAS_GENERADO
      shortname = dmz-vpn
    }
    ```

Comprobación: Verifica que no hay errores de sintaxis en la configuración de FreeRADIUS:
- ```sudo freeradius -XC | tail -n 5```
  - Qué debes ver: Configuration appears to be OK.
 
### Paso 1.4: Dar de alta los usuarios (tecnico01 y tecnico02)
Abre el fichero de usuarios de FreeRADIUS 3 (no toques el fichero users antiguo)
- ```sudo nano /etc/freeradius/3.0/mods-config/files/authorize```

Añade al principio del archivo (antes de cualquier otra línea) dos usuarios con sus contraseñas:
- ```tecnico01 Cleartext-Password := "ClaveTecnico01!"```
- ```tecnico02 Cleartext-Password := "ClaveTecnico02!"```

### Paso 1.5: Probar FreeRADIUS en local (Entregas 1 y 2)
Abre dos terminales en srv-radius:
En la Terminal 1 (servidor en modo depuración):
- ```sudo freeradius -X```
  - Comprobación: Espera hasta leer al final: Ready to process requests
 
En la Terminal 2 (pruebas con radtest):
  Prueba A (Correcta):
- ```radtest tecnico01 'ClaveTecnico01!' 127.0.0.1 0 SECRETO_DE_LOCALHOST```
  - Comprobación: En Terminal 2 sale Received Access-Accept. En Terminal 1 verás [files] = ok, pap: User authenticated successfully y Sent Access-Accept

  Prueba B (Contraseña mala):
- ``` radtest tecnico01 'ClaveEquivocada' 127.0.0.1 0 SECRETO_DE_LOCALHOST```
  - Comprobación: En Terminal 2 sale Received Access-Reject. En Terminal 1 sale pap: Passwords don't match y Sent Access-Reject
 
  Prueba C (Secreto malo):
- ```radtest tecnico01 'ClaveTecnico01!' 127.0.0.1 0 SecretoFalso```
  - Comprobación: Terminal 2 se queda esperando 3 intentos y muestra No reply from server. Terminal 1 muestra invalid Message-Authenticator! (Shared secret is incorrect.) y descarta la petición en silencio.
 
## Parte 2: Integrar dmz-vpn con RADIUS paso a paso
### Paso 2.1: Instalar el plugin RADIUS para OpenVPN (en dmz-vpn)
Actualiza repositorios e instala el paquete (necesitarás tener el adaptador de gestión conectado temporalmente si aún no lo estaba)
- ```sudo apt update```
- ```sudo apt install -y openvpn-auth-radius```
(Si apt no encuentra el paquete, activa el repositorio universe con sudo add-apt-repository universe && sudo apt update y repite la instalación)

Comprobación: Verifica que el fichero .so del plugin existe en su ruta
- ```ls -l /usr/lib/openvpn/radiusplugin.so```
  - Qué debes ver: El archivo /usr/lib/openvpn/radiusplugin.so listado sin errores
 
### Paso 2.2: Crear y proteger la configuración del plugin (en dmz-vpn)
Crea el fichero /etc/openvpn/server/radiusplugin.cnf:
- ```sudo nano /etc/openvpn/server/radiusplugin.cnf```

Pon en sharedsecret el primer secreto aleatorio que generaste en la Parte 1 para dmz-vpn:
```
NAS-Identifier=dmz-vpn
Service-Type=5
Framed-Protocol=1
NAS-Port-Type=5
NAS-IP-Address=10.0.20.1
OpenVPNConfig=/etc/openvpn/server/server.conf
subnet=255.255.255.0
overwriteccfiles=false
nonfatalaccounting=false
server
{
    acctport=1813
    authport=1812
    name=10.0.20.40
    retry=1
    wait=1
    sharedsecret=EL_SECRETO_DE_DMZ_VPN_QUE_GENERASTE
}
```

Asegura los permisos del fichero (contiene el secreto compartido y solo debe leerlo root)
- ```sudo chown root:root /etc/openvpn/server/radiusplugin.cnf```
- ```sudo chmod 600 /etc/openvpn/server/radiusplugin.cnf```

Comprobación: Verifica permisos y contenido (sin enseñarlo en capturas públicas):
- ```ls -l /etc/openvpn/server/radiusplugin.cnf```

### Paso 2.3: Activar el plugin en server.conf y reiniciar OpenVPN (en dmz-vpn)
Abre la configuración de tu servidor OpenVPN de la Práctica 2 (no borres nada de lo que ya tenías)
- ```sudo nano /etc/openvpn/server/server.conf```

Añade estas dos líneas al final del fichero:
```
plugin /usr/lib/openvpn/radiusplugin.so /etc/openvpn/server/radiusplugin.cnf
verify-client-cert require
```

Reinicia el servicio OpenVPN y consulta los últimos registros:
- ```sudo systemctl restart openvpn-server@server```
- ```sudo journalctl -u openvpn-server@server -n 20 --no-pager```

Comprobación: Revisa la salida del registro:
- Qué debes ver: Una línea con PLUGIN_INIT ... radiusplugin.so y al final Initialization Sequence Completed

### Paso 2.4: Configurar el equipo Cliente para pedir usuario y contraseña
En la máquina Cliente, abre tu archivo de configuración del túnel
- ```nano ~/vpn-torrent/cliente.conf```

Añade estas dos líneas al final del archivo:
```
auth-user-pass
auth-nocache
```
(Recuerda también tener actualizadas las líneas cert y key apuntando a tu certificado válido, por ejemplo tecnico03.crt y tecnico03.key)

Desconecta los adaptadores de gestión en VirtualBox en todas las máquinas (igual que en la Práctica 2) para que el único camino hacia srv-hmi sea el túnel VPN

## Parte 3: Primeras pruebas y captura a 3 bandas (Entrega 3)
Prepara tres terminales visibles a la vez en tu pantalla:
- Ventana 1 (srv-radius): Ejecuta sudo freeradius -X y espera a ver Ready to process requests.
- Ventana 2 (dmz-vpn): Ejecuta sudo journalctl -u openvpn-server@server -f para ver el log en tiempo real.
- Ventana 3 (Cliente): Conecta la VPN:
  - ```cd ~/vpn-torrent```
  - ```sudo openvpn --config cliente.conf```

Cuando el cliente te pida Enter Auth Username: y Enter Auth Password:, introduce tecnico01 y la contraseña que pusiste en /etc/freeradius/3.0/mods-config/files/authorize

**Comprobaciones en las 3 ventanas y acceso al HMI:**
Cliente: Aparece Initialization Sequence Completed. Abre otra pestaña en el cliente y ejecuta:
- ```ip -br a show tun0```
- ```ssh asix@10.0.20.20```
dmz-vpn: Aparece VERIFY OK del certificado y Username/Password authentication succeeded for username 'tecnico01'.
srv-radius: Aparece Received Access-Request desde 10.0.20.1 y Sent Access-Accept

Captura (Entrega 3): Haz una captura donde se vean las tres ventanas a la vez confirmando esa misma conexión (tapa las contraseñas en claro de la salida de freeradius -X antes de subirla a GitHub).

### Paso 3.2: Casos que deben fallar (Entrega 4)
Mantén abiertas tus tres terminales (srv-radius con sudo freeradius -X, dmz-vpn con sudo journalctl -u openvpn-server@server -f y Cliente). Realiza estas 4 pruebas en orden:
1. Prueba 1 — Contraseña mala:
- En Cliente: Ejecuta sudo openvpn --config ~/vpn-torrent/cliente.conf, escribe tecnico01 y pon una contraseña falsa.
- Qué comprobar:
  - Cliente: Recibe AUTH: Received control message: AUTH_FAILED y no levanta tun0.
  - Servidor: En srv-radius sale pap: Passwords don't match y Sent Access-Reject. En dmz-vpn sale Username/Password authentication failed for username 'tecnico01'

2. Prueba 2 — Usuario inexistente:
- En Cliente: Ejecuta sudo openvpn --config ~/vpn-torrent/cliente.conf, escribe un usuario que no exista en authorize (ej. hacker) y cualquier contraseña.
- Qué comprobar:
  - Cliente: AUTH: Received control message: AUTH_FAILED.
  - Servidor: En srv-radius el módulo [files] devuelve noop (no lo encuentra) y envía Sent Access-Reject. En dmz-vpn sale Username/Password authentication failed.

3. Prueba 3 — Sin contraseña (quitar auth-user-pass):
- En Cliente: Edita ~/vpn-torrent/cliente.conf, comenta con # las líneas #auth-user-pass y #auth-nocache, guarda y ejecuta sudo openvpn --config ~/vpn-torrent/cliente.conf.
- Qué comprobar:
  - Cliente: No pide credenciales y acaba fallando por timeout / AUTH_FAILED al no completar el handshake.
  - Servidor (dmz-vpn): Muestra TLS Auth Error: Auth Username/Password was not provided by peer y rechaza la conexión sin llegar a consultar a RADIUS.
- Importante: Vuelve a editar cliente.conf y quita los # de auth-user-pass y auth-nocache antes de seguir.

4. Prueba 4 — RADIUS caído:
- En srv-radius: Detén freeradius -X con Ctrl + C (y verifica con systemctl status freeradius que está parado).
- En Cliente: Ejecuta sudo openvpn --config ~/vpn-torrent/cliente.conf con el certificado válido y las credenciales correctas de tecnico01.
- Qué comprobar:
  - Cliente: Tras unos segundos de espera, recibe AUTH_FAILED (fail-closed: si no hay respuesta de autenticación, deniega el paso).
  - Servidor (dmz-vpn): El plugin intenta contactar con 10.0.20.40:1812, agota los reintentos (retry=1, wait=1), muestra error de respuesta/timeout del servidor RADIUS y deniega la sesión.
- Importante: Al terminar, vuelve a arrancar sudo freeradius -X en srv-radius.

Prueba | Qué cambias | Lo que ves en el cliente | Lo que ves en el servidor
-------|-------------|--------------------------|---------------------------
Contraseña mala	| Usuario correcto (tecnico01), contraseña incorrecta	 |AUTH: Received control message: AUTH_FAILED (no conecta) |	srv-radius: Passwords don't match y Sent Access-Reject. dmz-vpn: authentication failed
Usuario inexistente	| Usuario que no está en authorize |	AUTH: Received control message: AUTH_FAILED |	srv-radius: [files] = noop y Sent Access-Reject. dmz-vpn: authentication failed
Sin contraseña |	Comentar auth-user-pass en cliente.conf	| No pide usuario/clave y la conexión es rechazada (AUTH_FAILED)	| dmz-vpn: Auth Username/Password was not provided by peer (ni consulta a RADIUS).
RADIUS caído | Parar FreeRADIUS en srv-radius y conectar con todo bien	| Se queda esperando unos segundos y devuelve AUTH_FAILED	| dmz-vpn: El plugin agota el tiempo de espera (timeout/sin respuesta de 10.0.20.40) y deniega el acceso.

### Paso 3.3: La sorpresa: ¿quién es quién? (Entrega 5)
En Cliente: Con freeradius -X corriendo en srv-radius, conecta usando tu certificado habitual (tecnico03.crt), pero cuando pida credenciales introduce tecnico02 y su contraseña RADIUS
- ```sudo openvpn --config ~/vpn-torrent/cliente.conf```
Comprobación: La conexión se establece con éxito (Initialization Sequence Completed). Mira el log en dmz-vpn (sudo journalctl -u openvpn-server@server -n 20 --no-pager), espera unos segundos y corta la conexión en el cliente con Ctrl + C

- Qué ocurre y qué nombre aparece en dmz-vpn: La VPN permite el acceso. En el registro de OpenVPN aparecen dos identidades distintas en la misma sesión: el certificado valida como CN=tecnico03 (VERIFY OK), mientras que el plugin RADIUS valida como username 'tecnico02'.

- ¿Fallo o comportamiento esperado?: Es el comportamiento esperado por defecto, porque OpenVPN y radiusplugin validan ambos factores de forma independiente (comprueba que el certificado sea válido y que el par usuario/contraseña exista en RADIUS, pero no cruza que ambos nombres coincidan).

- ¿Qué problema de seguridad crea?: Rompe la trazabilidad y no repudio (suplantación interna): si un técnico roba o toma prestado el certificado de un compañero y usa sus propias credenciales (o viceversa), los registros quedan divididos entre dos personas distintas y no se puede atribuir con certeza quién realizó cada acción.

## Parte 4: Accounting: el registro de quién entró y cuándo (Entrega 6)
### Paso 4.1: Consultar los registros de contabilidad en srv-radius
En srv-radius: Lista los archivos generados por el módulo radacct para la pasarela 10.0.20.1:
- ```sudo ls -l /var/log/freeradius/radacct/10.0.20.1/```

Muestra el contenido del fichero de hoy (sustituye AAAAMMDD por la fecha actual, ej. detail-20261204):
- ```sudo cat /var/log/freeradius/radacct/10.0.20.1/detail-AAAAMMDD```

Comprobación y qué extraer:
- Busca un bloque completo con Acct-Status-Type = Start y su correspondiente Acct-Status-Type = Stop de la sesión de tecnico01 y de la prueba 3.3 (tecnico02).
- Fíjate en los campos: User-Name, Framed-IP-Address (la IP del túnel, ej. 10.8.0.2), Calling-Station-Id (IP pública del cliente 203.0.113.50), Acct-Session-Time (duración en segundos) y la fecha/hora de inicio y fin.

Qué poner en tu Markdown (Entrega 6):
Pega el extracto de texto con un Start y un Stop (revisando que no haya ningún dato sensible).

En un análisis forense (fases de recopilación de evidencias y análisis/investigación), los registros de Accounting centralizados permiten reconstruir una línea temporal exacta de quién inició sesión, desde qué IP externa, qué IP interna de túnel recibió y cuánto tiempo estuvo conectado, correlacionando eventos sin depender de los logs locales de cada pasarela (que podrían ser borrados si un atacante compromete el equipo perimetral)

## Parte 5: La última prueba: certificado revocado (Entrega 7)
### Paso 5.1: Revocar el certificado en srv-ca
Enciende srv-ca en VirtualBox (y conecta temporalmente el adaptador de gestión si vas a pasar el archivo por scp).
En srv-ca: Revoca el certificado activo (tecnico03) y regenera la lista de revocación:
- ```cd ~/easy-rsa-ca```
- ```./easyrsa revoke tecnico03```
- ```./easyrsa gen-crl```

Comprobación en srv-ca:
- ```cat pki/index.txt```
  - Qué debes ver: La línea de tecnico03 ahora empieza por R (Revoked) junto a la fecha de revocación.

### Paso 5.2: Actualizar crl.pem en dmz-vpn y apagar srv-ca
Copia el nuevo pki/crl.pem hacia /etc/openvpn/server/crl.pem en dmz-vpn (por scp o copiando/pegando su contenido con sudo nano /etc/openvpn/server/crl.pem como hiciste en la Práctica 2) y apaga srv-ca (sudo poweroff).

En dmz-vpn: Asegura permisos y reinicia OpenVPN:
- ```sudo chmod 644 /etc/openvpn/server/crl.pem```
- ```sudo systemctl restart openvpn-server@server```

### Paso 5.3: Intentar conectar con credenciales RADIUS válidas pero certificado revocado
En Cliente: Intenta conectar poniendo el usuario y contraseña de tecnico01 correctos:
- ```sudo openvpn --config ~/vpn-torrent/cliente.conf```

Comprobación y captura (Entrega 7):
En Cliente: Te pide usuario y contraseña, pero tras enviarlos la conexión falla y nunca llega a Initialization Sequence Completed.

En dmz-vpn: Ejecuta:
- ```sudo journalctl -u openvpn-server@server -n 25 --no-pager | grep -i revoked```
  - Qué debes ver: VERIFY ERROR: depth=0, error=certificate revoked: CN=tecnico03. Esto demuestra que el doble factor funciona en modo AND (verify-client-cert require): aunque las credenciales RADIUS sean correctas, si el certificado está revocado el acceso se bloquea.




































 
















