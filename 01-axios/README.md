# 01 · AXIOS — API REST con Node.js, Axios y Sequelize

## Día 1 · 5 horas

### Objetivo del día
Crear una API REST "Hola Mundo" usando Node.js con el módulo nativo `http`, utilizar **Axios** como cliente HTTP para consumir servicios externos, y conectar la aplicación a **PostgreSQL** usando **Sequelize** como ORM.

> **¿Por qué este orden?** Axios es una librería para hacer peticiones HTTP (cliente), no un framework de servidor. Aprenderla aquí te da la base para entender cómo tus futuros servicios se van a comunicar entre sí antes de introducir Express.

---

## Contenidos

| # | Ejercicio | Tiempo estimado |
|---|-----------|-----------------|
| 1 | Setup del proyecto e instalación de dependencias | 0h 30min |
| 2 | Servidor HTTP nativo con Node.js + endpoint "Hola Mundo" | 1h |
| 3 | Usar Axios para consumir una API externa desde el servidor | 1h 30min |
| 4 | Conectar PostgreSQL con Sequelize y definir un modelo | 1h 30min |
| 5 | Endpoint que guarda y lee datos desde la base de datos | 0h 30min |

---

## Ejercicio 1 · Setup del proyecto (0h 30min)

### Estructura de carpetas esperada
```
01-axios-api/
├── src/
│   ├── server.js
│   ├── database.js
│   └── models/
│       └── Saludo.js
├── .env
├── package.json
└── README.md
```

### Comandos de inicialización
```bash
mkdir 01-axios-api && cd 01-axios-api
npm init -y
npm install axios sequelize pg pg-hstore dotenv
```

### Archivo `.env`
```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=axios_db
DB_USER=tu_usuario
DB_PASSWORD=tu_contraseña
PORT=3001
```

---

## Ejercicio 2 · Servidor HTTP nativo + endpoint "Hola Mundo" (1h)

### `src/server.js`
```javascript
const http = require('http');
const { URL } = require('url');
require('dotenv').config();

const PORT = process.env.PORT || 3001;

const server = http.createServer(async (req, res) => {
  const url = new URL(req.url, `http://localhost:${PORT}`);

  res.setHeader('Content-Type', 'application/json');

  if (req.method === 'GET' && url.pathname === '/') {
    res.writeHead(200);
    res.end(JSON.stringify({ mensaje: 'Hola Mundo desde Node.js + Axios' }));
    return;
  }

  res.writeHead(404);
  res.end(JSON.stringify({ error: 'Ruta no encontrada' }));
});

server.listen(PORT, () => {
  console.log(`Servidor corriendo en http://localhost:${PORT}`);
});
```

### Prueba
```bash
node src/server.js
curl http://localhost:3001/
# Resultado esperado: {"mensaje":"Hola Mundo desde Node.js + Axios"}
```

---

## Ejercicio 3 · Usar Axios para consumir una API externa (1h 30min)

En este ejercicio el servidor recibe un request y usa Axios para consultar una API pública y devolver el resultado.

### Agregar en `src/server.js`
```javascript
const axios = require('axios');

// Dentro del createServer, agrega esta ruta:
if (req.method === 'GET' && url.pathname === '/chiste') {
  try {
    const respuesta = await axios.get('https://official-joke-api.appspot.com/random_joke');
    res.writeHead(200);
    res.end(JSON.stringify({
      mensaje: 'Chiste obtenido con Axios',
      data: respuesta.data,
    }));
  } catch (error) {
    res.writeHead(500);
    res.end(JSON.stringify({ error: 'Error al consultar la API externa' }));
  }
  return;
}
```

### Conceptos clave de Axios a practicar
```javascript
// GET simple
const { data } = await axios.get('https://api.ejemplo.com/recurso');

// GET con parámetros
const { data } = await axios.get('https://api.ejemplo.com/recurso', {
  params: { id: 1 },
});

// POST con body
const { data } = await axios.post('https://api.ejemplo.com/recurso', {
  nombre: 'test',
});

// Manejo de errores con axios
try {
  const { data } = await axios.get('https://api.ejemplo.com/recurso');
} catch (error) {
  if (error.response) {
    // El servidor respondió con un status fuera del rango 2xx
    console.error('Status:', error.response.status);
  } else if (error.request) {
    // La petición fue hecha pero no hubo respuesta
    console.error('Sin respuesta del servidor');
  }
}
```

---

## Ejercicio 4 · Conectar PostgreSQL con Sequelize (1h 30min)

### `src/database.js`
```javascript
const { Sequelize } = require('sequelize');
require('dotenv').config();

const sequelize = new Sequelize(
  process.env.DB_NAME,
  process.env.DB_USER,
  process.env.DB_PASSWORD,
  {
    host: process.env.DB_HOST,
    port: process.env.DB_PORT,
    dialect: 'postgres',
    logging: false,
  }
);

