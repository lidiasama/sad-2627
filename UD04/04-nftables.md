# Práctica 4 · Cortafuegos con nftables, a mano

## Antes de empezar
Haz un snapshot de dmz-vpn, srv-hmi y cliente.
En dmz-vpn, guarda lo que hay ahora:
- ```sudo cp /etc/nftables.conf ~/nftables.conf.p2```
- ```sudo nft list ruleset > ~/ruleset-p2.nft```
  
  <img width="528" height="55" alt="image" src="https://github.com/user-attachments/assets/e12ace63-79e8-47da-b753-b5e513f8c966" />

En dmz-vpn comprueba que reenvía tráfico: ```sysctl net.ipv4.ip_forward``` debe dar 1.

  <img width="380" height="32" alt="image" src="https://github.com/user-attachments/assets/f82540dc-7eca-4a7b-ad5e-298e8599e9d6" />

En srv-hmi comprueba qué escucha: ```ss -tlnp```. Si no hay nada en el puerto 8080, levanta un servicio de prueba:
- ```python3 -m http.server 8080 --bind 10.0.20.20```
(déjalo en una terminal aparte).

<img width="1085" height="151" alt="image" src="https://github.com/user-attachments/assets/de97ea55-d8c9-49a3-acac-c1b0e8a0325d" />

En cliente, añade la ruta hacia la LAN a través de dmz-vpn (no es permanente):
- ```sudo ip route add 10.0.20.0/24 via 203.0.113.10```
Prueba que, sin cortafuegos propio, el cliente llega:
- ```curl -m 5 http://10.0.20.20:8080/``` debe responder. Si no responde, resuélvelo antes de seguir.
  <img width="695" height="155" alt="image" src="https://github.com/user-attachments/assets/e136b905-98be-4d4a-8a89-0e73f2290eea" />

  
# Parte A · Cortafuegos del propio equipo (cadena input)
Protegemos a dmz-vpn: ¿quién puede hablar con ella?

## A.1 Tabla de reglas (antes de escribir comandos)
Completa la tabla con lo que debe permitirse hacia dmz-vpn. Ya tienes las dos primeras:

n | Origen | Protocologo/puerto | Acción | Motivo
--|--------|---------------------|-------|--------
1	| cualquiera (conexiones ya aceptadas)	| estado established,related	| accept	| Que vuelvan las respuestas
2	| interfaz de gestión enp0s3 |	cualquiera	| accept |	Para no quedarnos sin acceso
3 | ip 203.0.113.50 | SSH tcp/22 | accept | es el ssh de administración
4 | cualquier ip | icmp (echo-request) | accept | para poder hacer ping a esa pasarela
5 | cualquiera | upd dport 1194 | accept | para que siga funcionando VPN
6 | - | policy drop | deny | 

Debe incluir: SSH solo desde el cliente (203.0.113.50), ping (echo-request) y el puerto de OpenVPN (1194/udp) para no romper la Práctica 2. Todo lo demás se descarta (política drop).

## A.2 Escribirlas
Para no quedarte fuera, la política drop se pone al final: primero la cadena con policy accept, luego las reglas, y por último se cambia la política.
- ```sudo nft flush ruleset```
- ```sudo nft add table inet practica```
- ```sudo nft add chain inet practica input '{ type filter hook input priority 0 ; policy accept ; }'```

  <img width="958" height="47" alt="image" src="https://github.com/user-attachments/assets/48690bdb-f75f-4eb3-8ec7-c226da4b4ea2" />

Añade las reglas de tu tabla con sudo nft add rule inet practica input ... Ejemplo de la regla 1:
- ```sudo nft add rule inet practica input ct state established,related accept```
- ```sudo nft add rule inet practica input iifname "enp0s3" accept```
- ```sudo nft add rule inet practica input ip saddr 203.0.113.50 tcp dport 22 accept```
- ```sudo nft add rule inet practica input icmp type echo-request accept```
- ```sudo nft add rule inet practica input udp dport 1194 accept```

  <img width="830" height="147" alt="image" src="https://github.com/user-attachments/assets/a87c235a-48a1-45fe-b03c-0ba142c270d8" />

