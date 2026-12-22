<div align="center">

<img src="docs/assets/banner.svg" alt="OOP · Python" width="100%">

### Mis trabajos del curso de Python y programación orientada a objetos (2024)

![Estado](https://img.shields.io/badge/estado-terminado_2024-6e7781?style=for-the-badge)
![Python](https://img.shields.io/badge/python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyQt6](https://img.shields.io/badge/GUI-PyQt6-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

---

## 📑 Índice
- [Qué es](#-qué-es)
- [Recorrido del curso](#-recorrido-del-curso)
- [Cómo correr algo](#-cómo-correr-algo)
- [Estructura](#-estructura)
- [Para Claude y otras IAs](#-para-claude-y-otras-ias)
- [Licencia](#-licencia)

## 🎯 Qué es
Repositorio de clase: prácticas, ejercicios, exámenes y el proyecto final (un ERP de ventas) del curso de Python orientado a objetos. Último cambio: septiembre de 2024. Se conserva tal cual como archivo de mis trabajos; los `.zip` son las entregas originales.

## 🧭 Recorrido del curso
```mermaid
flowchart LR
  A[01-Basics<br/>sintaxis, Hanoi, logins] --> B[02-POO<br/>clases, PyPet, ERP CSV]
  B --> C[python-class<br/>rutas y archivos]
  C --> D[04-SQLite<br/>.db y .sql]
  D --> E[ERP<br/>proyecto final PyQt6 + SQLite]
```

## 🚀 Cómo correr algo
```bash
python3 "01-Basics/Hanoi_tower/Hanoi_tower.py"   # ejercicios de consola
pip install PyQt6                                 # solo para las apps con ventana
cd ERP && python3 main.py                         # ERP final (usa ERP/erp_sales.db)
```

## 🗂️ Estructura
| Carpeta / archivo | Qué hay |
|---|---|
| `01-Basics/` | Fundamentos: hola mundo, sintaxis, año bisiesto, torre de Hanoi, logins, 14 ejercicios y examen |
| `02-POO/` | Clases y objetos: ejercicios, mascota virtual PyPet, ERP con CSV, examen y solución del 2.º parcial |
| `python-class/` | Material de clase por módulos (básicos, POO, rutas y archivos, SQLite) |
| `04-SQLite/` | Clases 2 a 4 de bases de datos (`.db`, `.sql`, JSON) y actividades extra |
| `ERP/` | Proyecto final: ERP de ventas con PyQt6 y SQLite, con su manual en PDF |
| `Final_exam_Carlos_Escamilla/` | Examen final (app PyQt6); hay una copia idéntica y su `.zip` |
| `Harari/` · `Numerology/` · `Mona/` | Ejercicios sueltos de diccionarios, calculadora de numerología y un `main.py` vacío |
| `*.db` · `*.json` · `*.csv` · `saved_game.txt` (raíz) | Datos que generan o leen los programas |
| `tools/mapa.py` | Genera `MAPA.md` |

## 🤖 Para Claude y otras IAs
Lee `MAPA.md` y `CLAUDE.md` antes de explorar. Es un repo de clase terminado: no reorganices ni borres trabajos.

## 📄 Licencia
Sin licencia: trabajos de clase. © 2024 Carlos Emiliano Escamilla Garibay.
