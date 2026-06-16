# 04 · PYTHON — Sintaxis, OOP y API REST con FastAPI

## Días 5, 6 y 7 (primeras 4h) · 14 horas

### Objetivo de los tres días
Aprender Python desde cero: primero la sintaxis funcional (variables, tipos, control de flujo, funciones), luego orientación a objetos, y finalmente construir una API REST "Hola Mundo" con **FastAPI** conectada a **PostgreSQL** usando **SQLAlchemy**.

> **Nota para el programador:** Viniendo de TypeScript/NestJS la sintaxis de Python puede sentirse extraña al principio (indentación significativa, sin llaves, tipado opcional), pero los conceptos son los mismos. Aprovecha ese conocimiento de OOP y piensa en términos de "¿cómo se hace lo mismo en Python?".

---

## Contenidos

### Día 5 · Sintaxis básica (5h)
| # | Ejercicio | Tiempo estimado |
|---|-----------|-----------------|
| 1 | Instalación y configuración del entorno Python | 0h 30min |
| 2 | Variables, tipos de datos y operadores | 1h |
| 3 | Estructuras de control: if, for, while | 1h |
| 4 | Funciones, parámetros y módulos | 1h 30min |
| 5 | Estructuras de datos: listas, diccionarios, tuplas, sets | 1h |

### Día 6 · Orientación a Objetos (5h)
| # | Ejercicio | Tiempo estimado |
|---|-----------|-----------------|
| 6 | Clases, atributos e instancias | 1h 30min |
| 7 | Herencia y polimorfismo | 1h 30min |
| 8 | Métodos especiales (`__init__`, `__str__`, `__repr__`) | 1h |
| 9 | Decoradores y propiedades | 1h |

### Día 7 · FastAPI (primeras 4h)
| # | Ejercicio | Tiempo estimado |
|---|-----------|-----------------|
| 10 | Setup de FastAPI y primer endpoint | 1h |
| 11 | CRUD endpoints con validación (Pydantic) | 1h 30min |
| 12 | Conectar FastAPI a PostgreSQL con SQLAlchemy | 1h 30min |

---

## Día 5

## Ejercicio 1 · Instalación y entorno (0h 30min)

```bash
# Verificar instalación
python3 --version  # Necesitas Python 3.10+

# Crear entorno virtual (buena práctica)
python3 -m venv venv
source venv/bin/activate   # macOS/Linux
# venv\Scripts\activate    # Windows

# Instalar herramientas básicas
pip install ipython   # REPL interactivo enriquecido
```

### Primer programa: `hola_mundo.py`
```python
# En Python no hay punto y coma obligatorio
# La indentación es la estructura — no las llaves {}

print("Hola Mundo desde Python")

nombre = "Programador"
print(f"Hola, {nombre}!")   # f-strings (similar a template literals de JS)
```

```bash
python3 hola_mundo.py
```

---

## Ejercicio 2 · Variables, tipos y operadores (1h)

### `dia5/02_variables.py`
```python
# ── Tipos básicos ──────────────────────────────────────────────────────────

entero: int = 42
flotante: float = 3.14
texto: str = "Hola"
booleano: bool = True
nulo = None          # Equivalente a null/undefined en JS

# Tipado opcional (como TypeScript pero sin errores en runtime)
def sumar(a: int, b: int) -> int:
    return a + b

# ── Strings ───────────────────────────────────────────────────────────────

nombre = "María"
apellido = "González"
completo = f"{nombre} {apellido}"          # f-string
mayusculas = nombre.upper()                # "MARÍA"
minusculas = nombre.lower()                # "maría"
longitud = len(nombre)                     # 5
contiene = "ar" in nombre                  # True
reemplazar = nombre.replace("a", "o")      # "Morío"

# ── Operadores ────────────────────────────────────────────────────────────

# Aritméticos
suma = 10 + 3        # 13
division = 10 / 3    # 3.333... (siempre float en Python 3)
division_entera = 10 // 3  # 3
modulo = 10 % 3      # 1
potencia = 2 ** 10   # 1024

# Comparación (igual que JS pero sin ===)
igual = (5 == 5)     # True  — Python no tiene ===
diferente = (5 != 3) # True

# Lógicos
y = True and False   # and (&&)
o = True or False    # or  (||)
no = not True        # not (!)

print(f"Suma: {suma}, División: {division}, Potencia: {potencia}")
```

---

## Ejercicio 3 · Estructuras de control (1h)

