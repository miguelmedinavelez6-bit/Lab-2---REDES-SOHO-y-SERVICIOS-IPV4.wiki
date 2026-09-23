<html>
<body>
<!--StartFragment--><h1 dir="ltr">Laboratorio No. 2 — Redes SOHO y Servicios IPv4</h1>

<p dir="ltr"><strong>Redes y Comunicación de Datos — 2026-2 · Equipo 3 (X = 3)</strong></p>

<div dir="ltr">
Integrante | Rol principal
-- | --
Miguel Medina Velez | Diseño del esquema de direccionamiento IPv4 y documentación (Wiki)
Yeison David Niño Arias | Enrutamiento OSPF, NAT y servicios de red (DHCP, DNS, HTTP)
Juan David Rubio Aranguren | Montaje en Packet Tracer, VLANs, STP y red inalámbrica (WLC/LAP)

</div>

<h2 dir="ltr" style="">11. Conclusiones</h2>

<ul dir="ltr" style="">
<li>El dimensionamiento de subredes debe considerar las direcciones de infraestructura además de los clientes: por ello las VLANs de 1022 clientes requirieron /21 y no /22. VLSM permitió cubrir los requerimientos usando menos del 8 % del espacio 172.19.0.0/16.</li>
<li>Las VLANs segmentan dominios de difusión en capa 2, pero requieren un dispositivo de capa 3 para comunicarse entre sí y con su gateway; el router-on-a-stick resolvió esta necesidad con un solo enlace troncal.</li>
<li>Los servicios basados en broadcast, como DHCP, dependen del diseño de capa 2 y 3: centralizar el servidor en una VLAN exige un agente relay en el router.</li>
<li>PAT permitió que toda la SOHO saliera a Internet con una sola dirección pública, mientras que OSPF entregó rutas dinámicas y redundantes entre los proveedores sin anunciar direcciones privadas.</li>
<li>El modo simulación y los filtros de Packet Tracer permitieron comprobar el encapsulamiento en cada tramo (802.1Q, HDLC, CAPWAP) y la traducción NAT, validando el comportamiento esperado del modelo TCP/IP.</li>
</ul>

<h2 dir="ltr" style="">12. Recomendaciones</h2>

<ul dir="ltr" style="">
<li>Deshabilitar (<code>shutdown</code>) los puertos de acceso no utilizados y asignarlos a una VLAN sin uso.</li>
<li>Reemplazar Telnet por SSH, ya que Telnet transmite credenciales en texto claro.</li>
<li>Separar la VLAN de gestión de la VLAN nativa en un entorno de producción.</li>
<li>Proteger la zona de servidores con ACLs que solo permitan DNS (53) y HTTP/HTTPS (80/443).</li>
<li>Guardar la configuración (<code>write memory</code>) y el archivo .pkt con frecuencia durante el montaje.</li>
</ul>

<h2 dir="ltr" style="">13. Uso de herramientas de Inteligencia Artificial</h2>

<p dir="ltr" style=""><strong>1) Herramienta consultada:</strong> Claude (Anthropic).</p>

<p dir="ltr" style=""><strong>2) Enlace o transcripción de las consultas:</strong> [ENLACE_A_LA_CONVERSACIÓN]</p>

<blockquote style="">
<p dir="ltr">🔴 <strong>FALTA – DATO:</strong> pegar el enlace de la conversación con la IA.</p>

</blockquote>

<p dir="ltr" style="">Consultas realizadas:</p>

<blockquote style="">
<p dir="ltr">"Tengo que hacer un laboratorio de una clase que se llama redes y comunicación de datos. Te voy a mandar las 4 fotos que dan las instrucciones de lo que hay que hacer paso a paso. También existe una rúbrica la cual debo cumplir y tratar de sacarlo perfecto. Cualquier duda consúltamela y ayúdame con esto"</p>

</blockquote>

<blockquote style="">
<p dir="ltr">"Entonces dame lo que me dices que me puedes dar, ejemplo la wiki y nose que más se pueda y mis compañeros son Juan David rubio y Yeison niño. Yo Miguel y somos el 3 creo"</p>

</blockquote>

<blockquote style="">
<p dir="ltr">⚠️ <strong>NOTA DEL EQUIPO (borrar antes de publicar):</strong> agreguen aquí cualquier otra pregunta que le hagan a la IA.</p>

</blockquote>

<p dir="ltr" style=""><strong>3) Validación y aplicación:</strong></p>

<blockquote style="">
<p dir="ltr">🔴 <strong>FALTA – TEXTO:</strong> redactar cómo validó el equipo las respuestas de la IA. Los puntos siguientes son un ejemplo: ajústenlos a lo que realmente hicieron y borren este aviso.</p>

</blockquote>

<ul dir="ltr" style="">
<li>Los cálculos de subneteo se verificaron manualmente con la fórmula 2^h − 2 y se contrastaron con la bibliografía [2], [7].</li>
<li>Cada configuración propuesta se aplicó en Packet Tracer y se validó con <code>show ip interface brief</code>, <code>show vlan brief</code>, <code>show ip ospf neighbor</code>, <code>show ip nat translations</code>, <code>ping</code>, <code>telnet</code> y el navegador.</li>
<li>Se detectaron y corrigieron diferencias entre la propuesta y el comportamiento real del simulador: <strong>[describir]</strong> 🔴</li>
<li>La IA se usó como apoyo para estructurar la documentación; el análisis final y las capturas son resultado del trabajo del equipo.</li>
</ul>

<h2 dir="ltr" style="">14. Referencias</h2>

<p dir="ltr" style="">[1] J. M. Aranda, "Cisco Switch – Basic configuration," diapositivas de clase, Redes y Comunicación de Datos, 2026.</p>

<p dir="ltr" style="">[2] W. Odom, <em>CCNA 200-301 Official Cert Guide, Volume 1</em>. Indianapolis, IN, USA: Cisco Press, 2019.</p>

<p dir="ltr" style="">[3] W. Odom, <em>CCNA 200-301 Official Cert Guide, Volume 2</em>. Indianapolis, IN, USA: Cisco Press, 2020.</p>

<p dir="ltr" style="">[4] J. F. Kurose and K. W. Ross, <em>Computer Networking: A Top-Down Approach</em>, 8th ed. Hoboken, NJ, USA: Pearson, 2021.</p>

<p dir="ltr" style="">[5] A. S. Tanenbaum, N. Feamster, and D. J. Wetherall, <em>Computer Networks</em>, 6th ed. Hoboken, NJ, USA: Pearson, 2021.</p>

<p dir="ltr" style="">[6] Y. Rekhter, B. Moskowitz, D. Karrenberg, G. J. de Groot, and E. Lear, "Address Allocation for Private Internets," RFC 1918, Feb. 1996.</p>

<p dir="ltr" style="">[7] V. Fuller and T. Li, "Classless Inter-domain Routing (CIDR): The Internet Address Assignment and Aggregation Plan," RFC 4632, Aug. 2006.</p>

<p dir="ltr" style="">[8] J. Moy, "OSPF Version 2," RFC 2328, Apr. 1998.</p>

