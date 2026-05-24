# Auditoría de Inventario - Fundamentos de Programación

## Descripción
Herramienta en Python para auditar el inventario y determinar qué artículos necesitan ser reabastecidos.

El programa analiza una matriz con los datos de los artículos y calcula la cantidad exacta a pedir según el stock actual y el stock mínimo requerido.

## Problema 3
Se requiere una herramienta para auditar el inventario y decidir qué artículos necesitan ser reabastecidos. 
La información se encuentra en una matriz: [Código Artículo, Nombre, Stock Actual, Stock Mínimo Requerido].

### Lógica de Negocio
- Si el Stock Actual es menor al Stock Mínimo: cantidad a pedir = Mínimo Requerido - Stock Actual
- Si el Stock Actual es mayor o igual al Mínimo: cantidad a pedir = 0

## Estructura del Código
1. *Matriz de datos*: Contiene al menos 5 artículos con sus datos.
2. *Función calcular_pedido(stock_actual, stock_minimo)*: Módulo que calcula la cantidad a pedir.
3. *Función generar_reporte_pedidos(inventario)*: Recorre la matriz e imprime la lista de pedidos.
4. *Salida*: Muestra nombre del artículo y cantidad exacta a solicitar.

## Autor
[Manuela Perez Ortiz]  
Materia: Fundamentos de Programación  
Fecha: Mayo 2026

# Problema 3: Auditoria de Inventario

# Matriz con al menos 5 artículos
# Formato: [Código, Nombre, Stock Actual, Stock Mínimo Requerido]
inventario = [
    [101, "Laptop", 3, 10],
    [102, "Mouse", 15, 10],
    [103, "Teclado", 2, 8],
    [104, "Monitor", 7, 5],
    [105, "Audifonos", 0, 12]
]

# Módulo para determinar la cantidad exacta a pedir
def calcular_pedido(stock_actual, stock_minimo):
    """
    Calcula cuántas unidades se deben pedir de un articulo.
    Si el stock actual es menor al minimo, devuelve la diferencia.
    Si es suficiente, devuelve 0.
    """
    if stock_actual < stock_minimo:
        return stock_minimo - stock_actual
    else:
        return 0

# Procesar inventario y generar lista de pedidos
def generar_reporte_pedidos(inventario):
    print("=== REPORTE DE REABASTECIMIENTO ===")
    print("{:<20} {:<15}".format("Artículo", "Cantidad a Pedir"))
    print("-" * 35)
    
    hay_pedidos = False
    
    for articulo in inventario:
        codigo, nombre, stock_actual, stock_minimo = articulo
        cantidad_pedir = calcular_pedido(stock_actual, stock_minimo)
        
        if cantidad_pedir > 0:
            print("{:<20} {:<15}".format(nombre, cantidad_pedir))
            hay_pedidos = True
    
    if not hay_pedidos:
        print("No hay artículos que requieran reabastecimiento.")

# Ejecutar el programa
generar_reporte_pedidos(inventario)
