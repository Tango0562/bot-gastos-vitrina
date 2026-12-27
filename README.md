# Bot de gastos por Telegram

Bot para anotar los gastos del día escribiendo un mensaje normal y pedir resúmenes sin salir del chat. Este repositorio es una **vitrina**: explica el proyecto y lo muestra con capturas. La configuración de Make y la hoja de cálculo son privadas.

Las capturas son de las pruebas del bot; los datos personales están difuminados.

## El problema

Anotar gastos en una hoja de cálculo desde el teléfono es incómodo, y se termina abandonando.

## La solución

- Escribir "gasté 2000 en refresco, efectivo" y queda anotado.
- Si falta un dato, el bot lo pregunta.
- Ordena cada gasto por categoría.
- Resume el día, la semana o el mes (`/resumen`, `/resumen semana`, `/resumen mes`).
- Borra el último gasto con `/borrar`.

## El bot en uso

| Registrar y borrar | Cuando falta un dato | Resúmenes |
|---|---|---|
| <img src="capturas/telegram-registro.png" width="280" alt="Registro y borrado de un gasto"> | <img src="capturas/telegram-preguntas.png" width="280" alt="El bot pide el dato que falta"> | <img src="capturas/telegram-resumen.png" width="280" alt="Resumen del mes"> |

## Cómo funciona

<img src="capturas/flujo-make.png" width="800" alt="Flujo completo en Make">

1. Telegram recibe el mensaje y Make comprueba que venga del chat autorizado.
2. Los comandos (`/resumen`, `/borrar`) van directo a la hoja, sin pasar por la IA.
3. El texto libre va a un modelo de lenguaje, que devuelve los datos ordenados.
4. Make guarda el gasto en Google Sheets y confirma por Telegram.

## Las conexiones

| Modelo de lenguaje | Google Sheets | Respuesta en Telegram |
|---|---|---|
| <img src="capturas/conexion-modelo.png" width="260" alt="Petición HTTP al modelo"> | <img src="capturas/conexion-sheets.png" width="260" alt="Campos que se escriben en la hoja"> | <img src="capturas/conexion-telegram.png" width="260" alt="Mensaje de confirmación"> |

## Con qué está hecho

| Herramienta | Para qué |
|---|---|
| Telegram Bot API | La conversación |
| Make | La automatización |
| NVIDIA API (modelo Nemotron) | Entender el mensaje |
| Google Sheets | Guardar, calcular y resumir |

## Qué cuidé

- El bot solo responde al chat autorizado y no se puede añadir a grupos.
- Las claves y tokens están en Make, no en este repositorio.

## En desarrollo

- Gastos en dólares con tasa BCV y paralelo.
- Corregir el último gasto.
- Lectura de fotos de facturas.

## Cómo se hizo

Desarrollado con ayuda de asistentes de IA para programar y revisar; las decisiones del producto y las pruebas de uso fueron mías.
