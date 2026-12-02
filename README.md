# 🪻 JacaStock | Jacaranda Labs

**Sistema de inventario para pequeñas tiendas de abarrotes**  
**Eslogan:** Organiza tu inventario, mejora tu negocio.  
**Proyecto:** Introducción a la Economía (1413) · Grupo 9 · UNAM

## Descripción

JacaStock es un prototipo académico desarrollado como parte de la propuesta de Jacaranda Labs. Busca facilitar el control básico del inventario en tiendas de abarrotes mediante el registro de productos, entradas y salidas de mercancía, consulta de existencias, alertas y reportes.

Este repositorio contiene el código fuente de JacaStock,
las pruebas automatizadas y los archivos necesarios para
ejecutar el programa. También incluye el informe técnico
y económico en `docs/` y la presentación comercial
en `presentacion/`.


## Requisitos

- Python 3.10 o posterior.
- Las dependencias indicadas en `requirements.txt`.
- Un navegador web para abrir la interfaz local de Streamlit.

## Instalación y ejecución

Abre una terminal en la carpeta principal del proyecto, donde se encuentra `app.py`.

### Windows (PowerShell)

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Si `py` no está disponible, utiliza `python` si está configurado en Windows. Si PowerShell impide activar el entorno virtual, puedes usar la terminal **Símbolo del sistema (CMD)** y ejecutar `.venv\Scripts\activate.bat`.

**Inicio rápido en Windows:** después de instalar las dependencias, también puedes ejecutar `iniciar_windows.bat`. Este archivo utiliza el entorno virtual `.venv` si existe y abre Streamlit. No necesita volver a instalar los paquetes cada vez que se usa el programa.

### macOS o Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Streamlit muestra una dirección local, normalmente <http://localhost:8501>. La aplicación funciona en la computadora donde se inicia; no está publicada como servicio en Internet. Una vez instaladas las dependencias, no necesita una conexión permanente para trabajar con la base de datos local.

### Datos de demostración

Para preparar datos ficticios de prueba, puede ejecutarse:

```powershell
python cargar_demo.py
```

Este paso es **opcional**. Antes de utilizarlo, revisa el estado de la base de datos y conserva una copia de cualquier información que quieras mantener. No es necesario ejecutarlo cada vez que abras el sistema.

## Funciones del prototipo

- Registro, edición y consulta de productos.
- Archivo y reactivación de productos sin perder su historial.
- Registro de entradas y salidas de mercancía.
- Validación para impedir ventas superiores a las existencias disponibles.
- Vista previa del saldo que quedará después de cada movimiento.
- Alertas de existencias bajas.
- Historial con importes, notas y existencias posteriores a los movimientos.
- Mensajes de confirmación después de las operaciones.
- Descarga del inventario y los movimientos en archivos CSV.
- Interfaz con modos claro y oscuro, seleccionables desde la barra lateral.

Los importes se almacenan internamente en centavos enteros y se muestran en pesos mexicanos en la interfaz.

## Pruebas

Desde la carpeta principal, con las dependencias instaladas, ejecuta:

```powershell
python -m pytest -q
```

El conjunto de pruebas automatizadas incluye validaciones de cantidades, entradas, salidas, archivo y reactivación de productos, conservación del historial y comprobación de saldos. En la revisión del prototipo se aprobaron **14 pruebas automatizadas**. Estas pruebas revisan la lógica del inventario; la interfaz también debe comprobarse manualmente.

## Organización del repositorio

| Ruta | Contenido |
| --- | --- |
| `app.py` | Interfaz del programa con Streamlit. |
| `src/inventario.py` | Operaciones de inventario y almacenamiento con SQLite. |
| `cargar_demo.py` | Preparación opcional de datos ficticios. |
| `datos/` | Directorio para los datos locales de la aplicación. |
| `tests/` | Pruebas automatizadas con `pytest`. |
| `assets/` | Logotipo, iconos y otros recursos gráficos. |
| `.streamlit/` | Configuración visual de Streamlit. |
| `iniciar_windows.bat` | Inicio rápido del programa en Windows. |
| `requirements.txt` | Dependencias de Python. |
| `.gitignore` | Exclusiones de archivos locales y temporales en Git. |
| `docs/` | Informe técnico y económico del proyecto en PDF. |
| `presentacion/` | Presentación comercial de JacaStock en PDF. |

La documentación del informe y la presentación se comparten por separado; no se requieren para ejecutar el sistema.

## Trabajo en equipo

Los cambios del proyecto se gestionan mediante Git y GitHub. Se recomienda describir brevemente las modificaciones en los commits y revisar los cambios antes de integrarlos a la rama principal. La documentación y la exposición deben corresponder a las funciones realmente implementadas.

## Alcance y limitaciones

JacaStock es un **prototipo local**, no un servicio comercial disponible para clientes. No incluye facturación electrónica, pagos, cuentas de usuario, control de caducidades ni respaldos automáticos. Una versión comercial requeriría mejoras técnicas, medidas de seguridad y nuevas pruebas.

Las cifras de inversión, precio, demanda y rentabilidad incluidas en el informe son **estimaciones académicas**, no resultados de ventas o encuestas. Durante el desarrollo se realizaron pruebas automatizadas y se obtuvieron capturas del funcionamiento. Las entrevistas y pruebas de uso con propietarios de tiendas se consideran para una etapa posterior.

**Protección de datos:** no se deben publicar bases de datos con información personal o comercial sensible. Los respaldos de trabajo deben mantenerse fuera de los archivos compartidos públicamente.

## Identidad del proyecto

**Empresa propuesta:** Jacaranda Labs  
**Producto:** JacaStock  
**Identidad gráfica:** flor de jacaranda, con paleta morada y lila.  
**Eslogan:** *Organiza tu inventario, mejora tu negocio.*
