# Práctica 1
- Análisis 
## 1. Dónde guardar cada dato 
| Dato | Lugar de almacenamiento | Justificación |
|--------|--------|--------| 
| Nombre del equipo | Base de datos | Es un dato permanente que debe conservarse y consultarse fácilmente. |
| IP | Base de datos | Forma parte de la información del equipo y debe mantenerse guardada. | 
| Usuario asignado | Base de datos | Puede cambiar y debe relacionarse con cada equipo. | 
| Estado | Base de datos | Se modifica con frecuencia y debe estar disponible para consultas. | 
Las variables solo se utilizarían temporalmente mientras el programa está en ejecución. 
## 2. Elección del formato 
### a) Registro de errores del servidor 
Utilizaría un archivo TXT porque permite guardar mensajes de error de forma sencilla y cronológica.
### b) Respuesta de una API a un frontend 
Utilizaría JSON porque es el formato estándar para intercambiar datos entre aplicaciones web. 
### c) Informe mensual para el gerente 
Utilizaría CSV porque puede abrirse fácilmente en Excel para analizar datos y generar gráficos.