# Chronicles of Ironhack :crossed_swords: — RPG Backend

> Proyecto de grupo · Semana 6 del Bootcamp Full Stack · IronHack · Grupo 2

Juego de rol por turnos construido desde cero con **Node.js** y **Express**. Los personajes se crean, combaten entre sí y sus datos persisten en disco — sin base de datos, solo el módulo `fs` de Node.

Screenshot de la interfaz gráfica:
![Screenshot de la App](https://raw.githubusercontent.com/MARCOMON94/lab-backend-role-playing-game-Grupo-2/refs/heads/main/rpg-backend/src/screenshot-app.png)
---

## ¿Qué hemos construido?

Durante la sexta semana del bootcamp pusimos en práctica todo lo visto hasta el momento:

- **API REST** con Express, Router y Controladores separados en capas
- **Programación Orientada a Objetos** con herencia entre clases y una clase base abstracta
- **Persistencia en ficheros** usando formato NDJSON (sin base de datos)
- **Middleware** de logging con código de color, validación de campos y manejo centralizado de errores
- **Tests unitarios** con Jest para verificar el comportamiento del dominio
- **Interfaz web** servida por el propio backend, generada con inteligencia artificial

El proyecto se dividió en tres equipos de trabajo paralelo, siguiendo una arquitectura profesional en capas.

---

## Stack tecnológico

| Tecnología | Uso |
|------------|-----|
| Node.js 18+ | Entorno de ejecución |
| Express 5 | Framework HTTP |
| `fs` (Node) | Persistencia en disco en formato NDJSON |
| Jest | Tests unitarios |
| HTML / CSS / JS | Interfaz de usuario (vanilla) |
| dotenv | Variables de entorno |

---

## Estructura del proyecto

```
rpg-backend/
├── src/
│   ├── classes/          ← POO pura: Personaje, subclases y motor de combate
│   │   ├── BasePersonaje.js   ← Clase abstracta base
│   │   ├── Personaje.js       ← Clase principal con cálculo de stats
│   │   ├── Guerrero.js        ← Golpe fuerte (daño x1.5)
│   │   ├── Explorador.js      ← Esquivar (ataca y anula contraataque)
│   │   ├── Mago.js            ← Hechizo / Drenar Vida (según vida restante)
│   │   └── Combate.js         ← Motor de simulación por turnos
│   ├── services/
│   │   ├── PersonajeService.js   ← CRUD + lógica de negocio
│   │   └── StorageService.js     ← Lectura y escritura de ficheros
│   ├── controllers/
│   │   ├── personajeController.js
│   │   └── combateController.js
│   ├── routes/
│   │   ├── personaje.js
│   │   └── combate.js
│   ├── middleware/
│   │   ├── logger.js           ← Registra requests con color y duración
│   │   ├── validarCampos.js    ← Valida campos obligatorios en el body
│   │   └── errorHandler.js     ← Captura y formatea todos los errores
│   ├── tests/
│   │   └── personaje.test.js        ← Tests unitarios con Jest
│   └── utils/
│       ├── AppError.js              ← Clase de error personalizada
│       └── nombresAleatorios.js     ← Pool de nombres por especie
├── data/
│   ├── personajes.txt    ← Fichas persistidas (una por línea, formato NDJSON)
│   └── combates.txt      ← Historial de combates (NDJSON)
├── client/
│   └── index.html        ← Interfaz web (generada con Claude IA)
├── index.js              ← Punto de entrada y ensamblado del servidor
├── .env
└── package.json
```

---

## Sistema de stats

Los stats finales se calculan sumando una base fija, el bonus de especie y el bonus de categoría.

**Base**: `vida = 100 · ataque = 10 · defensa = 5 · iniciativa = 5`

| Especie | vida | ataque | defensa | iniciativa |
|---------|:----:|:------:|:-------:|:----------:|
| humano  | +0   | +0     | +0      | +5         |
| enano   | +10  | +5     | +10     | -5         |
| elfo    | -10  | +10    | -5      | +10        |

| Categoría  | vida | ataque | defensa | iniciativa |
|------------|:----:|:------:|:-------:|:----------:|
| guerrero   | +25  | +15    | +10     | +0         |
| explorador | +10  | +10    | +5      | +15        |
| mago       | -5   | +25    | -5      | +5         |

**Ejemplo:** un enano guerrero tendrá `vida = 135, ataque = 30, defensa = 25, iniciativa = 0`.

> **Nota de balance:** los valores del enunciado original se ajustaron durante el desarrollo porque ciertas combinaciones — especialmente el enano guerrero — resultaban excesivamente poderosas y hacían los combates poco competitivos. Redujimos la vida del enano y del guerrero, y suavizamos la penalización de vida del mago, logrando que los enfrentamientos entre cualquier par de personajes fueran disputados y con resultado incierto.

### Habilidades especiales

Cada categoría dispone de una habilidad especial que **se activa cada 3 rondas**. Los ataques normales tienen un **10% de probabilidad de fallo** y un **15% de probabilidad de crítico**.

| Clase | Habilidad | Cuándo | Efecto |
|-------|-----------|--------|--------|
| Guerrero | Golpe Fuerte | Cada 3 rondas | Daño x1.5, pero pierde 20 de vida propia |
| Explorador | Esquivar | Cada 3 rondas | Ataca normal y anula el contraataque del rival ese turno |
| Mago | Hechizo | Cada 3 rondas, si vida > 70% | Daño normal ignorando la defensa del rival |
| Mago | Drenar Vida | Cada 3 rondas, si vida < 70% | Daño reducido que se absorbe como curación propia; 40% de probabilidad de crítico que dobla ambos valores |

---

## API — Endpoints

### Personajes

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/personajes` | Lista todos los personajes. Soporta filtros opcionales: `?especie=` y `?categoria=` |
| `GET` | `/personajes/:id` | Devuelve el detalle de un personaje por ID |
| `POST` | `/personajes/manual` | Crea un personaje con datos concretos |
| `POST` | `/personajes/aleatorio` | Genera un personaje con especie, categoría y nombre aleatorios |
| `PUT` | `/personajes/:id` | Actualiza el nombre de un personaje |
| `DELETE` | `/personajes/:id` | Elimina un personaje |

### Combates

| Método | Ruta | Descripción |
|--------|------|-------------|
| `POST` | `/combates` | Simula un combate entre dos personajes (`body: { id1, id2 }`) |
| `GET` | `/combates` | Devuelve el historial completo de combates guardados |

### Ejemplos de uso

**Crear personaje manual:**
```json
POST /personajes/manual
{
  "nombre": "Grindal",
  "especie": "enano",
  "categoria": "guerrero"
}
```

**Simular combate:**
```json
POST /combates
{
  "id1": 1,
  "id2": 2
}
```

**Respuesta de combate:**
```json
{
  "ganador": "Grindal",
  "perdedor": "Lyshara",
  "rondas": 4,
  "log": [
    ":crossed_swords:  Lyshara (iniciativa 20) ataca primero",
    "Ronda 1a: Lyshara → Grindal [-25 vida] (125 restante)",
    "Ronda 1b: Grindal → Lyshara [-35 vida] (45 restante)",
    "..."
  ]
}
```

---

## Cómo arrancar el proyecto

```bash
# 1. Clonar el repositorio
git clone <url-del-repo>
cd rpg-backend

# 2. Instalar dependencias
npm install

# 3. Crear el fichero de variables de entorno
echo "PORT=3000" > .env

# 4. Arrancar el servidor
npm start
```

Abrir el navegador en **http://localhost:3000** para acceder a la interfaz.

> Para desarrollo con recarga automática: `npm run dev` (requiere `nodemon` instalado globalmente con `npm i -g nodemon`)

### Tests

```bash
npm test
```

---

## Bonus implementados

Además del núcleo obligatorio, hemos implementado las siguientes extensiones:

| Bonus | Dificultad | Descripción |
|-------|:----------:|-------------|
| Historial de combates | :star::star: | Cada combate se persiste en `combates.txt` y se puede consultar con `GET /combates` |
| Clase abstracta `BasePersonaje` | :star::star::star: | Todas las subclases extienden `BasePersonaje`, que lanza error si `habilidadEspecial()` no está implementada |
| Tests con Jest | :star::star::star::star: | Suite de tests unitarios para las clases de dominio y sus habilidades especiales |
| Interfaz web | :star::star::star::star::star: | Aplicación web completa servida por Express con diseño medieval, sprites SVG únicos por especie y categoría, y log de combate animado |

---

## Interfaz de usuario

La interfaz está disponible directamente en `http://localhost:3000` sin configuración adicional. Fue generada con **Claude (IA de Anthropic)** e integrada como fichero estático servido por Express.

Incluye tres secciones:

- **Héroes** — galería de personajes con sprites SVG únicos para cada combinación de especie y categoría, registro de victorias/derrotas y botón de eliminación
- **Crear** — formulario con selects de especie y categoría, previsualización de stats en tiempo real y opción de aleatorizar todos los campos
- **Arena** — selección de dos combatientes, barras de vida animadas y log de combate que se va mostrando turno a turno

---

## División del trabajo

<!-- Completar o ajustar si el reparto fue diferente en algún punto -->

| Integrante | Equipo | Responsabilidad | Archivos principales |
|------------|--------|-----------------|----------------------|
| Aday | Dominio | Clases, herencia y motor de combate | `src/classes/` |
| Daniel | Dominio | Clases, herencia y motor de combate | `src/classes/` |
| Sindy | API | Rutas, controladores y middleware | `src/routes/`, `src/controllers/`, `src/middleware/` |
| Marcos | API | Rutas, controladores y middleware | `src/routes/`, `src/controllers/`, `src/middleware/` |
| Damian | Datos e integración | Servicios, persistencia y ensamblado | `src/services/`, `index.js` |
| Denise | Datos e integración | Servicios, persistencia y ensamblado | `src/services/`, `index.js` |

---


## Equipo — Grupo 2

Proyecto desarrollado durante la **semana 6** del Bootcamp Full Stack de **IronHack**.

| GitHub |
|--------|
| [@Adayperez8](https://github.com/Adayperez8) |
| [@Daniel-kripta](https://github.com/Daniel-kripta) |
| [@Sindy138](https://github.com/Sindy138) |
| [@MARCOMON94](https://github.com/MARCOMON94) |
| [@MoaresJobs](https://github.com/MoaresJobs) |
| [@karecal](https://github.com/karecal) |
