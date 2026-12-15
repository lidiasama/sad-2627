# Práctica 4 · Cortafuegos con nftables, a mano

## Antes de empezar
Haz un snapshot de dmz-vpn, srv-hmi y cliente.
En dmz-vpn, guarda lo que hay ahora:
- sudo cp /etc/nftables.conf ~/nftables.conf.p2
- sudo nft list ruleset > ~/ruleset-p2.nft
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

Añade las reglas de tu tabla con sudo nft add rule inet practica input ... Ejemplo de la regla 1:
- ```sudo nft add rule inet practica input ct state established,related accept```
- ```sudo nft add rule inet practica input iifname "enp0s3" accept```
- ```sudo nft add rule inet practica input ip saddr 203.0.113.50 tcp dport 22 accept```
- ```sudo nft add rule inet practica input icmp type echo-request accept```
- ```sudo nft add rule inet practica input udp dport 1194 accept```

Escribe el resto tú. Cuando estén todas, pasa la política a drop:
- ```sudo nft add chain inet practica input '{ policy drop ; }'```
- ```sudo nft -a list ruleset```

Pregunta de comprobación: ¿qué habría pasado si hubieras puesto policy drop antes de la regla 2?

## A.3 Comprobar desde cliente
- ```ping -c 2 203.0.113.10```
- ```nmap -Pn -p 22,80,1194 203.0.113.10```
- ```ssh <usuario>@203.0.113.10```

Rellena:

Prueba | Resultado esperado | Resultado obtenido
-------|--------------------|---------------------
ping |
ssh |
puerto 80 |

Pega la salida de nmap y explica con tus palabras qué significa filtered.

# Parte B · Cortafuegos de paso (cadena forward)
Ahora protegemos a srv-hmi: el tráfico del cliente pasa por dmz-vpn, no va dirigido a ella.
## B.1 Listado de reglas
Se te entrega este listado. Escribe la tabla de reglas equivalente antes de ejecutar nada:
1. Se aceptan las respuestas de conexiones ya aceptadas.
2. cliente puede abrir conexiones a srv-hmi solo al puerto 8080/tcp.
3. cliente puede hacer ping a srv-hmi.
4. Todo lo demás entre EXT y LAN se descarta.

## B.2 Escribirlas
- ```sudo nft add chain inet practica forward '{ type filter hook forward priority 0 ; policy accept ; }'```

Añade tus reglas (de nuevo la política va al final: sudo nft add chain inet practica forward '{ policy drop ; }'). Después, desde cliente:
- ```curl -m 5 http://10.0.20.20:8080/```
- ```ping -c 2 10.0.20.20```
- ```nmap -Pn -p 22,8080 10.0.20.20```

Todo debe comportarse según el listado. Pega la salida de ```nft -a list chain inet practica forward.```

## B.3 Qué pasa si falta la regla de estado
1. En srv-hmi, deja tcpdump escuchando:
- ```sudo tcpdump -ni any tcp port 8080```

2. En dmz-vpn, borra solo la regla 1 (las respuestas). Para ello necesitas su handle:
- ```sudo nft -a list chain inet practica forward```
- ```sudo nft delete rule inet practica forward handle <número>```

3. En cliente: ```curl -m 5 http://10.0.20.20:8080/```
Responde: ¿qué ve el cliente? ¿Qué ves en tcpdump? ¿Llega el SYN a srv-hmi? ¿Qué hace srv-hmi y por qué no llega la respuesta? Pega la captura.

4. Vuelve a insertar la regla al principio de la cadena (nft insert rule ...) y comprueba que vuelve a funcionar.

## B.4 DROP frente a REJECT
Añade al final de forward una regla de prueba para el puerto 22 de srv-hmi y comprueba desde cliente. Hazlo tres veces, cambiando la acción (drop, reject, reject with tcp reset). Borra la regla anterior entre prueba y prueba.
- ```curl -m 5 http://10.0.20.20:22/```   # tarda... ¿o no?
- ```nmap -Pn -p 22 10.0.20.20```

Mide el tiempo con time.

Acción	| curl: ¿cuánto tarda? ¿qué error?	| nmap: estado del puerto
drop	| 
reject	|	
reject with tcp reset	| 

Responde: ¿cuál de las tres elegirías hacia Internet? ¿Y hacia los usuarios de la LAN? Razónalo.

## B.5 Contadores y registro
Añade al final de forward (antes de que la política descarte) una regla que cuente y registre lo descartado, con límite:
- ```sudo nft add rule inet practica forward limit rate 5/minute log prefix '"FW-DROP-FWD: "' counter```

Haz un nmap -Pn -p 20-30 10.0.20.20 desde cliente y revisa:
- ```sudo journalctl -k | grep FW-DROP```
- ```sudo nft list chain inet practica forward```

Pega una línea del registro y explica qué es cada campo (IN, OUT, SRC, DST, PROTO, DPT). Indica qué cuenta el counter.

Si no aparece nada en el registro, comprueba que el contador sube. Algunos entornos virtualizados no muestran el log del kernel como esperas.

# Parte C · Fichero y persistencia
Todo lo hecho en terminal se pierde al reiniciar. Pásalo a un fichero.
1. Genera un fichero con tus reglas finales en dmz-vpn, ~/practica4.nft, con esta estructura (completa lo que falta con tu tabla A + B):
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

2. Comprueba la sintaxis sin aplicar: sudo nft -c -f ~/practica4.nft
3. Introduce un error a propósito (una palabra mal escrita), vuelve a comprobar y pega el mensaje. Corrígelo.
4. Cárgalo: sudo nft -f ~/practica4.nft y repite una prueba de la parte A y otra de la B.
5. Responde: ¿qué ventaja tiene cargar el fichero entero frente a ir añadiendo reglas una a una?

# Parte D · Caza de errores






