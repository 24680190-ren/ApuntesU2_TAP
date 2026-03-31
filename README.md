# Unidad 2 Componentes y librerías.  

**Temario:** 

2.1 Definición conceptual de componentes,
paquetes / librerías.

2.2 Uso de librerías proporcionadas por el
lenguaje.

2.3 Creación de componentes (visuales y no
visuales) definidos por el usuario

2.4 Creación y uso de paquetes/librerías
definidas por el usuario.  

# Introducción 

En el desarrollo de software, el uso de componentes y librerías es fundamental para construir aplicaciones de manera eficiente, organizada y reutilizable. Estos elementos permiten a los programadores aprovechar código previamente desarrollado, reducir errores y optimizar el tiempo de trabajo. A lo largo de este temario, se abordarán los conceptos básicos de componentes, paquetes y librerías, así como su importancia dentro de un lenguaje de programación.

Este temario se desarrolla utilizando tecnologías como Flutter y Python, lo que permite comprender tanto el desarrollo de interfaces visuales como la lógica de programación. Además, se analizará el uso de librerías proporcionadas por estos entornos, las cuales ofrecen funcionalidades ya implementadas que facilitan diversas tareas.

También se explorará la creación de componentes tanto visuales como no visuales definidos por el usuario, permitiendo adaptar el software a necesidades específicas. Finalmente, se estudiará cómo crear y utilizar paquetes o librerías propias, promoviendo la reutilización del código y el desarrollo de soluciones más estructuradas y escalables.
 
# 2.1 Definición conceptual de componentes, paquetes / librerías.



En la programación, es importante organizar el código para que sea más fácil de entender, reutilizar y mantener. Para lograr esto, se utilizan conceptos como componentes, librerías y paquetes.

💥 **Componentes**

Los componentes son partes o bloques de un programa que están diseñados para cumplir una función específica de manera independiente. Esto significa que cada componente tiene una responsabilidad clara dentro del sistema.

🧩 __Características principales:__

Son modulares (se pueden separar del resto del programa)
Son reutilizables (se pueden usar varias veces)
Facilitan la organización del código

🧩 __Tipos de componentes:__

✔ Componentes visuales:
Son los que el usuario puede ver e interactuar con en la interfaz gráfica.
Ejemplos en Flet:

+ Botones (ElevatedButton)
+ Textos (Text)
+ Imágenes (Image)
+ Contenedores (Container)

✔ Componentes no visuales:
No se ven, pero realizan tareas importantes dentro del programa.
Ejemplos:

+ Funciones (ej. def suma():)
+ Clases
+ Procesos de cálculo o lógica:
  
```python
def calcular_total(precio, cantidad):
    return precio * cantidad

```

Su principal característica es que son reutilizables, es decir, se pueden usar varias veces sin tener que crearlos de nuevo.

💥 **Librerías**

Las librerías son conjuntos de código que ya fueron creados por otros programadores y que se pueden reutilizar para realizar tareas comunes.

🧩 __¿Para qué sirven?__

+ Evitan tener que programar todo desde cero
+ Aumentan la productividad
+ Reducen errores, ya que son código probado

🧩 __Tipos de librerías:__

✔ Librerías estándar (propias del lenguaje):

+ Ya vienen con Python
+ No necesitan instalación
Ejemplo:

```python
import math
print(math.sqrt(16))
```

✔ Librerías externas:

+ Se instalan adicionalmente
Ejemplo:

```python
import flet
import matplotlib
```


💥 **Paquetes**

Un paquete es una forma de organizar varias librerías o módulos relacionados en una sola estructura.

🧩 __¿Qué contienen?__

+ Múltiples archivos .py (módulos)
+ Funciones, clases y herramientas relacionadas

🧩 __Ejemplo:__

```python
import matplotlib.pyplot as plt
```

Aquí:

matplotlib → es el paquete
pyplot → es un módulo dentro del paquete

🧩 __¿Por qué son importantes?__

