# sistema-citas-redis
[test_api.py](https://github.com/user-attachments/files/26734891/test_api.py)
from fastapi import FastAPI
import redis

app = FastAPI()

# conexión a Redis
r = redis.Redis(host='localhost', port=6379, decode_responses=True)

# =========================
# CREAR CITA (LOCK)
# =========================
@app.get("/crear_cita")
def crear_cita():
    lock = r.set("cita_10am", "ocupado", nx=True, ex=30)

    if lock:
        return {"mensaje": "Cita creada"}
    else:
        return {"error": "Cita ya reservada"}

# =========================
# VER CITA
# =========================
@app.get("/ver_cita")
def ver_cita():
    estado = r.get("cita_10am")

    if estado:
        return {"estado": estado}
    else:
        return {"mensaje": "No hay cita reservada"}

# =========================
# CANCELAR CITA
# =========================
@app.get("/cancelar_cita")
def cancelar_cita():
    estado = r.get("cita_10am")

    if estado:
        r.delete("cita_10am")
        return {"mensaje": "Cita cancelada"}
    else:
        return {"error": "No hay cita para cancelar"}
