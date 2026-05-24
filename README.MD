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