Organizan mejor el código
Facilitan el mantenimiento
Permiten trabajar en proyectos grandes

🧩 __Ejemplo conceptual de estructura:__

```python
matplotlib/
 ├── pyplot.py
 ├── colors.py
 ├── axes.py
```
# 2.2Uso de librerías proporcionadas por el lenguaje.

Las librerías proporcionadas por el lenguaje son conjuntos de funciones y herramientas que ya vienen incluidas o disponibles para usarse en un lenguaje de programación como Python. Estas librerías permiten realizar tareas comunes de manera más rápida y eficiente sin necesidad de programarlas desde cero.

🧩 __Para qué se usan las librerías?__

+ Facilitan el desarrollo de programas
+ Ahorran tiempo
+ Reducen errores
+ Permiten agregar funcionalidades avanzadas fácilmente


| **Librería** | **Tipo**        | **¿Para qué sirve?**                                     |
| ------------ | --------------- | -------------------------------------------------------- |
| math         | Python estándar | Realizar operaciones matemáticas (raíz, potencias, etc.) |
| datetime     | Python estándar | Manejo de fechas y horas                                 |
| random       | Python estándar | Generar números aleatorios                               |
| os           | Python estándar | Trabajar con archivos y sistema operativo                |
| json         | Python estándar | Leer y escribir datos en formato JSON                    |
| matplotlib   | Externa         | Crear gráficas (barras, líneas, etc.)                    |
| numpy        | Externa         | Cálculos numéricos avanzados                             |
| pandas       | Externa         | Análisis y manejo de datos                               |
| requests     | Externa         | Hacer solicitudes a internet (APIs)                      |
| tkinter      | Externa         | Crear interfaces gráficas básicas                        |
| flet         | Flet            | Crear interfaces gráficas modernas                       |
| flet_charts  | Flet            | Mostrar gráficas dentro de Flet                          |

# 2.3 Creación de componentes (visuales y no visuales) definidos por el usuario

En el desarrollo de software, además de utilizar componentes ya existentes, es posible crear componentes propios para adaptar el programa a necesidades específicas. Esto permite organizar mejor el código y reutilizarlo en diferentes partes del proyecto.

💥 **Componentes no visuales**

Son aquellos que no se ven en la interfaz, pero realizan operaciones importantes dentro del programa.

🧩 __Ejemplos:__

Funciones
Clases
Procesos lógicos

🧩 __Ejemplo en Python:__

```python
def calcular_descuento(precio, porcentaje):
    return precio - (precio * porcentaje / 100)

resultado = calcular_descuento(100, 20)
print(resultado)
```
💥 **Componentes visuales**

Son aquellos que sí se muestran en la interfaz gráfica y permiten la interacción con el usuario.

En Flet, se pueden crear componentes personalizados usando clases.

🧩 __Ejemplo:__

```python
import flet as ft

class Tarjeta(ft.Container):
    def __init__(self, texto):
        super().__init__()
        self.padding = 10
        self.bgcolor = "white"
        self.content = ft.Text(texto)
```

💥 Ventajas de crear componentes propios
+ Reutilización del código
+ Mejor organización
+ Facilita mantenimiento
+ Permite personalizar la aplicación
+ Reduce duplicación de código
 
# 2.4 Creación y uso de paquetes/librerías definidas por el usuario

Además de utilizar librerías existentes, los programadores pueden crear sus propias librerías o paquetes para organizar mejor su código y reutilizarlo en diferentes proyectos.
💥 **¿Qué es una librería definida por el usuario?**

Es un conjunto de funciones, clases o componentes creados por el programador y guardados en uno o varios archivos para ser reutilizados.

Básicamente, es código propio organizado para usarse varias veces.

💥 **Creación de una librería (módulo)**

En Python, una librería sencilla se crea como un archivo .py.

🧩 __Ejemplo:__

Archivo: operaciones.py

```python
def suma(a, b):
    return a + b

def multiplicar(a, b):
    return a * b
```

💥 **Uso de la librería**

Se importa en otro archivo para utilizar sus funciones.

