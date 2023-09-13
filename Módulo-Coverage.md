![](https://coverage.readthedocs.io/en/7.3.1/_static/sleepy-snake-circle-150.png)
# [Coverage.py](https://coverage.readthedocs.io/en/7.3.1/index.html)
El módulo `coverage` de Python es una herramienta que se utiliza para medir la cobertura de código de nuestros programas. 

## Instalación

`pip install coverage`

## Uso

Para utilizarlo, se deben ejecutar (en la raiz del proyecto) algunos de los siguientes comandos en consola (puede ser en la terminal de VSCode).

1. `coverage run -m unittest discover`

Este comando se utiliza para ejecutar los tests de nuestro proyecto y registrar qué líneas de código se activan durante la ejecución del test.

2. `coverage report -m` 

Después de ejecutar el comando anterior, se utiliza este comando para generar un informe de cobertura. El informe mostrará el porcentaje de cobertura de cada archivo de tu proyecto, así como un resumen global.

3. `coverage run --branch -m unittest discover`

Incluye la opción adicional --branch, que habilita la cobertura de las ramas de código además de la cobertura de línea estándar. Este tipo de cobertura controla si todas las posibles rutas de ejecución de una estructura de control condicional (como una instrucción if o un bucle for) se han ejecutado durante las pruebas. Igual al caso anterior se debe ejecutar el comando `coverage report -m` para generar el informe.

4. `coverage run --branch --omit "tests/*" -m unittest discover`

Se puede ejecutar este comando para omitir los archivos de la carpeta "tests/*" ya que no queremos hacer cobertura de código de nuestras pruebas unitarias.

### ⚠️ 
Se deben agregar dentro de las carpetas del proyecto un archivo vacío `__init__.py` para que el módulo coverage las reconozca.

En caso de usar un programa en VSCode como 'Coverage Gutters', para generar un archivo XML:

`coverage xml -o coverage.xml`