### `dia5/03_control.py`
```python
# ── if / elif / else ───────────────────────────────────────────────────────

temperatura = 25

if temperatura > 30:
    print("Hace calor")
elif temperatura > 20:
    print("Temperatura agradable")
else:
    print("Hace frío")

# Ternario (equivalente a condition ? a : b en JS)
mensaje = "calor" if temperatura > 25 else "frío"

# ── for ────────────────────────────────────────────────────────────────────

frutas = ["manzana", "banana", "naranja"]

for fruta in frutas:
    print(f"Fruta: {fruta}")

# for con range (equivalente a for i = 0; i < 5; i++)
for i in range(5):
    print(i)   # 0, 1, 2, 3, 4

# for con enumerate (obtener índice y valor)
for indice, fruta in enumerate(frutas):
    print(f"{indice}: {fruta}")

# ── while ──────────────────────────────────────────────────────────────────

contador = 0
while contador < 3:
    print(f"Contador: {contador}")
    contador += 1   # Python no tiene ++

# ── List comprehensions (muy pythónico) ────────────────────────────────────

# Equivalente a frutas.map(f => f.upper())
mayusculas = [f.upper() for f in frutas]

# Equivalente a frutas.filter(f => f.startsWith("b"))
con_b = [f for f in frutas if f.startswith("b")]

numeros_pares = [n for n in range(20) if n % 2 == 0]
print(numeros_pares)   # [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]
```

---

## Ejercicio 4 · Funciones y módulos (1h 30min)

### `dia5/04_funciones.py`
```python
# ── Funciones básicas ──────────────────────────────────────────────────────

def saludar(nombre: str, saludo: str = "Hola") -> str:
    """Genera un saludo personalizado. (docstring)"""
    return f"{saludo}, {nombre}!"

print(saludar("María"))              # "Hola, María!"
print(saludar("Juan", "Buenas"))     # "Buenas, Juan!"

# ── *args y **kwargs (similar a rest y spread) ─────────────────────────────

def sumar_todos(*numeros):
    return sum(numeros)

print(sumar_todos(1, 2, 3, 4))   # 10

def crear_usuario(**datos):
    return datos

usuario = crear_usuario(nombre="Ana", email="ana@test.com", rol="admin")
print(usuario)   # {'nombre': 'Ana', 'email': 'ana@test.com', 'rol': 'admin'}

# ── Funciones lambda (arrow functions) ────────────────────────────────────

doblar = lambda x: x * 2
print(doblar(5))   # 10

# Usadas con map y filter
numeros = [1, 2, 3, 4, 5]
dobles = list(map(lambda x: x * 2, numeros))
pares = list(filter(lambda x: x % 2 == 0, numeros))

# ── Importar módulos ───────────────────────────────────────────────────────
import math
import os
from datetime import datetime, date

print(math.sqrt(16))          # 4.0
print(datetime.now())         # Fecha y hora actual
print(os.getcwd())            # Directorio actual
```

### `dia5/utilidades.py` — crear módulo propio
```python
def formatear_nombre(nombre: str) -> str:
    return nombre.strip().title()

def calcular_edad(anio_nacimiento: int) -> int:
    from datetime import datetime
    return datetime.now().year - anio_nacimiento
```

### `dia5/usar_modulo.py`
```python
from utilidades import formatear_nombre, calcular_edad

print(formatear_nombre("  ana GONZÁLEZ  "))  # "Ana González"
print(calcular_edad(1990))                   # 35 (o la edad actual)
```

---

## Ejercicio 5 · Estructuras de datos (1h)

### `dia5/05_estructuras.py`
```python
# ── Listas (como arrays en JS) ─────────────────────────────────────────────

lista = [1, 2, 3, 4, 5]
lista.append(6)          # [1, 2, 3, 4, 5, 6]
lista.pop()              # Elimina y devuelve el último: 6
lista.insert(0, 0)       # [0, 1, 2, 3, 4, 5]
lista.sort()             # Ordena in-place
ordenada = sorted(lista) # Devuelve nueva lista ordenada
sliced = lista[1:4]      # [1, 2, 3] — slicing

# ── Diccionarios (como objetos/Maps en JS) ─────────────────────────────────

usuario = {
    "nombre": "Ana",
    "email": "ana@test.com",
    "edad": 30,
}

print(usuario["nombre"])              # "Ana"
print(usuario.get("telefono", "N/A")) # "N/A" — sin KeyError
usuario["rol"] = "admin"              # Agregar clave

# Iterar
for clave, valor in usuario.items():
    print(f"{clave}: {valor}")

# ── Tuplas (inmutables) ────────────────────────────────────────────────────

coordenadas = (40.7128, -74.0060)   # Lat, Lng — no se puede modificar
lat, lng = coordenadas              # Destructuring

# ── Sets (valores únicos) ──────────────────────────────────────────────────

roles = {"admin", "user", "moderator", "admin"}  # {"admin", "user", "moderator"}
roles.add("superadmin")
roles.discard("moderator")
```