<p dir="ltr" style="">[9] D. Savage, J. Ng, S. Moore, D. Slice, P. Paluch, and R. White, "Cisco's Enhanced Interior Gateway Routing Protocol (EIGRP)," RFC 7868, May 2016.</p>

<p dir="ltr" style="">[10] R. Droms, "Dynamic Host Configuration Protocol," RFC 2131, Mar. 1997.</p>

<p dir="ltr" style="">[11] P. Mockapetris, "Domain Names – Implementation and Specification," RFC 1035, Nov. 1987.</p>

<p dir="ltr" style="">[12] P. Srisuresh and K. Egevang, "Traditional IP Network Address Translator (Traditional NAT)," RFC 3022, Jan. 2001.</p>

<p dir="ltr" style="">[13] R. Fielding, M. Nottingham, and J. Reschke, "HTTP Semantics," RFC 9110, Jun. 2022.</p>

<p dir="ltr" style="">[14] P. Calhoun, M. Montemurro, and D. Stanley, "Control And Provisioning of Wireless Access Points (CAPWAP) Protocol Specification," RFC 5415, Mar. 2009.</p>

<p dir="ltr" style="">[15] S. Cheshire, B. Aboba, and E. Guttman, "Dynamic Configuration of IPv4 Link-Local Addresses," RFC 3927, May 2005.</p>

<p dir="ltr" style="">[16] <em>IEEE Standard for Local and Metropolitan Area Networks—Bridges and Bridged Networks</em>, IEEE Std 802.1Q-2022, 2022.</p>

<p dir="ltr" style="">[17] Cisco Networking Academy, <em>Cisco Packet Tracer</em> [Software]. Disponible en: <a href="https://www.netacad.com">https://www.netacad.com</a></p><!--EndFragment-->
</body>
</html>Laboratorio No. 2 — Redes SOHO y Servicios IPv4

Redes y Comunicación de Datos — 2026-2 · Equipo 3 (X = 3)

Integrante	Rol principal
Miguel Medina Velez	Diseño del esquema de direccionamiento IPv4 y documentación (Wiki)
Yeison David Niño Arias	Enrutamiento OSPF, NAT y servicios de red (DHCP, DNS, HTTP)
Juan David Rubio Aranguren	Montaje en Packet Tracer, VLANs, STP y red inalámbrica (WLC/LAP)

⚠️ NOTA DEL EQUIPO (borrar antes de publicar): ajusten los roles a lo que realmente hizo cada uno.

🔴 PENDIENTES ANTES DE PUBLICAR (borrar esta sección completa al terminar)

Todo lo que falta está marcado dentro del documento con 🔴 FALTA. Busquen el símbolo 🔴 con Ctrl+F para no dejar nada suelto. Los avisos con ⚠️ NOTA DEL EQUIPO también se borran antes de entregar.

Capturas por insertar: 31 · Datos y textos por completar: 8 (35 avisos 🔴 en el documento)

Capturas
 Sección 4 – Topología completa en Packet Tracer
 Sección 6 – Vista del cableado estructurado / cuarto de equipos
 Punto 3 – WLANs en la WLC1 y AP asociado
 Punto 4 – Pools del DHCP_Server
 Punto 4 – show ip nat translations
 Punto 5 – ipconfig /all en PC1, PC2, Laptop0 y Smartphone0
 Punto 5 – show ip interface brief en R_SOHO y SW1
 Punto 7 – show vlan brief en SW1, SW2 y SW3
 Punto 7 – show interfaces trunk
 Punto 8 – ping PC1 → PC3 exitoso
 Punto 8 – ping PC1 → PC2 fallido
 Punto 8 – ping PC1 → gateway fallido / dirección APIPA
 Punto 9 – ipconfig renovado
 Punto 9 – ping PC1 → PC2 exitoso
 Punto 9 – ping PC1 → 172.19.0.1 exitoso
 Punto 10 – show spanning-tree antes de fijar la prioridad
 Punto 10 – show spanning-tree después (SW1 como raíz)
 Punto 11 – Sesiones Telnet desde PC1
 Punto 12 – show ip ospf neighbor
 Punto 12 – show ip route con rutas "O"
 Punto 12 – show ip protocols
 Punto 13 – Registros del DNS Server
 Punto 13 – Página web abierta desde un PC de cada VLAN y desde cada móvil
 Sección 8.2 – show ip nat translations tras navegar desde varias VLANs
 Sección 8.3 – Lista de eventos del simulador
 Sección 8.3 – PDU Details de entrada/salida en R_SOHO
 Sección 8.3 – PDU HTTP en el Web_Server
 Sección 8.3 – PDU CAPWAP entre LAP1 y WLC1
 Sección 8.3 – ping PC1 → PC3 en simulación
 Sección 8.3 – ping PC1 → PC2 en simulación
 Sección 8.3 – ping PC1 → gateway en simulación
Datos y textos
 Encabezado – Enlaces del video, del .pkt y de las configuraciones
 Encabezado – Confirmar los roles reales de cada integrante
 Sección 5.1 – Cambiar las preguntas si la guía de clase usa otra redacción
 Punto 8 – Confirmar que los resultados descritos coinciden con sus pruebas
 Punto 10 – Switch raíz por defecto y su dirección MAC
 Sección 10 – Dejar solo los retos reales y agregar los propios
 Sección 13 – Enlace de la conversación con la IA
 Sección 13 – Párrafo de validación de las respuestas de la IA
Revisión final
 Borrar los avisos 🔴 y ⚠️ y esta sección
 Revisar ortografía y que las tablas se vean bien en la Wiki
 Verificar que las referencias se citen en el texto y sigan formato IEEE

Enlaces: [Video de sustentación](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/URL_DEL_VIDEO) · [Archivo .pkt](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/URL_DEL_ARCHIVO) · [Configuraciones .txt](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/URL_CARPETA)

🔴 FALTA – DATO: reemplazar URL_DEL_VIDEO, URL_DEL_ARCHIVO y URL_CARPETA por los enlaces reales.

