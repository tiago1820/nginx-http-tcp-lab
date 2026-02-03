# Laboratorio Linux: Servidor Web Nginx y Análisis TCP (OSI)

## Objetivo
Instalar y configurar un servidor web Nginx en Fedora 43, demostrar cómo **HTTP (capa 7)** funciona sobre **TCP (capa 4)** y capturar evidencias del handshake y logs.

---

## Resumen del laboratorio
1. **Preparación del entorno**: VM Fedora 43, IP 192.168.122.203, conectividad verificada.
2. **Instalación Nginx**: servicio activo, modelo master/worker.
3. **Pruebas HTTP/TCP**: puerto 80 abierto en firewall, handshake TCP capturado con tcpdump, accesos registrados en logs.
4. **Puerto no estándar 8080**: Nginx configurado para 8080, firewall y SELinux ajustados, accesible desde otra máquina, handshake confirmado.

---

## Evidencias
- `ss -lntp` → puertos TCP escuchando  
- `tcpdump` → 3-way handshake TCP  
- `/var/log/nginx/access.log` → accesos HTTP  
- `curl` → página servida correctamente

---

## Relación con OSI
| Capa OSI | Implementación |
|-----------|----------------|
| 7 – Aplicación | HTTP servido por Nginx |
| 4 – Transporte | TCP puerto 80/8080, handshake y entrega de datos |

---

## Conclusión
Servidor Nginx funcional, accesible desde otra máquina. Laboratorio demuestra comprensión práctica de la interacción **capa Aplicación ↔ capa Transporte** y control de firewall y SELinux.