Escribe el resto tú. Cuando estén todas, pasa la política a drop:
- ```sudo nft add chain inet practica input '{ policy drop ; }'```
- ```sudo nft -a list ruleset```

  <img width="606" height="192" alt="image" src="https://github.com/user-attachments/assets/8e27cdc2-a8b4-487f-820a-eb1e890256c4" />

Pregunta de comprobación: ¿qué habría pasado si hubieras puesto policy drop antes de la regla 2?

## A.3 Comprobar desde cliente
- ```ping -c 2 203.0.113.10```
- ```nmap -Pn -p 22,80,1194 203.0.113.10```
- ```ssh asix@203.0.113.10```
  
  <img width="772" height="500" alt="image" src="https://github.com/user-attachments/assets/5d7815a1-96d6-44fc-993b-2d8aabffa388" />

Rellena:

Prueba | Resultado esperado | Resultado obtenido
-------|--------------------|---------------------
ping | Responde correctamente al ICMP Echo Request (0% packet loss) |	2 packets transmitted, 2 received, 0% packet loss (responde con éxito)
ssh | Puerto 22/tcp abierto (open) y conexión SSH permitida desde 203.0.113.50	| 22/tcp open ssh en nmap e inicio de sesión SSH correcto en dmz-vpn
puerto 80 | puerto 80/tcp filtrado (filtered) por la política drop sin respuesta	| 80/tcp filtered http en nmap (sin respuesta)

Pega la salida de nmap y explica con tus palabras qué significa filtered.
- Filtered es que se han enviado paquetes de sondeo hacia ese puerto, pero ha agotado el tiempo de espera sin recibir ninguna respuesta, ni de aceptación ni de rechazo. Esto ocurre cuando ponemos una política de drop en el cortafuegos, que intercepta y descarta los paquetes en silencio antes de que lleguen al servicio. Al no obtener contestación, nmap no puede saber si hay o no un programa escuchando en ese puerto o si está cerrado, solo deduce que hay un filtro bloqueando el tráfico.

# Parte B · Cortafuegos de paso (cadena forward)
Ahora protegemos a srv-hmi: el tráfico del cliente pasa por dmz-vpn, no va dirigido a ella.
## B.1 Listado de reglas
Se te entrega este listado. Escribe la tabla de reglas equivalente antes de ejecutar nada:
1. Se aceptan las respuestas de conexiones ya aceptadas.
2. cliente puede abrir conexiones a srv-hmi solo al puerto 8080/tcp.
3. cliente puede hacer ping a srv-hmi.
4. Todo lo demás entre EXT y LAN se descarta.
   
n | Origen | Protocologo/puerto | Acción | Motivo
--|--------|---------------------|-------|--------
1	| cualquiera (conexiones ya aceptadas)	| estado established,related	| accept	| Que vuelvan las respuestas
2 | cliente (203.0.113.50) | 8080/tcp (destino srv-hmi:10.0.20.20) | accept | Permitir el acceso web al servidor HMI
3 | cliente (203.0.113.50) | icmp type echo-request (destino 10.0.20.20) | accept | Permitir ping
4 | cualquiera | cualquiera | drop (politica) | descartar todo el tráfico restante

## B.2 Escribirlas
- ```sudo nft add chain inet practica forward '{ type filter hook forward priority 0 ; policy accept ; }'```
- ```sudo nft add rule inet practica forward ct state established,related accept```
- ```sudo nft add rule inet practica forward ip daddr 10.0.20.20 ip saddr 203.0.113.50 tcp dport 8080 accept```
- ```sudo nft add rule inet practica forward ip daddr 10.0.20.20 ip saddr 203.0.113.50 icmp type echo-request accept```
  
  <img width="1022" height="70" alt="image" src="https://github.com/user-attachments/assets/0431f7e9-0b81-4e2a-9477-f5140c428f4c" />