const conectar = async () => {
  await sequelize.authenticate();
  console.log('Conexión a PostgreSQL establecida con Sequelize');
  await sequelize.sync({ alter: true });
  console.log('Modelos sincronizados');
};

module.exports = { sequelize, conectar };
```

### `src/models/Saludo.js`
```javascript
const { DataTypes } = require('sequelize');
const { sequelize } = require('../database');

const Saludo = sequelize.define('Saludo', {
  id: {
    type: DataTypes.INTEGER,
    autoIncrement: true,
    primaryKey: true,
  },
  mensaje: {
    type: DataTypes.STRING,
    allowNull: false,
  },
  createdAt: {
    type: DataTypes.DATE,
    defaultValue: DataTypes.NOW,
  },
}, {
  tableName: 'saludos',
  timestamps: false,
});

module.exports = Saludo;
```

---

## Ejercicio 5 · Endpoint que lee y guarda en la base de datos (0h 30min)

### Actualizar `src/server.js` — integración completa
```javascript
const http = require('http');
const { URL } = require('url');
const axios = require('axios');
const { conectar } = require('./database');
const Saludo = require('./models/Saludo');
require('dotenv').config();

const PORT = process.env.PORT || 3001;

const server = http.createServer(async (req, res) => {
  const url = new URL(req.url, `http://localhost:${PORT}`);
  res.setHeader('Content-Type', 'application/json');

  // GET / — Hola Mundo y guarda el saludo en la BD
  if (req.method === 'GET' && url.pathname === '/') {
    const saludo = await Saludo.create({ mensaje: 'Hola Mundo desde Axios + Sequelize' });
    res.writeHead(200);
    res.end(JSON.stringify({ mensaje: saludo.mensaje, id: saludo.id }));
    return;
  }

  // GET /saludos — Lista todos los saludos guardados
  if (req.method === 'GET' && url.pathname === '/saludos') {
    const saludos = await Saludo.findAll();
    res.writeHead(200);
    res.end(JSON.stringify(saludos));
    return;
  }

  // GET /chiste — Consume API externa con Axios
  if (req.method === 'GET' && url.pathname === '/chiste') {
    const { data } = await axios.get('https://official-joke-api.appspot.com/random_joke');
    res.writeHead(200);
    res.end(JSON.stringify({ fuente: 'API externa vía Axios', data }));
    return;
  }

  res.writeHead(404);
  res.end(JSON.stringify({ error: 'Ruta no encontrada' }));
});

// Iniciar servidor sólo después de conectar la BD
conectar().then(() => {
  server.listen(PORT, () => {
    console.log(`Servidor corriendo en http://localhost:${PORT}`);
  });
});
```

### Pruebas finales
```bash
# Hola Mundo y guardar en BD
curl http://localhost:3001/

# Listar todos los saludos
curl http://localhost:3001/saludos

# Consumir API externa con Axios
curl http://localhost:3001/chiste
```

---

## Diferencias clave: Sequelize vs TypeORM

| Característica | Sequelize | TypeORM |
|----------------|-----------|---------|
| Lenguaje base | JavaScript / TypeScript | TypeScript (nativo) |
| Definición de modelos | `sequelize.define()` o clases | Decoradores (`@Entity`, `@Column`) |
| Migraciones | `sequelize-cli` | `typeorm migration:run` |
| Relaciones | `hasMany`, `belongsTo` | `@OneToMany`, `@ManyToOne` |
| Ecosistema | Más antiguo, amplio soporte | Popular en NestJS |

---

## Resultado esperado del Día 1
- [ ] Servidor HTTP corriendo en `localhost:3001`
- [ ] Endpoint `GET /` devuelve "Hola Mundo" y guarda el saludo en PostgreSQL
- [ ] Endpoint `GET /saludos` lista todos los saludos desde la BD
- [ ] Endpoint `GET /chiste` usa Axios para consumir una API externa

---

## Referencias y Videos

| Tema | Recurso |
|------|---------|
| Axios - crash course | [Traversy Media — Axios Crash Course](https://www.youtube.com/results?search_query=axios+crash+course+traversy+media) |
| Axios - documentación oficial | [axios-http.com/docs](https://axios-http.com/docs/intro) |
| Sequelize con PostgreSQL | [Sequelize + Postgres Tutorial](https://www.youtube.com/results?search_query=sequelize+postgresql+node+js+tutorial) |
| Node.js HTTP module | [Node.js HTTP Module Tutorial](https://www.youtube.com/results?search_query=node+js+http+module+server+tutorial) |
| Sequelize - docs oficiales | [sequelize.org/docs](https://sequelize.org/docs/v6/) |

---

← [Volver al plan general](../README.md) · [Siguiente: EXPRESS →](../02-express/)