🧩 __Ejemplo:__

```python
import operaciones

print(operaciones.suma(5, 3))
print(operaciones.multiplicar(4, 2))
```

💥  **Uso de un paquete**

```python
from mi_paquete.operaciones import suma

print(suma(10, 5))
```
💥 Ventajas
+ Reutilización del código
+ Mejor organización
+ Facilita mantenimiento
+ Permite trabajar en proyectos grandes
+ Hace el código más profesional

# Códigos de clase 

**Tienda de tecnologia**

En este código se aplican algunos conceptos de este tema, como el uso de componentes visuales y no visuales.

```python
import flet as ft

# 1. Datos
productos = [
    {"id": 1, "nombre": "Laptop Pro", "desc": "16GB RAM, 512GB SSD.", "precio": 1200.50, "imagen": "laptop.jpg"},
    {"id": 2, "nombre": "Mouse Gamer", "desc": "Sensor óptico 16k DPI.", "precio": 45.99, "imagen": "mouse.jpg"},
    {"id": 3, "nombre": "Teclado Mecánico", "desc": "Switches Red, RGB.", "precio": 85.00, "imagen": "teclado.png"},
    {"id": 4, "nombre": "Monitor 27\"", "desc": "4K Ultra HD, 144Hz.", "precio": 350.00, "imagen": "monitor.png"},
    {"id": 5, "nombre": "Audífonos BT", "desc": "Cancelación de ruido.", "precio": 130.00, "imagen": "audi.png"},
]

# 2. Clase de la Tarjeta 
class ProductCard(ft.Container):
    def __init__(self, producto):
        super().__init__()
        self.width = 250
        self.bgcolor = "white"
        self.border_radius = 15
        self.padding = 15
        self.shadow = ft.BoxShadow(blur_radius=10, color="#20000000")
        self.content = ft.Column(
            horizontal_alignment="center",
            controls=[
                ft.Image(src=f"/{producto['imagen']}", width=180, height=140, fit="contain"),
                ft.Text(producto['nombre'], weight="bold", size=18),
                ft.Text(producto['desc'], size=12, color="grey"),
                ft.Text(f"${producto['precio']}", size=20, weight="bold", color="green"),
                ft.Row(
                    alignment="spaceBetween",
                    controls=[
                        
                        ft.ElevatedButton("Favoritos", bgcolor="red", color="white"),
                        ft.ElevatedButton("Agregar", bgcolor="blue", color="white")
                    ]
                )
            ]
        )

# 3. Interfaz Principal 
def main(page: ft.Page):
    page.title = "Mi Tienda Tech"
    page.scroll = "auto"
    page.bgcolor = "white"  # Color de fondo de la página

    # Layout de productos
    product_layout = ft.Row(
        wrap=True,
        spacing=20,
        run_spacing=20,
        alignment="center",
        controls=[ProductCard(p) for p in productos]
    )

    # Solo agregamos el layout directamente, sin contenedores extra arriba
    page.add(product_layout)

ft.app(target=main, assets_dir="assets")
```

**Graficas:**

En este código se emplean las librerías necesarias para poder crear cuatro tipos de gráficas diferentes.