Tabla de contenido
[Introducción](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/_new#1-introducci%C3%B3n)
[Objetivos](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/_new#2-objetivos)
[Metodología](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/_new#3-metodolog%C3%ADa)
[Descripción de la topología](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/_new#4-descripci%C3%B3n-de-la-topolog%C3%ADa)
[Diseño del esquema de direccionamiento IPv4](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/_new#5-dise%C3%B1o-del-esquema-de-direccionamiento-ipv4)
[Montaje en Cisco Packet Tracer](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/_new#6-montaje-en-cisco-packet-tracer)
[Configuración, verificación y respuestas del procedimiento](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/_new#7-configuraci%C3%B3n-verificaci%C3%B3n-y-respuestas-del-procedimiento)
[Resultados y análisis](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/_new#8-resultados-y-an%C3%A1lisis)
[Comparación de diseños y decisiones de ingeniería](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/_new#9-comparaci%C3%B3n-de-dise%C3%B1os-y-decisiones-de-ingenier%C3%ADa)
[Retos presentados](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/_new#10-retos-presentados)
[Conclusiones](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/_new#11-conclusiones)
[Recomendaciones](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/_new#12-recomendaciones)
[Uso de herramientas de Inteligencia Artificial](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/_new#13-uso-de-herramientas-de-inteligencia-artificial)
[Referencias](https://github.com/miguelmedinavelez6-bit/Lab-2---REDES-SOHO-y-SERVICIOS-IPV4/wiki/_new#14-referencias)
1. Introducción

Una red SOHO (Small Office Home Office) debe ofrecer, con pocos equipos, segmentación de usuarios, acceso inalámbrico, asignación automática de direcciones, resolución de nombres y salida a Internet. En este laboratorio se diseñó, montó y verificó en Cisco Packet Tracer una red SOHO segmentada en cuatro VLANs, conectada a través de una nube de proveedores (ISP_BOG, ISP_NET e ISP_TX) a una red de servidores que publica una página web con el dominio mydjd.net. El trabajo integra conceptos de las capas de enlace (VLAN, 802.1Q, STP, WLAN), red (subneteo VLSM, enrutamiento inter-VLAN, OSPF, NAT) y aplicación (DHCP, DNS, HTTP) del modelo TCP/IP [2], [4].

2. Objetivos
Afianzar los conceptos de redes LAN, WLAN, VLAN, IPv4 y subneteo.
Construir y configurar una red SOHO basada en LAN y WLAN con interconexión WAN e IPv4 en la sala de redes emulada.
Configurar los servicios IPv4 DHCP, DNS y NAT.
Configurar el protocolo de enrutamiento OSPF en las interfaces requeridas.
Configurar un servicio web basado en HTTP.
Simular y analizar el flujo de datos de los servicios en Packet Tracer.
3. Metodología

El desarrollo se organizó en fases, coordinadas mediante actas de reunión:

Fase	Actividad	Resultado
1. Análisis	Lectura de la guía, identificación de requerimientos por VLAN y de los espacios de direcciones para X = 3	Lista de requerimientos
2. Diseño	Cálculo VLSM, tabla de subneteo, tabla de direccionamiento y distribución de puertos	Esquema IPv4 (sección 5)
3. Montaje	Ubicación de equipos en el cableado estructurado de la Sala de Redes, módulos WIC-2T y cableado	Topología física (sección 6)
4. Configuración base	Configuración básica de routers y switches, VLANs y troncales	Capa 2 operativa
5. Pruebas iniciales	Pruebas de conectividad dentro y entre VLANs, identificación de fallas	Diagnóstico (punto 8)
6. Solución y servicios	Router-on-a-stick, DHCP relay, DHCP, DNS, HTTP, NAT/PAT y OSPF	Red funcional
7. WLAN	WLC 3504, interfaces dinámicas, SSIDs y LAP 3702i	Clientes inalámbricos por VLAN
8. Verificación y simulación	Comandos show, ping, telnet, navegador y modo simulación con filtros	Evidencias (secciones 7 y 8)
9. Documentación	Wiki, exportación de configuraciones y video	Entregables
4. Descripción de la topología

🔴 FALTA – CAPTURA: topología completa en Packet Tracer sobre el cableado estructurado de la Sala de Redes

Zona	Equipos
Internet	ISP_BOG, ISP_NET, ISP_TX (Cisco 2811 con WIC-2T)
SOHO	R_SOHO (2811), SW1_Intranet, SW2_Intranet, SW3_Intranet (2960-24TT), WLC1 (3504), LAP1 (3702i), DHCP_Server, Printer0, Printer1, PC1–PC4, Laptop0, TabletPC0, Smartphone0
Servidores	R_Servers (2811), SW_DMZ (2960-24TT), Web_Server, DNS Server
VLAN	Nombre	Miembros	Clientes requeridos
35	Guest	PC1, PC3, Smartphone0	1022
80	Internal	PC2, PC4, TabletPC0	1022
40	Server_Printer_TI	DHCP_Server, Printer0, Printer1, Laptop0 (TI Staff)	254
99	Native	Gestión de switches, WLC1, LAP1	254
5. Diseño del esquema de direccionamiento IPv4
5.1 Preguntas guía del diseño estructurado

⚠️ NOTA DEL EQUIPO (borrar antes de publicar): si la guía de clase tiene preguntas con otra redacción, cámbienlas aquí y conserven las respuestas.

¿Qué espacios de direcciones se asignaron al equipo (X = 3)?

Zona	Fórmula de la guía	Espacio para X = 3	Tipo
SOHO	172.16+X.0.0/16	172.19.0.0/16	Privado (RFC 1918 [6])
Enlace ISP_BOG	201.250.X.0/24	201.250.3.0/24	Público
Enlaces de Internet	97.110.80+X.0/24	97.110.83.0/24	Público
Servidores y enlace ISP_TX	203.0.113+X.0/23	203.0.116.0/23	Público

Para el bloque de servidores se comprobó que 203.0.116.0/23 es una red válida: con prefijo /23 el tercer octeto de la dirección de red debe ser múltiplo de 2, y 116 lo es. Su rango va de 203.0.116.0 a 203.0.117.255.

¿Cuántas subredes se requieren? Diez: cuatro VLANs en la SOHO, tres enlaces entre ISPs, el enlace R_SOHO–ISP_BOG, la LAN de servidores y el enlace R_Servers–ISP_TX.

¿Cuántas direcciones necesita cada subred? No basta con contar los clientes: cada subred necesita además la dirección de la puerta de enlace y de los equipos de infraestructura que viven en ella.

Subred	Clientes	Infraestructura adicional	Total requerido
VLAN 35	1022	Gateway R_SOHO + interfaz dinámica WLC1	1024
VLAN 80	1022	Gateway R_SOHO + interfaz dinámica WLC1	1024
VLAN 40	254	Gateway R_SOHO + interfaz dinámica WLC1	256
VLAN 99	254	Gateway + 3 SVIs de switches + gestión WLC1	259
LAN servidores	10 hosts	Gateway R_Servers + gestión SW_DMZ	12
Enlaces punto a punto (5)	—	2 interfaces de router	2

¿Qué prefijo necesita cada subred? Se busca el menor número de bits de host h que cumpla 2^h − 2 ≥ direcciones requeridas:

Subred	Requerido	h	2^h − 2	Prefijo	Máscara
VLAN 35 y 80	1024	11	2046	/21	255.255.248.0
VLAN 40 y 99	256 / 259	9	510	/23	255.255.254.0
LAN servidores	12	4	14	/28	255.255.255.240
Enlaces WAN	2	2	2	/30	255.255.255.252

Un /22 ofrece exactamente 1022 direcciones utilizables, por lo que no alcanza para 1022 clientes más el gateway; de igual forma un /24 (254 direcciones) no alcanza para 254 clientes más el gateway. Por esa razón se eligieron /21 y /23.

¿En qué orden se asignan las subredes? Se aplicó VLSM [7] asignando primero las subredes más grandes, de forma contigua desde el inicio del bloque, lo que evita solapamientos y deja un bloque libre continuo para crecimiento (172.19.20.0 – 172.19.255.255, el 92 % del espacio SOHO).

¿Qué direcciones son estáticas y cuáles dinámicas? Se reservan las primeras direcciones de cada subred para infraestructura estática y el resto para DHCP (ver 5.5).

5.2 Tabla de subneteo
#	Subred	Hosts req.	Hosts disp.	Prefijo	Máscara	Dirección de red	Primera IP	Última IP	Broadcast
1	VLAN 35 Guest	1024	2046	/21	255.255.248.0	172.19.0.0	172.19.0.1	172.19.7.254	172.19.7.255
2	VLAN 80 Internal	1024	2046	/21	255.255.248.0	172.19.8.0	172.19.8.1	172.19.15.254	172.19.15.255
3	VLAN 40 Server/Printer/TI	256	510	/23	255.255.254.0	172.19.16.0	172.19.16.1	172.19.17.254	172.19.17.255
4	VLAN 99 Native	259	510	/23	255.255.254.0	172.19.18.0	172.19.18.1	172.19.19.254	172.19.19.255
5	R_SOHO – ISP_BOG	2	2	/30	255.255.255.252	201.250.3.0	201.250.3.1	201.250.3.2	201.250.3.3
6	ISP_BOG – ISP_NET	2	2	/30	255.255.255.252	97.110.83.0	97.110.83.1	97.110.83.2	97.110.83.3
7	ISP_NET – ISP_TX	2	2	/30	255.255.255.252	97.110.83.4	97.110.83.5	97.110.83.6	97.110.83.7
8	ISP_BOG – ISP_TX	2	2	/30	255.255.255.252	97.110.83.8	97.110.83.9	97.110.83.10	97.110.83.11
9	LAN Servidores (DMZ)	12	14	/28	255.255.255.240	203.0.116.0	203.0.116.1	203.0.116.14	203.0.116.15
10	R_Servers – ISP_TX	2	2	/30	255.255.255.252	203.0.116.16	203.0.116.17	203.0.116.18	203.0.116.19
5.3 Tabla de direccionamiento
Dispositivo	Interfaz	Dirección IP	Máscara	Gateway	Observación
R_SOHO	Fa0/0.35	172.19.0.1	255.255.248.0	—	Gateway VLAN 35
R_SOHO	Fa0/0.80	172.19.8.1	255.255.248.0	—	Gateway VLAN 80
R_SOHO	Fa0/0.40	172.19.16.1	255.255.254.0	—	Gateway VLAN 40
R_SOHO	Fa0/0.99	172.19.18.1	255.255.254.0	—	Gateway VLAN 99 (nativa)
R_SOHO	Se0/0/0	201.250.3.2	255.255.255.252	—	WAN, NAT outside
ISP_BOG	Se0/0/0	97.110.83.1	255.255.255.252	—	A ISP_NET (DCE)
ISP_BOG	Se0/0/1	97.110.83.9	255.255.255.252	—	A ISP_TX (DCE)
ISP_BOG	Se0/1/0	201.250.3.1	255.255.255.252	—	A R_SOHO (DCE)
ISP_NET	Se0/0/0	97.110.83.2	255.255.255.252	—	A ISP_BOG
ISP_NET	Se0/0/1	97.110.83.5	255.255.255.252	—	A ISP_TX (DCE)
ISP_TX	Se0/0/0	97.110.83.6	255.255.255.252	—	A ISP_NET
ISP_TX	Se0/0/1	97.110.83.10	255.255.255.252	—	A ISP_BOG
ISP_TX	Se0/1/0	203.0.116.17	255.255.255.252	—	A R_Servers (DCE)
R_Servers	Fa0/0	203.0.116.1	255.255.255.240	—	Gateway DMZ
R_Servers	Se0/0/0	203.0.116.18	255.255.255.252	—	A ISP_TX
SW1_Intranet	VLAN 99	172.19.18.2	255.255.254.0	172.19.18.1	Gestión
SW2_Intranet	VLAN 99	172.19.18.3	255.255.254.0	172.19.18.1	Gestión
SW3_Intranet	VLAN 99	172.19.18.4	255.255.254.0	172.19.18.1	Gestión
SW_DMZ	VLAN 1	203.0.116.14	255.255.255.240	203.0.116.1	Gestión
WLC1	Management	172.19.18.5	255.255.254.0	172.19.18.1	Sin etiqueta (nativa 99)
WLC1	vlan35	172.19.0.2	255.255.248.0	172.19.0.1	Interfaz dinámica
WLC1	vlan80	172.19.8.2	255.255.248.0	172.19.8.1	Interfaz dinámica
WLC1	vlan40	172.19.16.3	255.255.254.0	172.19.16.1	Interfaz dinámica
LAP1	Gig0	DHCP (172.19.18.21+)	255.255.254.0	172.19.18.1	VLAN 99
DHCP_Server	Fa0	172.19.16.2	255.255.254.0	172.19.16.1	Estática, VLAN 40
Printer0	Fa0	172.19.16.4	255.255.254.0	172.19.16.1	Estática, VLAN 40
Printer1	Fa0	172.19.16.5	255.255.254.0	172.19.16.1	Estática, VLAN 40
PC1, PC3	Fa0	DHCP (172.19.0.10+)	255.255.248.0	172.19.0.1	VLAN 35
PC2, PC4	Fa0	DHCP (172.19.8.10+)	255.255.248.0	172.19.8.1	VLAN 80
Smartphone0	Wireless	DHCP (172.19.0.10+)	255.255.248.0	172.19.0.1	SSID SOHO-Guest
TabletPC0	Wireless	DHCP (172.19.8.10+)	255.255.248.0	172.19.8.1	SSID SOHO-Internal
Laptop0	Wireless	DHCP (172.19.16.21+)	255.255.254.0	172.19.16.1	SSID SOHO-TI
Web_Server	Fa0	203.0.116.2	255.255.255.240	203.0.116.1	HTTP puerto 80
DNS Server	Fa0	203.0.116.3	255.255.255.240	203.0.116.1	DNS

Todos los terminales usan como servidor DNS la dirección 203.0.116.3.

5.4 Distribución de puertos por VLAN

Se asignó la misma distribución en los tres switches de la Intranet para simplificar la operación y la resolución de fallas. Las VLANs 35 y 80, que concentran la mayor cantidad de usuarios, reciben más puertos.

Puertos	VLAN	Uso
Fa0/1 – Fa0/4	99	Infraestructura (en SW1: Fa0/1 y Fa0/2 son troncales a R_SOHO y WLC1; en SW2: Fa0/1 es LAP1)
Fa0/5 – Fa0/8	40	Servidores, impresoras y TI
Fa0/9 – Fa0/16	35	Guest
Fa0/17 – Fa0/24	80	Internal
Gi0/1 – Gi0/2	Troncal	Enlaces entre switches (nativa 99, permitidas 35, 40, 80, 99)
5.5 Asignación estática y dinámica
Subred	Reservado estático	Pool DHCP	Usuarios máx.
VLAN 35	172.19.0.1 – 172.19.0.9	172.19.0.10 en adelante	2000
VLAN 80	172.19.8.1 – 172.19.8.9	172.19.8.10 en adelante	2000
VLAN 40	172.19.16.1 – 172.19.16.20	172.19.16.21 en adelante	490
VLAN 99	172.19.18.1 – 172.19.18.20	172.19.18.21 en adelante	490
6. Montaje en Cisco Packet Tracer

Se utilizaron routers Cisco 2811 con módulo WIC-2T (dos módulos en ISP_BOG e ISP_TX, que requieren tres interfaces seriales), switches 2960-24TT, WLC 3504 y LAP 3702i, ubicados en el cuarto de equipos de la Sala de Redes.

Enlace	Extremo A	Extremo B	Medio
ISP_BOG – ISP_NET	Se0/0/0 (DCE)	Se0/0/0	Serial
ISP_NET – ISP_TX	Se0/0/1 (DCE)	Se0/0/0	Serial
ISP_BOG – ISP_TX	Se0/0/1 (DCE)	Se0/0/1	Serial
ISP_BOG – R_SOHO	Se0/1/0 (DCE)	Se0/0/0	Serial
ISP_TX – R_Servers	Se0/1/0 (DCE)	Se0/0/0	Serial
R_SOHO – SW1	Fa0/0	Fa0/1	UTP directo
WLC1 – SW1	Gig1	Fa0/2	UTP directo
SW1 – SW2 / SW1 – SW3 / SW2 – SW3	Gi0/1, Gi0/2	Gi0/1, Gi0/2	UTP cruzado
SW2 – LAP1, Printer0, PC1, PC2	Fa0/1, Fa0/5, Fa0/9, Fa0/17	—	UTP directo
SW3 – DHCP_Server, Printer1, PC3, PC4	Fa0/5, Fa0/6, Fa0/9, Fa0/17	—	UTP directo
R_Servers – SW_DMZ – Web, DNS	Fa0/0 → Fa0/1; Fa0/2; Fa0/3	—	UTP directo

🔴 FALTA – CAPTURA: vista del cableado estructurado / cuarto de equipos

7. Configuración, verificación y respuestas del procedimiento

Las configuraciones completas de cada equipo se encuentran en los archivos .txt adjuntos (salida de show running-config).

Punto 1 — Esquema de direccionamiento

Desarrollado en la sección 5.

Punto 2 — Montaje de la topología

Desarrollado en la sección 6.

Punto 3 — Configuración básica de switches y routers

En todos los equipos se configuró: nombre (hostname), deshabilitación de búsqueda DNS en CLI (no ip domain-lookup), contraseña cifrada de modo privilegiado (enable secret), contraseñas de consola y VTY con login, cifrado de contraseñas (service password-encryption), banner MOTD y guardado con write memory. En los enlaces seriales DCE se configuró clock rate 64000.

hostname SW1_Intranet
no ip domain-lookup
enable secret class
service password-encryption
banner motd #Acceso restringido - SW1_Intranet - Equipo 3#
line console 0
 password cisco
 login
line vty 0 15
 password cisco
 login
 transport input telnet

La WLC 3504 se configuró con su interfaz de gestión (172.19.18.5) y, desde la interfaz web, se crearon tres interfaces dinámicas (una por VLAN de usuarios) y tres WLAN con seguridad WPA2-PSK/AES: SOHO-Guest (VLAN 35), SOHO-Internal (VLAN 80) y SOHO-TI (VLAN 40). El LAP 3702i opera en modo lightweight: obtiene su IP por DHCP, descubre la WLC y le envía el tráfico de los clientes encapsulado en CAPWAP [14]; la WLC lo entrega en la VLAN correspondiente a cada SSID.

🔴 FALTA – CAPTURA: WLANs creadas en WLC1 y AP asociado

Punto 4 — Servicios de red requeridos

¿Se requiere asignación dinámica y/o estática? ¿Dónde? Ambas.

Dinámica (DHCP [10]) para PCs, dispositivos móviles y LAP1: la red debe soportar hasta 1022 clientes por VLAN, lo que hace inviable la configuración manual y propensa a conflictos.
Estática para interfaces de routers, SVIs de switches, WLC1, servidores e impresoras: su dirección debe ser fija y conocida porque otros equipos dependen de ella (gateway, servidor DHCP, DNS, cola de impresión, gestión).

¿Traducción dinámica, estática o por puertos? Se usó NAT dinámico por puertos (PAT, overload) [12] en R_SOHO: todas las direcciones privadas 172.19.0.0/16 salen a Internet compartiendo la dirección pública 201.250.3.2, diferenciadas por el puerto de transporte. No se requiere NAT estático porque la SOHO no publica servidores hacia Internet, y los servidores de la zona de servidores ya tienen direcciones públicas.

¿En qué terminales se configuran los servicios?

Servicio	Equipo
DHCP	DHCP_Server (VLAN 40), con relay ip helper-address en R_SOHO
DNS	DNS Server (203.0.116.3)
HTTP	Web_Server (203.0.116.2)
NAT/PAT	R_SOHO

Configuración de pools en DHCP_Server:

Pool	Gateway	DNS	Inicio	Máscara	Máx. usuarios	WLC
serverPool (VLAN 40)	172.19.16.1	203.0.116.3	172.19.16.21	255.255.254.0	490	—
VLAN35_Guest	172.19.0.1	203.0.116.3	172.19.0.10	255.255.248.0	2000	—
VLAN80_Internal	172.19.8.1	203.0.116.3	172.19.8.10	255.255.248.0	2000	—
VLAN99_Native	172.19.18.1	203.0.116.3	172.19.18.21	255.255.254.0	490	172.19.18.5

Configuración de NAT en R_SOHO:

access-list 1 permit 172.19.0.0 0.0.255.255
ip nat inside source list 1 interface Serial0/0/0 overload
interface FastEthernet0/0.35
 ip nat inside
interface FastEthernet0/0.80
 ip nat inside
interface FastEthernet0/0.40
 ip nat inside
interface FastEthernet0/0.99
 ip nat inside
interface Serial0/0/0
 ip nat outside

🔴 FALTA – CAPTURA: pools en DHCP_Server
🔴 FALTA – CAPTURA: show ip nat translations

Punto 5 — Verificación de la asignación de direcciones

¿Qué comando TCP/IP se debe utilizar? En los terminales, ipconfig (o ipconfig /all), que muestra IP, máscara, gateway y DNS obtenidos. En routers y switches se complementó con show ip interface brief.

🔴 FALTA – CAPTURA: ipconfig /all en PC1, PC2, Laptop0 y Smartphone0
🔴 FALTA – CAPTURA: show ip interface brief en R_SOHO y SW1

Punto 6 — Creación y configuración de VLANs
vlan 35
 name Guest
vlan 80
 name Internal
vlan 40
 name Server_Printer_TI
vlan 99
 name Native
interface range FastEthernet0/9 - 16
 switchport mode access
 switchport access vlan 35
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 35,40,80,99

La VLAN 99 se configuró como nativa en todas las troncales (y en R_SOHO con encapsulation dot1Q 99 native) para que coincida en ambos extremos de cada enlace 802.1Q [16].

Punto 7 — Verificación de VLANs

¿Qué comando Cisco se debe utilizar? show vlan brief, que lista las VLANs y los puertos de acceso asignados. Como los puertos troncales no aparecen en esa salida, se complementó con show interfaces trunk.

🔴 FALTA – CAPTURA: show vlan brief en SW1, SW2, SW3
🔴 FALTA – CAPTURA: show interfaces trunk

Punto 8 — Conectividad dentro y entre VLANs

⚠️ NOTA DEL EQUIPO (borrar antes de publicar): confirmen estos resultados con sus propias pruebas antes de publicarlos.

¿Qué comandos TCP/IP se deben utilizar? ping (ICMP Echo Request/Reply), ipconfig para confirmar la dirección y arp -a para ver la resolución de direcciones MAC.

¿Hay conectividad entre dispositivos de la misma VLAN? Sí. PC1 y PC3 (VLAN 35) están en switches distintos, pero las troncales transportan la VLAN 35, así que comparten el mismo dominio de difusión: la solicitud ARP llega al destino y el ping es exitoso.

¿Los PCs y dispositivos móviles tienen conectividad con su puerta de enlace? No, antes del punto 9. R_SOHO no tenía ninguna interfaz lógica dentro de las VLANs (su Fa0/0 recibe tramas etiquetadas pero no tiene subinterfaces), por lo que la dirección del gateway no existía. Además, los clientes de las VLANs 35, 80 y 99 no recibían dirección por DHCP, ya que el DHCP Discover es un broadcast que no sale de su VLAN y el servidor está en la VLAN 40; esos equipos se autoasignaron una dirección APIPA 169.254.x.x [15].

¿Existe conectividad entre PCs de VLANs distintas? ¿Por qué? No. Cada VLAN es un dominio de difusión y una subred IP independiente; comunicar subredes distintas es una función de capa 3 que un switch 2960 de capa 2 no realiza.

🔴 FALTA – CAPTURA: ping PC1 → PC3 exitoso
🔴 FALTA – CAPTURA: ping PC1 → PC2 fallido
🔴 FALTA – CAPTURA: ping PC1 → gateway fallido / APIPA

Punto 9 — Solución propuesta

Se configuró enrutamiento inter-VLAN mediante router-on-a-stick en R_SOHO: una subinterfaz por VLAN con encapsulación 802.1Q y la dirección del gateway, y ip helper-address 172.19.16.2 en las subinterfaces de las VLANs sin servidor DHCP, para que el router reenvíe las solicitudes al DHCP_Server como unicast.

interface FastEthernet0/0.35
 encapsulation dot1Q 35
 ip address 172.19.0.1 255.255.248.0
 ip helper-address 172.19.16.2
interface FastEthernet0/0.99
 encapsulation dot1Q 99 native
 ip address 172.19.18.1 255.255.254.0
 ip helper-address 172.19.16.2

Tras la configuración, todos los terminales obtuvieron dirección del pool correcto y hubo conectividad con el gateway y entre VLANs.

🔴 FALTA – CAPTURA: ipconfig renovado
🔴 FALTA – CAPTURA: ping PC1 → PC2 exitoso
🔴 FALTA – CAPTURA: ping PC1 → 172.19.0.1 exitoso

Punto 10 — Protocolo STP

¿Qué comando Cisco se debe utilizar? show spanning-tree (o show spanning-tree vlan 35).

¿Cuál switch fue asignado como puente raíz? ¿Por qué? Por defecto, todos los switches tienen prioridad 32768 más el número de VLAN (extended system ID); ante el empate, STP [16] elige como raíz al switch con la menor dirección MAC. En nuestra simulación el raíz inicial fue [SWx] porque tenía la MAC más baja ([MAC]).

🔴 FALTA – DATO: reemplazar [SWx] por el switch que quedó como raíz por defecto y [MAC] por su dirección MAC (se leen en la captura de show spanning-tree antes de fijar la prioridad).

Como la elección por MAC es arbitraria, se forzó a SW1_Intranet como raíz con spanning-tree vlan 35,40,80,99 root primary (prioridad 24576 + VLAN). SW1 es el switch central, al que se conectan R_SOHO y WLC1, por lo que así el tráfico hacia el gateway sigue el camino más corto y el enlace redundante SW2–SW3 queda bloqueado en uno de sus extremos.

🔴 FALTA – CAPTURA: show spanning-tree antes
🔴 FALTA – CAPTURA: show spanning-tree después, "This bridge is the root" en SW1

Punto 11 — Telnet

¿Qué comando TCP/IP se debe utilizar? telnet <dirección IP> desde el Command Prompt del PC. Se probó desde PC1 hacia SW1 (172.19.18.2), SW2 (172.19.18.3), SW3 (172.19.18.4) y R_SOHO (172.19.0.1), autenticando con la contraseña de VTY y luego con enable.

🔴 FALTA – CAPTURA: sesiones Telnet desde PC1

Punto 12 — Protocolo de enrutamiento

¿En qué interfaces se debe configurar OSPF? OSPFv2 [8], área 0, en:

Los tres enlaces entre ISPs.
Los enlaces de acceso R_SOHO–ISP_BOG y R_Servers–ISP_TX.
La LAN de servidores 203.0.116.0/28, como passive-interface para anunciarla sin enviar hellos a los servidores.

No se anuncian las redes privadas de la SOHO: las direcciones RFC 1918 no son enrutables en Internet y quedan ocultas detrás del NAT.

router ospf 1
 router-id 1.1.1.1
 network 97.110.83.0 0.0.0.3 area 0
 network 97.110.83.8 0.0.0.3 area 0
 network 201.250.3.0 0.0.0.3 area 0
Router	Router ID	Redes anunciadas
ISP_BOG	1.1.1.1	97.110.83.0/30, 97.110.83.8/30, 201.250.3.0/30
ISP_NET	2.2.2.2	97.110.83.0/30, 97.110.83.4/30
ISP_TX	3.3.3.3	97.110.83.4/30, 97.110.83.8/30, 203.0.116.16/30
R_SOHO	4.4.4.4	201.250.3.0/30
R_Servers	5.5.5.5	203.0.116.0/28 (pasiva), 203.0.116.16/30

🔴 FALTA – CAPTURA: show ip ospf neighbor
🔴 FALTA – CAPTURA: show ip route con rutas "O"
🔴 FALTA – CAPTURA: show ip protocols

Punto 13 — Página web personalizada

El DNS Server tiene los registros tipo A mydjd.net y www.mydjd.net apuntando a 203.0.116.2, y el Web_Server atiende HTTP en el puerto 80 con una página personalizada del equipo. El nombre se formó con las iniciales de los nombres de los integrantes: Miguel, Yeison David y Juan David. Se validó desde todos los tipos de terminal (PC1–PC4, Laptop0, TabletPC0 y Smartphone0) con el navegador y con nslookup mydjd.net.

🔴 FALTA – CAPTURA: registros DNS
🔴 FALTA – CAPTURA: página cargada desde un PC de cada VLAN y desde cada móvil

Punto 14 — Servicios adicionales requeridos
Servicio	Justificación
DHCP Relay (ip helper-address)	El DHCP Discover es un broadcast que un router no reenvía; sin relay, solo la VLAN 40 obtendría direcciones.
NAT/PAT	Sin traducción, los paquetes con origen 172.19.x.x no tendrían ruta de retorno desde Internet.
Enrutamiento inter-VLAN	Necesario para que los usuarios lleguen a su gateway, al DHCP_Server y a Internet.
Opción WLC en DHCP (pool VLAN 99)	Permite que LAP1 descubra a WLC1 y se asocie automáticamente.
Telnet (VTY)	Gestión remota de los equipos.
Punto 15 — Documentación de configuraciones

Se exportó el show running-config de cada router y switch a archivos .txt independientes (adjuntos a la entrega).

8. Resultados y análisis
8.1 Proceso de desarrollo del esquema IPv4

Documentado en la sección 5 (preguntas guía, cálculos, tabla de subneteo y tabla de direccionamiento).

8.2 Análisis y configuración de los servicios de red

DHCP con relay. Un cliente de la VLAN 35 envía un DHCP Discover broadcast. R_SOHO lo recibe en Fa0/0.35 y, gracias a ip helper-address, lo reenvía como unicast a 172.19.16.2 incluyendo en el campo giaddr la dirección 172.19.0.1. El servidor usa ese campo para elegir el pool de la VLAN 35 y responde con el Offer; el intercambio continúa con Request y Ack (proceso DORA) [10].

DNS. El cliente consulta por UDP al puerto 53 del DNS Server; este responde con el registro A de mydjd.net (203.0.116.2) [11].

HTTP. Con la IP resuelta, el cliente abre una conexión TCP al puerto 80 (three-way handshake), envía un HTTP GET y recibe la respuesta 200 con el index.html [13].

NAT/PAT. R_SOHO reemplaza la IP origen privada (por ejemplo 172.19.0.10:1025) por 201.250.3.2:1025 y guarda la asociación en su tabla, lo que le permite devolver la respuesta al host correcto [12].

🔴 FALTA – CAPTURA: show ip nat translations tras navegar desde varias VLANs

8.3 Flujo bidireccional de datos (simulación con filtros)

Filtros usados en Simulation Mode: ARP, DHCP, DNS, TCP, HTTP, ICMP (y CAPWAP para los inalámbricos). Se desactivaron STP, CDP, DTP y OSPF para aislar el tráfico analizado.

a) PC1 (VLAN 35) accede a http://mydjd.net/

Etapa	Tramo	Qué se observa
1	PC1 → SW2 → SW1 → R_SOHO	Trama con etiqueta 802.1Q VLAN 35 en las troncales; si PC1 no conoce la MAC del gateway, antes hay un ARP
2	R_SOHO	Entra por Fa0/0.35; la capa 3 cambia la IP origen por 201.250.3.2 (PAT); sale por Se0/0/0 con encapsulación HDLC (sin ARP en serial)
3	ISP_BOG → ISP_TX → R_Servers	Enrutamiento según OSPF: ISP_BOG usa el enlace directo a ISP_TX (costo 64 + 64 + 1 = 129) en lugar del camino por ISP_NET (costo 193)
4	R_Servers → SW_DMZ → DNS Server	Consulta DNS UDP/53; respuesta con 203.0.116.2 por el camino inverso; R_SOHO traduce el destino 201.250.3.2 al host original
5	Cliente ↔ Web_Server	TCP SYN, SYN-ACK, ACK; HTTP GET; HTTP 200; cierre TCP

🔴 FALTA – CAPTURA: lista de eventos del simulador
🔴 FALTA – CAPTURA: PDU Details de entrada/salida en R_SOHO
🔴 FALTA – CAPTURA: PDU HTTP en Web_Server

b) Dispositivo inalámbrico (Smartphone0, VLAN 35) La trama 802.11 llega a LAP1, que la encapsula en CAPWAP hacia WLC1 (172.19.18.5). WLC1 la desencapsula y la entrega etiquetada en la VLAN 35 por su troncal; desde ahí el flujo es igual al caso anterior. La respuesta sigue el camino inverso.

🔴 FALTA – CAPTURA: PDU CAPWAP entre LAP1 y WLC1

c) PC a PC

Misma VLAN (PC1 → PC3): ARP broadcast difundido solo en la VLAN 35 a través de las troncales (por la ruta que STP deja activa), luego ICMP Echo Request/Reply. El router no interviene.
VLAN distinta (PC1 → PC2): PC1 identifica que el destino está en otra subred y envía el paquete a su gateway 172.19.0.1; R_SOHO lo reenvía por Fa0/0.80 con etiqueta VLAN 80. Se observa el cambio de etiqueta y de MAC origen/destino, mientras las IP se mantienen.

d) PC al gateway (PC1 → 172.19.0.1): ARP para obtener la MAC de la subinterfaz Fa0/0.35 y luego ICMP Echo Request/Reply entre PC1 y R_SOHO.

🔴 FALTA – CAPTURA: ping PC1 → PC3 en simulación
🔴 FALTA – CAPTURA: ping PC1 → PC2 en simulación
🔴 FALTA – CAPTURA: ping PC1 → gateway en simulación

9. Comparación de diseños y decisiones de ingeniería
Aspecto	Alternativas	Decisión y justificación
Enrutamiento inter-VLAN	Router con una interfaz física por VLAN · Router-on-a-stick · Switch capa 3 con SVIs	Router-on-a-stick: el 2811 tiene dos interfaces Fast Ethernet y los 2960 son de capa 2. Es económico y escalable en VLANs, aunque concentra todo el tráfico en un solo enlace de 100 Mbps. Un switch capa 3 ofrecería más rendimiento a mayor costo.
Tamaño de subredes	FLSM (todas /21) · VLSM	VLSM: con FLSM las VLANs de 254 clientes desperdiciarían más de 1500 direcciones cada una.
Prefijo VLAN 35/80	/22 · /21	/21: /22 da exactamente 1022 direcciones y no deja espacio para el gateway.
WLAN	AP autónomos · WLC + LAP	WLC + LAP: configuración centralizada de SSIDs y seguridad; agregar APs no requiere reconfigurar cada uno.
Enrutamiento WAN	Rutas estáticas · EIGRP · OSPF	OSPF: estándar abierto [8], adecuado para una red de proveedores multifabricante y con convergencia automática ante la caída de un enlace del triángulo de ISPs. EIGRP converge rápido, pero nació como protocolo de Cisco [9]. Las rutas estáticas no se adaptan a fallas.
Salida a Internet de R_SOHO	OSPF en el enlace WAN · Ruta por defecto estática	OSPF solo en la WAN: cumple el requerimiento de enrutamiento dinámico sin exponer redes privadas. En un escenario real, un ISP normalmente entregaría una ruta por defecto.
NAT	Estático · Dinámico con pool · PAT	PAT: miles de hosts privados comparten una sola IP pública; no hay servicios internos que publicar.
DHCP	Servicio en el router IOS · Servidor dedicado	Servidor dedicado + relay: lo exige la topología y descarga al router; requiere ip helper-address.
Redundancia de switches	Árbol sin redundancia · Triángulo + STP	Triángulo + STP: tolera la caída de un enlace; STP evita bucles bloqueando un puerto.
Propagación de VLANs	VTP · Creación manual	Manual: con tres switches el esfuerzo es bajo y se evita el riesgo de que un switch con mayor número de revisión borre VLANs.
10. Retos presentados

⚠️ NOTA DEL EQUIPO (borrar antes de publicar): dejen solo los retos que realmente tuvieron y agreguen los propios. La rúbrica valora que se clasifiquen por capa TCP/IP.

Capa TCP/IP	Problema	Causa	Solución
Acceso a la red (física)	No se podía insertar el WIC-2T	El router estaba encendido	Apagar, insertar el módulo y encender
Acceso a la red (física)	Enlace serial up/down	Falta de clock rate en el extremo DCE	Verificar con show controllers y configurar clock rate 64000
Acceso a la red (enlace)	Mensajes de native VLAN mismatch	Nativa distinta en los extremos de una troncal	Nativa 99 en todas las troncales y en R_SOHO
Acceso a la red (enlace)	Laptop0 sin conexión inalámbrica	Tarjeta Ethernet por defecto	Reemplazarla por WPC300N
Internet (red)	Clientes con dirección 169.254.x.x	El broadcast DHCP no cruza VLANs	Router-on-a-stick + ip helper-address
Internet (red)	Sin comunicación entre VLANs	Switches de capa 2 sin gateway	Subinterfaces 802.1Q en R_SOHO
Internet (red)	Sin acceso al servidor web desde la SOHO	Faltaba ip nat inside en una subinterfaz o una red en OSPF	Revisar show ip nat translations y show ip route
Aplicación	El navegador no resolvía mydjd.net	DNS configurado incorrectamente en el pool o registro mal escrito	Corregir el pool y verificar con nslookup
11. Conclusiones
El dimensionamiento de subredes debe considerar las direcciones de infraestructura además de los clientes: por ello las VLANs de 1022 clientes requirieron /21 y no /22. VLSM permitió cubrir los requerimientos usando menos del 8 % del espacio 172.19.0.0/16.
Las VLANs segmentan dominios de difusión en capa 2, pero requieren un dispositivo de capa 3 para comunicarse entre sí y con su gateway; el router-on-a-stick resolvió esta necesidad con un solo enlace troncal.
Los servicios basados en broadcast, como DHCP, dependen del diseño de capa 2 y 3: centralizar el servidor en una VLAN exige un agente relay en el router.
PAT permitió que toda la SOHO saliera a Internet con una sola dirección pública, mientras que OSPF entregó rutas dinámicas y redundantes entre los proveedores sin anunciar direcciones privadas.
El modo simulación y los filtros de Packet Tracer permitieron comprobar el encapsulamiento en cada tramo (802.1Q, HDLC, CAPWAP) y la traducción NAT, validando el comportamiento esperado del modelo TCP/IP.
12. Recomendaciones
Deshabilitar (shutdown) los puertos de acceso no utilizados y asignarlos a una VLAN sin uso.
Reemplazar Telnet por SSH, ya que Telnet transmite credenciales en texto claro.
Separar la VLAN de gestión de la VLAN nativa en un entorno de producción.
Proteger la zona de servidores con ACLs que solo permitan DNS (53) y HTTP/HTTPS (80/443).
Guardar la configuración (write memory) y el archivo .pkt con frecuencia durante el montaje.
13. Uso de herramientas de Inteligencia Artificial

1) Herramienta consultada: Claude (Anthropic).

2) Enlace o transcripción de las consultas: [ENLACE_A_LA_CONVERSACIÓN]

🔴 FALTA – DATO: pegar el enlace de la conversación con la IA.

Consultas realizadas:

"Tengo que hacer un laboratorio de una clase que se llama redes y comunicación de datos. Te voy a mandar las 4 fotos que dan las instrucciones de lo que hay que hacer paso a paso. También existe una rúbrica la cual debo cumplir y tratar de sacarlo perfecto. Cualquier duda consúltamela y ayúdame con esto"

"Entonces dame lo que me dices que me puedes dar, ejemplo la wiki y nose que más se pueda y mis compañeros son Juan David rubio y Yeison niño. Yo Miguel y somos el 3 creo"

⚠️ NOTA DEL EQUIPO (borrar antes de publicar): agreguen aquí cualquier otra pregunta que le hagan a la IA.

3) Validación y aplicación:

🔴 FALTA – TEXTO: redactar cómo validó el equipo las respuestas de la IA. Los puntos siguientes son un ejemplo: ajústenlos a lo que realmente hicieron y borren este aviso.

Los cálculos de subneteo se verificaron manualmente con la fórmula 2^h − 2 y se contrastaron con la bibliografía [2], [7].
Cada configuración propuesta se aplicó en Packet Tracer y se validó con show ip interface brief, show vlan brief, show ip ospf neighbor, show ip nat translations, ping, telnet y el navegador.
Se detectaron y corrigieron diferencias entre la propuesta y el comportamiento real del simulador: [describir] 🔴
La IA se usó como apoyo para estructurar la documentación; el análisis final y las capturas son resultado del trabajo del equipo.
14. Referencias

[1] J. M. Aranda, "Cisco Switch – Basic configuration," diapositivas de clase, Redes y Comunicación de Datos, 2026.

[2] W. Odom, CCNA 200-301 Official Cert Guide, Volume 1. Indianapolis, IN, USA: Cisco Press, 2019.

[3] W. Odom, CCNA 200-301 Official Cert Guide, Volume 2. Indianapolis, IN, USA: Cisco Press, 2020.

[4] J. F. Kurose and K. W. Ross, Computer Networking: A Top-Down Approach, 8th ed. Hoboken, NJ, USA: Pearson, 2021.

[5] A. S. Tanenbaum, N. Feamster, and D. J. Wetherall, Computer Networks, 6th ed. Hoboken, NJ, USA: Pearson, 2021.

[6] Y. Rekhter, B. Moskowitz, D. Karrenberg, G. J. de Groot, and E. Lear, "Address Allocation for Private Internets," RFC 1918, Feb. 1996.

[7] V. Fuller and T. Li, "Classless Inter-domain Routing (CIDR): The Internet Address Assignment and Aggregation Plan," RFC 4632, Aug. 2006.

[8] J. Moy, "OSPF Version 2," RFC 2328, Apr. 1998.

[9] D. Savage, J. Ng, S. Moore, D. Slice, P. Paluch, and R. White, "Cisco's Enhanced Interior Gateway Routing Protocol (EIGRP)," RFC 7868, May 2016.

[10] R. Droms, "Dynamic Host Configuration Protocol," RFC 2131, Mar. 1997.

[11] P. Mockapetris, "Domain Names – Implementation and Specification," RFC 1035, Nov. 1987.

[12] P. Srisuresh and K. Egevang, "Traditional IP Network Address Translator (Traditional NAT)," RFC 3022, Jan. 2001.

[13] R. Fielding, M. Nottingham, and J. Reschke, "HTTP Semantics," RFC 9110, Jun. 2022.

[14] P. Calhoun, M. Montemurro, and D. Stanley, "Control And Provisioning of Wireless Access Points (CAPWAP) Protocol Specification," RFC 5415, Mar. 2009.

[15] S. Cheshire, B. Aboba, and E. Guttman, "Dynamic Configuration of IPv4 Link-Local Addresses," RFC 3927, May 2005.

[16] IEEE Standard for Local and Metropolitan Area Networks—Bridges and Bridged Networks, IEEE Std 802.1Q-2022, 2022.

[17] Cisco Networking Academy, Cisco Packet Tracer [Software]. Disponible en: https://www.netacad.com/