---

## Día 6

## Ejercicio 6 · Clases y objetos (1h 30min)

### `dia6/06_clases.py`
```python
from datetime import datetime

class Usuario:
    # Variable de clase (compartida por todas las instancias)
    total_usuarios: int = 0

    def __init__(self, nombre: str, email: str, edad: int):
        # Variables de instancia
        self.nombre = nombre
        self.email = email
        self.edad = edad
        self.activo = True
        self.creado_en = datetime.now()
        Usuario.total_usuarios += 1

    def saludar(self) -> str:
        return f"Hola, soy {self.nombre} ({self.email})"

    def desactivar(self):
        self.activo = False

    def __str__(self) -> str:
        return f"Usuario({self.nombre}, {self.email})"

    def __repr__(self) -> str:
        return f"Usuario(nombre={self.nombre!r}, email={self.email!r})"


# Crear instancias
user1 = Usuario("Ana", "ana@test.com", 30)
user2 = Usuario("Carlos", "carlos@test.com", 25)

print(user1.saludar())         # "Hola, soy Ana (ana@test.com)"
print(str(user1))              # "Usuario(Ana, ana@test.com)"
print(Usuario.total_usuarios)  # 2
```

---

## Ejercicio 7 · Herencia y polimorfismo (1h 30min)

### `dia6/07_herencia.py`
```python
class Persona:
    def __init__(self, nombre: str, email: str):
        self.nombre = nombre
        self.email = email

    def presentarse(self) -> str:
        return f"Soy {self.nombre}"

    def __str__(self):
        return f"Persona({self.nombre})"


class Empleado(Persona):
    def __init__(self, nombre: str, email: str, cargo: str, salario: float):
        super().__init__(nombre, email)   # Llama al __init__ del padre
        self.cargo = cargo
        self.salario = salario

    # Override del método padre (polimorfismo)
    def presentarse(self) -> str:
        return f"Soy {self.nombre}, {self.cargo}"

    def aumentar_salario(self, porcentaje: float):
        self.salario *= (1 + porcentaje / 100)


class Admin(Empleado):
    def __init__(self, nombre: str, email: str):
        super().__init__(nombre, email, "Administrador", 5000)
        self.permisos = ["crear", "editar", "eliminar"]

    def tiene_permiso(self, accion: str) -> bool:
        return accion in self.permisos


# ── Uso ────────────────────────────────────────────────────────────────────

emp = Empleado("María", "maria@test.com", "Desarrolladora", 3000)
admin = Admin("Carlos", "carlos@test.com")

print(emp.presentarse())          # "Soy María, Desarrolladora"
print(admin.presentarse())        # "Soy Carlos, Administrador"
print(admin.tiene_permiso("eliminar"))   # True

# isinstance (como instanceof en JS)
print(isinstance(admin, Empleado))  # True (hereda de Empleado)
print(isinstance(admin, Persona))   # True (hereda de Persona)
```

---

## Ejercicio 8 · Métodos especiales (1h)

### `dia6/08_metodos_especiales.py`
```python
class Carrito:
    def __init__(self):
        self._items: list = []

    def agregar(self, producto: str, precio: float):
        self._items.append({"producto": producto, "precio": precio})

    def __len__(self) -> int:
        return len(self._items)

    def __str__(self) -> str:
        return f"Carrito con {len(self)} item(s)"

    def __repr__(self) -> str:
        return f"Carrito(items={self._items!r})"

    def __iter__(self):
        return iter(self._items)

    def __contains__(self, producto: str) -> bool:
        return any(item["producto"] == producto for item in self._items)

    @property
    def total(self) -> float:
        return sum(item["precio"] for item in self._items)


carrito = Carrito()
carrito.agregar("Laptop", 999.99)
carrito.agregar("Mouse", 29.99)

print(len(carrito))        # 2
print(str(carrito))        # "Carrito con 2 item(s)"
print(carrito.total)       # 1029.98
print("Laptop" in carrito) # True

for item in carrito:       # Iterable
    print(item)
```

---

## Ejercicio 9 · Decoradores y propiedades (1h)

