# Práctica 3 · Autenticación centralizada con RADIUS en la pasarela
## Fase 0: Preparación previa (antes de tocar RADIUS)
Antes de configurar nada, verifica que cumples los requisitos previos:
1. Práctica 2 operativa: El cliente conecta a dmz-vpn y llega por SSH a srv-hmi (10.0.20.20)
2. Certificado de cliente válido: En la Práctica 2 revocaste tecnico01, así que necesitas emitir uno nuevo (por ejemplo, tecnico03) desde srv-ca, copiarlo al cliente y actualizar cert y key en tu cliente.conf. Comprueba que conecta bien antes de seguir.
3. Instantánea (Snapshot): Haz un snapshot de dmz-vpn ahora mismo por si algo falla.
4. Nueva VM (srv-radius): Ubuntu Server mínimo con un adaptador de gestión (para instalar paquetes) y otro en la red interna net-lan. Verifica la hora con date en todas las máquinas.
