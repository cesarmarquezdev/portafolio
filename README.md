# Portafolio de César Márquez

Desarrollador full stack junior en Lima, Perú. Construyo aplicaciones para negocios pequeños: bots de WhatsApp, sistemas de gestión y tiendas web.

[LinkedIn](https://www.linkedin.com/in/cesar-marquez-dev) · cesarmf0110@gmail.com

> El código de estos proyectos es privado porque pertenece a negocios reales. Puedo explicarlo a detalle en una entrevista.

## 1. Bot de WhatsApp con IA para una ferretería
**En producción, uso diario** · Python, API de Claude (visión), SQLite, RapidFuzz

- **Problema:** calcular a mano los precios de venta de cada factura tomaba de 3 a 4 horas al día.
- **Solución:** se envía la foto de la factura por WhatsApp, incluso manuscrita, y el bot devuelve los precios con el margen aplicado.
- **Resultado:** la tarea diaria toma minutos.
- **Decisión clave:** primero reglas y búsqueda aproximada; la IA entra solo cuando hace falta. Ante un dato dudoso pide confirmación y nada se guarda sin aprobación humana.

## 2. Sistema de ventas, inventario y contabilidad
**En producción** · TypeScript, Astro, PostgreSQL, Drizzle, Docker, GitHub Actions

- **Problema:** saber cuánto se vendió, cuánto se gastó y cuánto se ganó de verdad en el mes.
- **Solución:** una aplicación web para registrar ventas, compras y gastos, con stock y reportes.
- **Calidad:** más de 350 pruebas automatizadas e integración continua.
- **Decisión clave:** los registros contables se anulan, nunca se borran, y un costo faltante no puede inflar la ganancia sin avisar.

## 3. Bot de WhatsApp para cotizar perfumes
**En producción** · Python, PostgreSQL, WhatsApp Cloud API, Docker

- **Problema:** el vendedor pasaba el día respondiendo precios.
- **Solución:** el cliente pregunta por texto o audio, el bot responde y guarda la cotización. Cada noche el vendedor recibe un resumen.
- **Calidad:** más de 450 pruebas automatizadas.
- **Decisión clave:** si hay varias coincidencias, pregunta. Nunca inventa un precio.

## 4. La del Malecón, tienda web de carteras
**En producción: [ladelmalecon.com](https://ladelmalecon.com)** · FastAPI, React, PostgreSQL, Docker

Catálogo con carrito y pedidos por WhatsApp, desplegado en un servidor propio.

![Página principal de La del Malecón](img/la-del-malecon.png)

## 5. App móvil para un gimnasio
Desarrollada junto a otro programador · React Native, Expo, TypeScript, Node.js (Hono), PostgreSQL, Docker

- **Entrenador:** crea rutinas y las asigna a cada socio.
- **Socio:** registra sus entrenamientos y ve su progreso y asistencia.
- **Calidad:** más de 150 pruebas automatizadas.

## Cómo trabajo
Uso agentes de IA (Claude Code) para desarrollar, con criterios de aceptación escritos antes del código, pruebas automatizadas y revisión antes de publicar.

---

**English summary:** Junior full stack developer in Lima, Peru. I build WhatsApp bots, business management systems and online shops with Python, TypeScript, React and PostgreSQL. The source code is private because it belongs to real businesses; I can walk through it in an interview.
