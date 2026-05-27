# webapp_ti32

demo de una webapp con python3 web.py y sqlite3

## 1. Crear un ambiente virtual  (virtual Eviroment)

crear un virtual eviroment para instalar la librerias necesarias de Python

´´´´shell
python3 -m venv .venv
´´´´
## 2. Iniciar al virtual Enviroment

Iniciar el virtual enviroment para iniciar las librerias necesarias para el proyecto

´´´´shell 
source .venv/bin/activate
´´´´
## 3. Actualizar **PIP**

Actualizar el instalador de paquetes de Python **pip**
´´´´shell
pip install --upgrade pip 
´´´´

## 4. Intalar el micro-framework **web.py**

Intalar el *micro-framework* **web.py** para la creacion de Aplicaciones web ultilizando Python.

´´´´shell 
pip install web.py
´´´´
## 5. Crear el archivo **requirements.txt**

crear el archivo **requeriments.txt** con la lista de las librerias y versiones de cada una, necesarias para el proyecto

´´´´shell
pip freeze > requeriments.txt
´´´´

## 6. Crear el archivo **runtime.txt** con la version de Python3 utilizada.

´´´´shell
python3 -V > runtime.txt
´´´´

## 7. Crear el archivo **.gitgmore**

Crear el archivo **gitimore** para indicar las carpetas y archivos que no se van a sincronizar con el repositorio

´´´´shell
*_pyc
_pycache_/
.venv/
´´´´

## 8. indexar las carpetas y archivos 

Indexar las carpestas y archivos creados o modificados .

´´´´shell
git add .
´´´´

## 9. Crear el punto de control con los cambios realizados al proyecto

crear el punto de control con los cambios realizados al rpoyecto.

´´´´shell
git commit - "CREATED configuracion del virtual eviroment"
´´´´

## 10. Sincronizar los cambios al repositorio

Sincronizar los cambios al proyecto con el repositorio

´´´´shell
git push -u origin main
´´´´