Añade tus reglas (de nuevo la política va al final): 
- ```sudo nft add chain inet practica forward '{ policy drop ; }'```). 

  <img width="665" height="17" alt="image" src="https://github.com/user-attachments/assets/393b69f1-752c-4819-bf5a-d1a37458eb13" />

Después, desde cliente:
- ```curl -m 5 http://10.0.20.20:8080/```
  <img width="752" height="227" alt="image" src="https://github.com/user-attachments/assets/4c2d7282-364f-4f96-aa10-05962fb02523" />

- ```ping -c 2 10.0.20.20```
  <img width="652" height="172" alt="image" src="https://github.com/user-attachments/assets/7576ef4b-f9d7-4073-b5e2-746e7f0c0026" />

- ```nmap -Pn -p 22,8080 10.0.20.20```
  <img width="731" height="213" alt="image" src="https://github.com/user-attachments/assets/ab2f6e26-c6fd-43e8-b390-c1b782149170" />

Todo debe comportarse según el listado. Pega la salida de ```nft -a list chain inet practica forward.```
<img width="807" height="130" alt="image" src="https://github.com/user-attachments/assets/c1f13716-7cfb-489a-848d-38e48ee6f2a3" />

## B.3 Qué pasa si falta la regla de estado
1. En srv-hmi, deja tcpdump escuchando:
- ```sudo tcpdump -ni any tcp port 8080```
  <img width="743" height="120" alt="image" src="https://github.com/user-attachments/assets/d6f12f31-6a90-4d7d-92f9-8b6138edbec3" />

2. En dmz-vpn, borra solo la regla 1 (las respuestas). Para ello necesitas su handle:
- ```sudo nft -a list chain inet practica forward```
- ```sudo nft delete rule inet practica forward handle <número>```
  <img width="555" height="28" alt="image" src="https://github.com/user-attachments/assets/3f70ff54-2a32-4e23-8b93-0d066bf2cca1" />

3. En cliente: ```curl -m 5 http://10.0.20.20:8080/```
Responde: ¿qué ve el cliente? ¿Qué ves en tcpdump? ¿Llega el SYN a srv-hmi? Si. ¿Qué hace srv-hmi y por qué no llega la respuesta? Pega la captura.
  <img width="711" height="48" alt="image" src="https://github.com/user-attachments/assets/e8865735-db68-4dd8-b07a-20288e60234c" />
  <img width="1032" height="570" alt="image" src="https://github.com/user-attachments/assets/f3c4f191-c0b3-4af2-8382-29ef7ef8a6e9" />

4. Vuelve a insertar la regla al principio de la cadena (nft insert rule ...) y comprueba que vuelve a funcionar.
  <img width="842" height="166" alt="image" src="https://github.com/user-attachments/assets/2edead22-4c7d-412a-aad1-8df6a77e13ae" />
  <img width="692" height="125" alt="image" src="https://github.com/user-attachments/assets/849ad814-eca8-4305-8fca-a748fe9cd908" />

## B.4 DROP frente a REJECT
Añade al final de forward una regla de prueba para el puerto 22 de srv-hmi y comprueba desde cliente. Hazlo tres veces, cambiando la acción (drop, reject, reject with tcp reset). Borra la regla anterior entre prueba y prueba.
- ```curl -m 5 http://10.0.20.20:22/```   # tarda... ¿o no?
- ```nmap -Pn -p 22 10.0.20.20```

Mide el tiempo con time.

1. Prueba 1: Acción drop
- ```sudo nft add rule inet practica forward ip daddr 10.0.20.20 tcp dport 22 drop```
  <img width="720" height="330" alt="image" src="https://github.com/user-attachments/assets/c5f5178c-a12b-4dff-b2b3-4fa588043ae3" />

2. Prueba 2: Acción reject
- ```sudo nft add rule inet practica forward ip daddr 10.0.20.20 tcp dport 22 reject```
  <img width="797" height="358" alt="image" src="https://github.com/user-attachments/assets/df086591-3837-4a4e-a024-932efa19b2a2" />