### `dia6/09_decoradores.py`
```python
import functools
import time

# ── @property — getters y setters ─────────────────────────────────────────

class Temperatura:
    def __init__(self, celsius: float):
        self._celsius = celsius

    @property
    def celsius(self) -> float:
        return self._celsius

    @celsius.setter
    def celsius(self, valor: float):
        if valor < -273.15:
            raise ValueError("Temperatura por debajo del cero absoluto")
        self._celsius = valor

    @property
    def fahrenheit(self) -> float:
        return self._celsius * 9/5 + 32


temp = Temperatura(100)
print(temp.fahrenheit)   # 212.0
temp.celsius = 25
print(temp.celsius)      # 25


# ── Decoradores personalizados ─────────────────────────────────────────────

def cronometrar(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        inicio = time.time()
        resultado = func(*args, **kwargs)
        fin = time.time()
        print(f"{func.__name__} tardó {fin - inicio:.4f}s")
        return resultado
    return wrapper


def requiere_autenticacion(func):
    @functools.wraps(func)
    def wrapper(usuario, *args, **kwargs):
        if not usuario.get("autenticado"):
            raise PermissionError("Usuario no autenticado")
        return func(usuario, *args, **kwargs)
    return wrapper


@cronometrar
def operacion_lenta():
    total = sum(range(1_000_000))
    return total


@requiere_autenticacion
def datos_privados(usuario):
    return f"Datos de {usuario['nombre']}"


operacion_lenta()
print(datos_privados({"nombre": "Ana", "autenticado": True}))
```

---

## Día 7 (primeras 4 horas)

## Ejercicio 10 · Setup de FastAPI + "Hola Mundo" (1h)

```bash
mkdir 04-python-api && cd 04-python-api
python3 -m venv venv
source venv/bin/activate
pip install fastapi uvicorn[standard] psycopg2-binary sqlalchemy python-dotenv
```

### Estructura esperada
```
04-python-api/
├── main.py
├── database.py
├── models.py
├── schemas.py
├── routers/
│   └── saludos.py
├── .env
└── requirements.txt
```

### `main.py`
```python
from fastapi import FastAPI

app = FastAPI(
    title="Python API - Hola Mundo",
    description="API REST construida con FastAPI",
    version="1.0.0"
)


@app.get("/")
def raiz():
    return {"mensaje": "Hola Mundo desde FastAPI + Python"}


@app.get("/salud")
def estado():
    return {"estado": "ok", "servicio": "python-api"}
```

### Ejecutar y probar
```bash
uvicorn main:app --reload --port 3004

# Probar endpoint
curl http://localhost:3004/

# FastAPI genera documentación automática (como Swagger)
# Abrir en navegador: http://localhost:3004/docs
```

---

## Ejercicio 11 · CRUD con Pydantic (1h 30min)

### `.env`
```env
DATABASE_URL=postgresql://usuario:contraseña@localhost:5432/python_db
PORT=3004
```

### `schemas.py` — Validación con Pydantic (equivalente a class-validator en NestJS)
```python
from pydantic import BaseModel, EmailStr, field_validator
from typing import Optional
from datetime import datetime


class SaludoBase(BaseModel):
    mensaje: str
    autor: Optional[str] = None


class SaludoCreate(SaludoBase):
    @field_validator("mensaje")
    @classmethod
    def mensaje_no_vacio(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("El mensaje no puede estar vacío")
        return v.strip()


class SaludoResponse(SaludoBase):
    id: int
    creado_en: datetime

    class Config:
        from_attributes = True  # Permite convertir desde modelos SQLAlchemy
```

---

## Ejercicio 12 · Conectar a PostgreSQL con SQLAlchemy (1h 30min)

### `database.py`
```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, DeclarativeBase
from dotenv import load_dotenv
import os

load_dotenv()

DATABASE_URL = os.getenv("DATABASE_URL")

engine = create_engine(DATABASE_URL)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)


class Base(DeclarativeBase):
    pass


def get_db():
    """Dependency injection de la sesión de BD (como en NestJS)."""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

### `models.py`
```python
from sqlalchemy import Column, Integer, String, DateTime, func
from database import Base


class Saludo(Base):
    __tablename__ = "saludos"

    id = Column(Integer, primary_key=True, index=True)
    mensaje = Column(String(255), nullable=False)
    autor = Column(String(100), nullable=True)
    creado_en = Column(DateTime(timezone=True), server_default=func.now())
```

### `routers/saludos.py`
```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session
from database import get_db
from models import Saludo
from schemas import SaludoCreate, SaludoResponse
from typing import List

router = APIRouter(prefix="/saludos", tags=["Saludos"])


