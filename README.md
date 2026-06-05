# Ataque-CDP-DoS

<img width="654" height="276" alt="image" src="https://github.com/user-attachments/assets/edfcc30b-66cc-4465-95dc-13ea7e5fda80" />


**LABORATORIO DE SEGURIDAD DE REDES**

**CDP DoS**

_Documentación Técnica Profesional_

**Estudiante:**

**Heldry Terrero**

Matrícula: 2025-0719

Materia: Seguridad de Redes

Fecha: Junio 2026

  
  

# Aviso de Uso Responsable

|   |
|---|
|**⚠  AVISO IMPORTANTE — LEA ANTES DE UTILIZAR ESTE MATERIAL**<br><br>Este proyecto fue desarrollado únicamente con fines educativos, académicos<br><br>y de laboratorio controlado, en el marco de la asignatura Seguridad de Redes.<br><br>Los scripts, comandos y técnicas incluidos en este repositorio deben ejecutarse<br><br>SOLAMENTE en entornos propios o autorizados, tales como:<br><br>   • Simuladores: PNetLab, GNS3, EVE-NG<br><br>   • Laboratorios internos de práctica académica<br><br>   • Redes virtuales de prueba bajo supervisión docente<br><br>QUEDA ESTRICTAMENTE PROHIBIDO:<br><br>   • Utilizar este material en redes públicas, corporativas o de terceros<br><br>     sin autorización explícita y por escrito.<br><br>   • Interceptar, alterar o interrumpir comunicaciones ajenas.<br><br>   • Aplicar estas técnicas con fines maliciosos o fraudulentos.<br><br>El uso indebido de estas herramientas puede constituir un delito tipificado<br><br>en las leyes de ciberseguridad y delitos informáticos vigentes.<br><br>El autor de este material no se hace responsable del uso indebido del mismo.|

# Documentación Técnica — Ataque DoS mediante CDP

|**Campo**|**Valor**|
|---|---|
|Estudiante|Heldry Terrero|
|Matrícula|2025-0719|
|Materia|Seguridad de Redes|
|Script|cdp_dos.py|
|Fecha|Junio 2026|
|Plataforma|PNetLab — Kali Linux|

# 1. Objetivo del Laboratorio

Demostrar cómo el protocolo CDP de Cisco puede ser explotado para provocar una denegación de servicio en switches y routers mediante la inundación de la tabla de vecinos CDP con entradas falsas.

# 2. Objetivo del Script

Generar y enviar masivamente paquetes CDP falsos con Device IDs, MACs e IPs aleatorias hacia el switch objetivo, con el fin de agotar la memoria destinada a la tabla de vecinos CDP y causar inestabilidad o denegación de servicio.

# 3. Requisitos

## 3.1 Software

•        Python 3.7 o superior

•        Scapy 2.4.3: sudo apt install python3-scapy

•        Kali Linux con interfaz eth1 conectada al switch

•        Privilegios de root (sudo)

## 3.2 Red

•        Atacante: 20.25.7.100/24 en eth1

•        Víctima: 20.25.7.10/24

•        Gateway/Router: 20.25.7.1/24

•        Red: 20.25.7.0/24

# 4. Parámetros del Script

|**Parámetro**|**Descripción**|**Default**|
|---|---|---|
|-i / --iface|Interfaz de red a utilizar|Requerido|
|-c / --count|Número de paquetes a enviar (0=infinito)|0|
|-d / --delay|Delay entre paquetes en segundos|0.001|
|-v / --verbose|Mostrar detalle de cada paquete|False|

# 5. Cómo se Ejecutó el Script

**Comando utilizado durante la demostración:**

sudo python3 cdp_dos.py -i eth1

sudo python3 cdp_dos.py -i eth1 -c 500 -v

|   |
|---|
|**Resultado esperado en pantalla**<br><br>[*] Interfaz : eth1<br><br>[*] Paquetes : Infinito<br><br>[*] Iniciando ataque CDP DoS...<br><br>[+] Paquetes CDP enviados: 100<br><br>[+] Paquetes CDP enviados: 200  ...|

# 6. Funcionamiento del Ataque

El script construye paquetes CDP versión 1 manualmente, generando para cada paquete una MAC de origen aleatoria, un Device ID aleatorio, una dirección IP aleatoria y un Port ID aleatorio. Los paquetes se envían a la dirección multicast CDP 01:00:0c:cc:cc:cc con el OUI de Cisco. El switch procesa cada paquete como un nuevo vecino y lo agrega a su tabla CDP, hasta agotar la memoria disponible.

•        Paso 1: Se genera una MAC de origen aleatoria (unicast, localmente administrada).

•        Paso 2: Se construye el payload CDP con TLVs: DeviceID, Addresses, PortID, Capabilities, Platform, SoftwareVersion.

•        Paso 3: Se calcula el checksum correcto del payload CDP.

•        Paso 4: Se encapsula en: Ethernet → LLC (DSAP/SSAP 0xAA) → SNAP (OUI 0x00000C, code 0x2000) → CDP.

•        Paso 5: Se envía a la MAC multicast 01:00:0c:cc:cc:cc.

•        Paso 6: El proceso se repite hasta alcanzar el límite o hasta Ctrl+C.

# 7. Verificación del Ataque

**Para confirmar que el ataque fue exitoso, se ejecutaron los siguientes comandos:**

Switch# show cdp neighbors

Switch# show cdp neighbors detail

Switch# show cdp traffic

|   |
|---|
|**¿Qué se debe observar?**<br><br>La tabla 'show cdp neighbors' se llena con cientos de vecinos falsos (Cisco-XXXX).<br><br>Cada vecino tiene una MAC diferente y una interfaz diferente.<br><br>El switch puede mostrar mensajes de memoria insuficiente.|

# 8. Contramedidas

La principal contramedida es deshabilitar CDP en los puertos de usuario donde no sea necesario. CDP solo debe estar habilitado en enlaces entre dispositivos de infraestructura (trunk links).

Switch(config)# no cdp run                    ! Deshabilitar CDP globalmente

Switch(config-if)# no cdp enable              ! O solo en puertos de usuario

Switch(config)# cdp holdtime 180              ! Reducir tiempo de retención

# 9. Conclusión

El ataque CDP DoS demuestra que protocolos de descubrimiento como CDP, aunque útiles para la gestión de red, representan un vector de ataque cuando están habilitados en puertos de acceso de usuario. La contramedida más efectiva es aplicar el principio de mínimo privilegio: habilitar CDP únicamente en los puertos donde sea estrictamente necesario.  
  
Link de GitHub: https://github.com/HeldryRoot/Ataque-CDP-DoS.git

Link del Video de Youtube: https://youtu.be/RBQNHjv7xjU?si=RMQmzrreTgkU5tIr

**Heldry Terrero — Matrícula 2025-0719 — Seguridad de Redes — Junio 2026**