3. Reject with tcp reset
- ```sudo nft add rule inet practica forward ip daddr 10.0.20.20 tcp dport 22 reject with tcp reset```
  <img width="803" height="355" alt="image" src="https://github.com/user-attachments/assets/7860abbf-5121-40f6-8b5f-9e9169bec0d1" />


Acción	| curl: ¿cuánto tarda? ¿qué error?	| nmap: estado del puerto
drop	| Tarda 5005 ms. Error: Connection timed out after 5001 milliseconds | Filtered
reject	|	Tarda 0 ms. Failed to connect to 10.0.20.20 port 22: Connection refused | Closed
reject with tcp reset	| Tarda 0 ms. Failed to connect to 10.0.20.20 port 22: Connection refused | Closed

Responde: ¿cuál de las tres elegirías hacia Internet? ¿Y hacia los usuarios de la LAN? Razónalo.
- Elegiría drop. Al descartar en silencio sin devolver paquetes de error, no revelas si existe un cortafuegos filtrando o si la IP está vacía, ahorras ancho de banda de salida y ralentizas los escaneos automáticos de posibles atacantes al obligarles a esperar timeouts.
- Elegiría reject (o reject with tcp reset). Dentro de una red interna de confianza evita que las aplicaciones de los usuarios se queden bloqueadas esperando timeouts largos cuando intentan acceder a un servicio no permitido o cerrado, facilitando un diagnóstico inmediato.

## B.5 Contadores y registro
Añade al final de forward (antes de que la política descarte) una regla que cuente y registre lo descartado, con límite:
- ```sudo nft add rule inet practica forward limit rate 5/minute log prefix '"FW-DROP-FWD: "' counter```

Haz un nmap -Pn -p 20-30 10.0.20.20 desde cliente y revisa:
- ```sudo journalctl -k | grep FW-DROP```
- ```sudo nft list chain inet practica forward```
<img width="1261" height="340" alt="image" src="https://github.com/user-attachments/assets/de60e63e-96ab-4f32-8b92-25e94fc19280" />

Pega una línea del registro y explica qué es cada campo (IN, OUT, SRC, DST, PROTO, DPT). Indica qué cuenta el counter.
- dic 15 16:36:55 dmz-vpn kernel: FW-DROP-FWD: IN=enp0s8 OUT=enp0s9 MAC=08:00:27:64:82:43:08:00:27:49:27:ed:08:00 SRC=203.0.113.50 DST=10.0.20.20 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=35194 DF PROTO=TCP SPT=54114 DPT=30 WINDOW=64240 RES=0x00 SYN URGP=0
IN=enp0s8 -> es la interfaz de red por la que entró el paquete en dmz-vpn (red externa EXT)
OUT=enp0s9 -> es la interfaz de red hacia la que iba enrutado el paquete para salir (red interna LAN)
SRC=203.0.113.50 -> es la dirección IP de origen que envió el paquete (cliente)
DST= 10.0.20.20 -> es la dirección IP de destino 
PROTO=TCP -> es el protocolo de cada de transporte utilizado (tpc)
DPT=30 -> es el puerto de destino al que intentaba conectarse (30/tcp)
counter -> al consultar la cadena con sudo nft list chain inet practica forward, contabiliza el numero total de paquetes y el volumen acumulado en bytes que han activado esa regla antes de ser descartados por la política drop

Si no aparece nada en el registro, comprueba que el contador sube. Algunos entornos virtualizados no muestran el log del kernel como esperas.

# Parte C · Fichero y persistencia
Todo lo hecho en terminal se pierde al reiniciar. Pásalo a un fichero.
1. Genera un fichero con tus reglas finales en dmz-vpn, ~/practica4.nft, con esta estructura (completa lo que falta con tu tabla A + B):
- ```sudo nano ~/practica4.nft```
```
#!/usr/sbin/nft -f
flush ruleset

table inet practica {
  chain input {
    type filter hook input priority 0; policy drop;
    # tus reglas de la parte A
  }
  chain forward {
    type filter hook forward priority 0; policy drop;
    # tus reglas de la parte B
  }
}
```

<img width="836" height="392" alt="image" src="https://github.com/user-attachments/assets/5280a8e9-3c24-487c-94d6-8d7bdf72ac7a" />