@router.get("/", response_model=List[SaludoResponse])
def listar_saludos(db: Session = Depends(get_db)):
    return db.query(Saludo).order_by(Saludo.creado_en.desc()).all()


@router.get("/{saludo_id}", response_model=SaludoResponse)
def obtener_saludo(saludo_id: int, db: Session = Depends(get_db)):
    saludo = db.query(Saludo).filter(Saludo.id == saludo_id).first()
    if not saludo:
        raise HTTPException(status_code=404, detail="Saludo no encontrado")
    return saludo


@router.post("/", response_model=SaludoResponse, status_code=status.HTTP_201_CREATED)
def crear_saludo(datos: SaludoCreate, db: Session = Depends(get_db)):
    saludo = Saludo(**datos.model_dump())
    db.add(saludo)
    db.commit()
    db.refresh(saludo)
    return saludo


@router.delete("/{saludo_id}", status_code=status.HTTP_204_NO_CONTENT)
def eliminar_saludo(saludo_id: int, db: Session = Depends(get_db)):
    saludo = db.query(Saludo).filter(Saludo.id == saludo_id).first()
    if not saludo:
        raise HTTPException(status_code=404, detail="Saludo no encontrado")
    db.delete(saludo)
    db.commit()
```

### Actualizar `main.py` con BD y router
```python
from fastapi import FastAPI
from database import engine, Base
from routers import saludos

Base.metadata.create_all(bind=engine)   # Crea tablas automáticamente

app = FastAPI(title="Python API - Hola Mundo", version="1.0.0")

app.include_router(saludos.router)

@app.get("/")
def raiz():
    return {"mensaje": "Hola Mundo desde FastAPI + SQLAlchemy + PostgreSQL"}
```

### Pruebas
```bash
# Hola Mundo
curl http://localhost:3004/

# Crear saludo
curl -X POST http://localhost:3004/saludos \
  -H "Content-Type: application/json" \
  -d '{"mensaje": "Hola desde Python!", "autor": "FastAPI"}'

# Listar
curl http://localhost:3004/saludos

# Documentación interactiva (Swagger)
open http://localhost:3004/docs
```

---

## Comparativa: Python vs TypeScript/NestJS

| Concepto | TypeScript/NestJS | Python/FastAPI |
|----------|-------------------|----------------|
| Tipado | Estático (compile-time) | Opcional (runtime hints) |
| Validación DTOs | `class-validator` decoradores | `Pydantic` BaseModel |
| ORM | TypeORM decoradores | SQLAlchemy (más explícito) |
| Inyección dependencias | `@Injectable()` | `Depends()` |
| Módulos | `@Module()` | Routers (`APIRouter`) |
| Docs automáticas | Swagger via `@nestjs/swagger` | Swagger nativo en FastAPI |
| Async | `async/await` nativo | `async/await` nativo |
| Package manager | npm/yarn | pip |

---

## Resultado esperado de los Días 5, 6 y parte del 7
- [ ] Ejercicios de sintaxis básica ejecutados y comprendidos
- [ ] Ejercicios de OOP implementados y comprendidos
- [ ] API FastAPI corriendo en `localhost:3004`
- [ ] CRUD de saludos con validación Pydantic
- [ ] Conectada a PostgreSQL con SQLAlchemy

---

## Referencias y Videos

| Tema | Recurso |
|------|---------|
| Python para principiantes (completo) | [Python Tutorial — Programming with Mosh](https://www.youtube.com/results?search_query=python+tutorial+for+beginners+programming+with+mosh) |
| Python en español (desde cero) | [Python desde cero — HolaMundo](https://www.youtube.com/results?search_query=python+desde+cero+hola+mundo+fazt) |
| OOP en Python | [Python OOP Tutorial — Corey Schafer](https://www.youtube.com/results?search_query=python+object+oriented+programming+corey+schafer) |
| FastAPI crash course | [FastAPI Tutorial — Traversy Media](https://www.youtube.com/results?search_query=fastapi+crash+course+traversy+media) |
| FastAPI + SQLAlchemy + PostgreSQL | [FastAPI SQLAlchemy PostgreSQL Tutorial](https://www.youtube.com/results?search_query=fastapi+sqlalchemy+postgresql+tutorial) |
| FastAPI docs oficiales | [fastapi.tiangolo.com](https://fastapi.tiangolo.com/) |
| SQLAlchemy docs | [docs.sqlalchemy.org](https://docs.sqlalchemy.org/en/20/) |

---

← [Anterior: NEST JS](../03-nestjs/) · [Volver al plan general](../README.md) · [Siguiente: MICROSERVICIOS →](../05-microservices/)