```python
import matplotlib.pyplot as plt
import flet as ft
import flet_charts as fch
import random

# --- FUNCIONES DE GRÁFICAS ---

def generar_grafica_barras():
    productos = ["A", "B", "C", "D"]
    ventas = [15, 30, 45, 18]
    fig, ax = plt.subplots(figsize=(4, 3))
    ax.bar(productos, ventas, color="skyblue")
    ax.set_title("Ventas por Producto", fontsize=10, weight="bold")
    plt.tight_layout()
    return fig

def generar_grafica_lineas():
    meses = ["Ene", "Feb", "Mar", "Abr", "May"]
    rendimiento = [10, 25, 18, 40, 35]
    fig, ax = plt.subplots(figsize=(4, 3))
    ax.plot(meses, rendimiento, color="orange", marker='o', linewidth=2)
    ax.set_title("Tendencia de Rendimiento", fontsize=10, weight='bold')
    ax.grid(True, linestyle='--', alpha=0.6)
    plt.tight_layout()
    return fig

def generar_grafica_dispersion():
    x = [i for i in range(20)]
    y = [random.randint(18, 50) for i in range(20)]
    fig, ax = plt.subplots(figsize=(4, 3))
    ax.scatter(x, y, color="purple", alpha=0.6, edgecolors="white")
    ax.set_title("Muestreo de Sensores", fontsize=10, weight='bold')
    plt.tight_layout()
    return fig

def generar_grafica_pastel():
    etiquetas = ['Vainilla', 'Chocolate', 'Fresa', 'Limon']
    proporciones = [25, 35, 20, 20]
    colores = ["#f4c8c8","#b4cbe2","#aeedae",'#ffcc99']
    
    fig, ax = plt.subplots(figsize=(4, 3))
    ax.pie(proporciones, labels=etiquetas, autopct='%1.1f%%', 
           startangle=90, colors=colores, textprops={'fontsize': 8})
    ax.set_title("Distribución Regional", fontsize=10, weight='bold')
    plt.tight_layout()
    return fig

# --- APLICACIÓN PRINCIPAL ---

def main(page: ft.Page):
    page.title = "Dashboard TAP Final - 4 Gráficas"
    page.theme_mode = "light"
    page.vertical_alignment = "start"
    page.horizontal_alignment = "start"
    page.padding = 20

    header = ft.Text("Dashboard de Visualización Completo", size=24, weight="bold")

    # GridView con 2 columnas
    tablero = ft.GridView(
        expand=True,
        runs_count=2,
        spacing=20,
        run_spacing=20,
        child_aspect_ratio=1.5,
    )

    # 1. BARRAS
    fig_1 = generar_grafica_barras()
    contenedor_1 = ft.Container(
        content=fch.MatplotlibChart(figure=fig_1), 
        border=ft.border.all(1, "black12"), 
        border_radius=10, padding=5
    )
    plt.close(fig_1)

    # 2. LINEAS
    fig_2 = generar_grafica_lineas()
    contenedor_2 = ft.Container(
        content=fch.MatplotlibChart(figure=fig_2), 
        border=ft.border.all(1, "black12"), 
        border_radius=10, padding=5
    )
    plt.close(fig_2)

    # 3. DISPERSIÓN
    fig_3 = generar_grafica_dispersion()
    contenedor_3 = ft.Container(
        content=fch.MatplotlibChart(figure=fig_3),
        border=ft.border.all(1, "black12"),
        border_radius=10, padding=5
    )
    plt.close(fig_3)

    # 4. PASTEL (Nueva Gráfica)
    fig_4 = generar_grafica_pastel()
    contenedor_4 = ft.Container(
        content=fch.MatplotlibChart(figure=fig_4),
        border=ft.border.all(1, "black12"),
        border_radius=10, padding=5
    )
    plt.close(fig_4)

    # Agregamos los 4 contenedores al tablero
    tablero.controls.extend([contenedor_1, contenedor_2, contenedor_3, contenedor_4])

    page.add(header, ft.Divider(), tablero)

if __name__ == "__main__":
    ft.app(target=main)
```
**Juego**
```python
import flet as ft
import random
import time

def main(page: ft.Page):
    page.title = "Juego Piedra Papel Tijera"
    page.vertical_alignment = ft.MainAxisAlignment.CENTER
    page.horizontal_alignment = ft.CrossAxisAlignment.CENTER
    page.theme_mode = ft.ThemeMode.LIGHT # Para que el pastel resalte bien

    # --- CONFIGURACIÓN DE COLORES ---
    color_letras_botones = "black"
    # Amarillo Pastel Suave
    color_boton_pastel = "#FDFD96" 

    # --- ELEMENTOS DE TEXTO ---
    # Usamos tres etiquetas separadas para controlar mejor el flujo
    mensaje_usuario = ft.Text("", size=20, weight="w500")
    mensaje_maquina = ft.Text("", size=20, weight="w500", color="blue700")
    mensaje_resultado = ft.Text("", size=30, weight="bold")

    def jugar(e):
        # 1. Preparación y Limpieza
        opciones = ["Piedra", "Papel", "Tijera"]
        computadora = random.choice(opciones)
        usuario = e.control.data
        
        mensaje_resultado.value = ""
        mensaje_maquina.value = ""
        # Mostramos tu elección inmediatamente
        mensaje_usuario.value = f"Tú elegiste: {usuario}"
        page.update()
        
        # 2. Efecto de suspenso para la máquina
        time.sleep(0.4)
        mensaje_maquina.value = "La computadora está eligiendo..."
        page.update()
        
        time.sleep(0.8) # Pausa para simular pensamiento
        mensaje_maquina.value = f"La computadora eligió: {computadora}"
        page.update()
        
        time.sleep(0.4)

        # 3. Lógica de victoria
        if usuario == computadora:
            resultado = "¡Es un Empate! 🤝"
        elif (usuario == "Piedra" and computadora == "Tijera") or \
             (usuario == "Papel" and computadora == "Piedra") or \
             (usuario == "Tijera" and computadora == "Papel"):
            resultado = "¡Ganaste! 🏆"
        else:
            resultado = "Perdiste... ❌"

        # 4. Resultado final
        mensaje_resultado.value = resultado
        page.update()

    # Botones con el color amarillo pastel solicitado
    estilo_boton = ft.ButtonStyle(
        color=color_letras_botones, 
        bgcolor=color_boton_pastel,
        shape=ft.RoundedRectangleBorder(radius=10) # Bordes un poco redondeados
    )

    btn_piedra = ft.ElevatedButton("Piedra", on_click=jugar, data="Piedra", style=estilo_boton)
    btn_papel = ft.ElevatedButton("Papel", on_click=jugar, data="Papel", style=estilo_boton)
    btn_tijera = ft.ElevatedButton("Tijera", on_click=jugar, data="Tijera", style=estilo_boton)

    # --- DISEÑO DE LA PÁGINA ---
    page.add(
        ft.Text("Piedra, Papel o Tijera", size=32, weight="bold"),
        ft.Divider(height=20, color="transparent"),
        ft.Row(
            [btn_piedra, btn_papel, btn_tijera],
            alignment=ft.MainAxisAlignment.CENTER
        ),
        ft.Divider(height=40, color="transparent"),
        # Contenedor de mensajes para que no se muevan de lugar
        ft.Column(
            [
                mensaje_usuario,
                mensaje_maquina,
                ft.Divider(height=10, color="transparent"),
                mensaje_resultado
            ],
            horizontal_alignment=ft.CrossAxisAlignment.CENTER
        )
    )

if __name__ == "__main__":
    ft.app(target=main)
```
# Bibliográfias
1. La biblioteca estándar de Python. (s/f). Python documentation. Recuperado el 31 de marzo de 2026, de https://docs.python.org/es/3/library/index.html

2. (S/f). Datacamp.com. Recuperado el 31 de marzo de 2026, de https://www.datacamp.com/es/blog/top-python-libraries-for-data-science

3. (S/f-b). Reddit.com. Recuperado el 31 de marzo de 2026, de https://www.reddit.com/r/learnpython/comments/18oa6nk/best_python_libraries/?tl=es-419

4. awesome-flet: ⭐ An awesome list that curates the best Flet libraries, tools, tutorials, articles and more. (s/f).

5. Client challenge. (s/f). Scribd.com. Recuperado el 31 de marzo de 2026, de https://es.scribd.com/document/450888707/Componentes-Visuales-y-No-Visuales

6. Creación de componentes visuales y no visuales. (s/f). Prezi.com. Recuperado el 31 de marzo de 2026, de https://prezi.com/p/ay6oeeee9keq/creacion-de-componentes-visuales-y-no-visuales/