2. Comprueba la sintaxis sin aplicar: sudo nft -c -f ~/practica4.nft
  <img width="462" height="22" alt="image" src="https://github.com/user-attachments/assets/bd5d4a0d-1c08-4511-98fe-965a7cf7dd79" />

3. Introduce un error a propósito (una palabra mal escrita), vuelve a comprobar y pega el mensaje. Corrígelo.
  <img width="965" height="67" alt="image" src="https://github.com/user-attachments/assets/ddd30702-8aa3-4d42-9e17-c4a646bfb9cd" />

4. Cárgalo: sudo nft -f ~/practica4.nft y repite una prueba de la parte A y otra de la B.
- En cliente, repite una prueba de la Parte A y otra de la Parte B:
  - ping -c 2 203.0.113.10
  - ping -c 2 10.0.20.20
    <img width="672" height="357" alt="image" src="https://github.com/user-attachments/assets/3c84b917-2723-453c-be55-4da66d000cac" />
    
5. Responde: ¿qué ventaja tiene cargar el fichero entero frente a ir añadiendo reglas una a una?
Cargar el fichero tiene varias ventajas frente a ir introduciendo reglas manualmente una por una:
- Si hay un error de sintaxis o una referencia inválida, no se aplica ningún cambio parcial. Al añadir reglas sueltas un fallo a mitad de proceso o aplicar policy drop antes de permitir SSH o establised,related puede dejarte bloqueado fuera de la máquina o con el cortafuegos en un estado inconsistente.
- Si el fichero empieza con flush ruleset, limpia las reglas antiguas y carga las nuevas dentro ed la misma operación atómica. Así se evita arrastrar reglas de prueba olvidadas o dejar el equipo momentaneamente desprotegido.
- Puedes comprobar que el archivo es correcto en memoria con sudo nft -c -f [archivo] antes de tocar las reglas activas del sistema
- Como las reglas se evalúan en orden secuencial, al verlas todas juntas facilita detectar errores lógicos, añadir comentarios y evitar reglas dobles.
- Se puede reutilizar como copia de seguridad, reaplicar en otros equipos o configurar para que se cargue de forma automática al arrancar.

# Parte D · Caza de errores
Un compañero ha escrito este fichero para que cliente pueda entrar por SSH a dmz-vpn (22/tcp), hacer ping y abrir la web de srv-hmi (8080/tcp). No funciona. Guárdalo como ~/roto.nft y cárgalo (ajusta los nombres de interfaz):
```
#!/usr/sbin/nft -f
flush ruleset

define EXT     = "enp0s8"
define LAN     = "enp0s9"
define CLIENTE = 203.0.113.50
define HMI     = 10.0.20.20

table inet practica {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    iifname $LAN tcp dport 22 counter accept
    iifname $EXT icmp type echo-request counter accept
  }

  chain forward {
    type filter hook forward priority 0; policy drop;
    ip saddr 203.0.113.0/24 counter drop
    ip saddr $CLIENTE ip daddr $HMI tcp dport 8080 counter accept
  }
}
```
1. Carga el fichero y anota los síntomas desde cliente: ping, ssh/nmap al 22 y web al 8080.
  <img width="743" height="575" alt="image" src="https://github.com/user-attachments/assets/81862b62-2a8b-4071-84e6-dbf83ae1bfa3" />

2. Usa sudo nft list ruleset (con los contadores) y tcpdump en srv-hmi para localizar cada error. Hay más de uno, y alguno solo se ve después de arreglar el anterior.
  <img width="873" height="245" alt="image" src="https://github.com/user-attachments/assets/9630cfd8-7ef3-40b9-b9d1-801271f4e5f7" />

3. Corrige uno por uno, probando tras cada cambio.
4. En tu documento, para cada error: síntoma, cómo lo descubriste (qué comando), causa y arreglo.

Al terminar, restaura el estado de la Práctica 2: sudo nft -f ~/ruleset-p2.nft y comprueba que la VPN vuelve a funcionar.


