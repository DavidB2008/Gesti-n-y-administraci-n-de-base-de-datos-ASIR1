# Consultas comentadas - ChuletaSQL

## Consultas SQL: Cliente y Pedido

Guía de consultas SQL básicas, filtros, ordenación, funciones de agregación y relaciones entre tablas mediante JOIN.

### 6. Consultas básicas

#### 6.1. Consultar todas las columnas y filas de Cliente

```
-- Consulta todas las columnas y filas de la tabla Cliente
SELECT *                 -- El asterisco (*) selecciona todas las columnas
FROM Cliente;            -- Indica la tabla de la que se obtienen los datos
```

#### 6.2. Consultar todas las columnas y filas de Pedido

```
-- Consulta todas las columnas y filas de la tabla Pedido
SELECT *                 -- Selecciona todas las columnas
FROM Pedido;             -- Obtiene todos los registros de la tabla Pedido
```

#### 6.3. Consultar columnas concretas de Cliente

```
-- Muestra solo las columnas nombre, apellidos y email
SELECT
    nombre,              -- Muestra la columna nombre
    apellidos,           -- Muestra la columna apellidos
    email                -- Muestra la columna email
FROM Cliente;            -- Origen de los datos: tabla Cliente
```

#### 6.4. Consultar columnas concretas de Pedido

```
-- Muestra información principal de cada pedido
SELECT
    id_pedido,           -- Identificador del pedido
    fecha_pedido,        -- Fecha en la que se realizó el pedido
    total,               -- Importe total del pedido
    estado               -- Estado actual del pedido
FROM Pedido;             -- Origen de los datos: tabla Pedido
```

#### 6.5. Cambiar el nombre de las columnas con `AS`

```
-- Cambia el nombre mostrado de las columnas mediante alias
SELECT
    nombre AS Nombre,                    -- Muestra "nombre" con el alias "Nombre"
    apellidos AS Apellidos,              -- Muestra "apellidos" con el alias "Apellidos"
    email AS Correo_electronico          -- Muestra "email" con el alias "Correo_electronico"
FROM Cliente;                            -- Origen de los datos: tabla Cliente
```

#### 6.6. Concatenar nombre y apellidos

```
-- Une el nombre y los apellidos en una sola columna
SELECT
    CONCAT(nombre, ' ', apellidos) AS nombre_completo,  -- Une nombre, espacio y apellidos
    email                -- Muestra también el email del cliente
FROM Cliente;            -- Origen de los datos: tabla Cliente
```

#### 6.7. Concatenar con un texto descriptivo

```
-- Crea una frase con los datos del cliente
SELECT
    CONCAT(
        'El cliente ',   -- Texto fijo inicial
        nombre,          -- Valor de la columna nombre
        ' ',             -- Espacio entre nombre y apellidos
        apellidos,       -- Valor de la columna apellidos
        ' vive en ',     -- Texto fijo intermedio
        ciudad           -- Valor de la columna ciudad
    ) AS presentacion    -- Nombre de la columna resultante
FROM Cliente;            -- Origen de los datos: tabla Cliente
```

### Filtros con WHERE

#### 6.8. Condición con igualdad

```
-- Clientes que viven en Barcelona
SELECT
    nombre,              -- Nombre del cliente
    apellidos,           -- Apellidos del cliente
    ciudad               -- Ciudad del cliente
FROM Cliente             -- Origen de los datos: tabla Cliente
WHERE ciudad = 'Barcelona';  -- Filtra solo clientes de Barcelona
```

#### 6.9. Condición con desigualdad

```
-- Pedidos que no están entregados
SELECT
    id_pedido,           -- Identificador del pedido
    fecha_pedido,        -- Fecha del pedido
    total,               -- Importe total
    estado               -- Estado del pedido
FROM Pedido              -- Origen de los datos: tabla Pedido
WHERE estado <> 'Entregado';  -- Excluye los pedidos entregados
```

**Alternativa:** en MySQL también se puede usar `!=` en lugar de `<>`.

```
-- Equivalente al operador <>
SELECT
    id_pedido,           -- Identificador del pedido
    fecha_pedido,        -- Fecha del pedido
    total,               -- Importe total
    estado               -- Estado del pedido
FROM Pedido              -- Origen de los datos: tabla Pedido
WHERE estado != 'Entregado';  -- Estado distinto de "Entregado"
```

#### 6.10. Condición con mayor que

```
-- Pedidos de más de 100 euros
SELECT
    id_pedido,           -- Identificador del pedido
    fecha_pedido,        -- Fecha del pedido
    total                -- Importe total
FROM Pedido              -- Origen de los datos: tabla Pedido
WHERE total > 100;       -- Filtra pedidos con total mayor que 100
```

#### 6.11. Condición con mayor o igual que

```
-- Pedidos de 100 euros o más
SELECT
    id_pedido,           -- Identificador del pedido
    total                -- Importe total
FROM Pedido              -- Origen de los datos: tabla Pedido
WHERE total >= 100;      -- Filtra pedidos de 100 euros o más
```

#### 6.12. Condición con menor que

```
-- Pedidos de menos de 100 euros
SELECT
    id_pedido,           -- Identificador del pedido
    total                -- Importe total
FROM Pedido              -- Origen de los datos: tabla Pedido
WHERE total < 100;       -- Filtra pedidos con total menor que 100
```

#### 6.13. Condición con menor o igual que

```
-- Pedidos de 100 euros o menos
SELECT
    id_pedido,           -- Identificador del pedido
    total                -- Importe total
FROM Pedido              -- Origen de los datos: tabla Pedido
WHERE total <= 100;      -- Filtra pedidos de 100 euros o menos
```

#### 6.14. Condición con `BETWEEN`

```
-- Pedidos entre 50 y 200 euros, ambos incluidos
SELECT
    id_pedido,           -- Identificador del pedido
    fecha_pedido,        -- Fecha del pedido
    total                -- Importe total
FROM Pedido              -- Origen de los datos: tabla Pedido
WHERE total BETWEEN 50 AND 200;  -- Incluye desde 50 hasta 200
```

#### 6.15. Condición con `IN`

```
-- Clientes de varias ciudades
SELECT
    nombre,              -- Nombre del cliente
    apellidos,           -- Apellidos del cliente
    ciudad               -- Ciudad del cliente
FROM Cliente             -- Origen de los datos: tabla Cliente
WHERE ciudad IN ('Barcelona', 'Badalona', 'Sabadell');  -- Filtra varias ciudades
```

### Filtros con LIKE y NULL

#### 6.16. Nombres que empiezan por M

```
-- Clientes cuyo nombre empieza por M
SELECT
    nombre,              -- Nombre del cliente
    apellidos            -- Apellidos del cliente
FROM Cliente             -- Origen de los datos: tabla Cliente
WHERE nombre LIKE 'M%';  -- % representa cualquier texto después de "M"
```

#### 6.17. Emails que terminan en @email.com

```
-- Clientes cuyo email termina en @email.com
SELECT
    nombre,              -- Nombre del cliente
    apellidos,           -- Apellidos del cliente
    email                -- Email del cliente
FROM Cliente             -- Origen de los datos: tabla Cliente
WHERE email LIKE '%@email.com';  -- % representa cualquier texto antes del dominio
```

#### 6.18. Apellidos que contienen “ar”

```
-- Clientes con "ar" en los apellidos
SELECT
    nombre,              -- Nombre del cliente
    apellidos            -- Apellidos del cliente
FROM Cliente             -- Origen de los datos: tabla Cliente
WHERE apellidos LIKE '%ar%';  -- Busca "ar" en cualquier posición
```

#### 6.19. Valores nulos con `IS NULL`

```
-- Clientes sin ciudad registrada
SELECT
    nombre,              -- Nombre del cliente
    apellidos,           -- Apellidos del cliente
    ciudad               -- Ciudad del cliente
FROM Cliente             -- Origen de los datos: tabla Cliente
WHERE ciudad IS NULL;    -- Filtra clientes cuya ciudad no tiene valor
```

#### 6.20. Valores no nulos con `IS NOT NULL`

```
-- Clientes con ciudad registrada
SELECT
    nombre,              -- Nombre del cliente
    apellidos,           -- Apellidos del cliente
    ciudad               -- Ciudad del cliente
FROM Cliente             -- Origen de los datos: tabla Cliente
WHERE ciudad IS NOT NULL;  -- Filtra clientes cuya ciudad sí tiene valor
```

### Operadores lógicos

#### 6.21. Condición con `AND`

```
-- Clientes activos de Barcelona
SELECT
    nombre,              -- Nombre del cliente
    apellidos,           -- Apellidos del cliente
    ciudad,              -- Ciudad del cliente
    activo               -- Indica si el cliente está activo
FROM Cliente             -- Origen de los datos: tabla Cliente
WHERE ciudad = 'Barcelona'  -- Primera condición: vive en Barcelona
  AND activo = TRUE;      -- Segunda condición: está activo
```

#### 6.22. Condición con `OR`

```
-- Clientes de Barcelona o Badalona
SELECT
    nombre,              -- Nombre del cliente
    apellidos,           -- Apellidos del cliente
    ciudad               -- Ciudad del cliente
FROM Cliente             -- Origen de los datos: tabla Cliente
WHERE ciudad = 'Barcelona'  -- Primera posibilidad
   OR ciudad = 'Badalona';  -- Segunda posibilidad
```

#### 6.23. Combinar `AND` y `OR`

```
-- Clientes activos de Barcelona o Badalona
SELECT
    nombre,              -- Nombre del cliente
    apellidos,           -- Apellidos del cliente
    ciudad,              -- Ciudad del cliente
    activo               -- Indica si el cliente está activo
FROM Cliente             -- Origen de los datos: tabla Cliente
WHERE (ciudad = 'Barcelona' OR ciudad = 'Badalona')  -- Primero se evalúa esta condición
  AND activo = TRUE;      -- Después se comprueba que esté activo
```

#### 6.24. Condición con `NOT`

```
-- Clientes que no son de Barcelona
SELECT
    nombre,              -- Nombre del cliente
    apellidos,           -- Apellidos del cliente
    ciudad               -- Ciudad del cliente
FROM Cliente             -- Origen de los datos: tabla Cliente
WHERE NOT ciudad = 'Barcelona';  -- Excluye a los clientes de Barcelona
```

### Ordenación y resultados

#### 6.25. Ordenar de forma ascendente

```
-- Ordena los clientes por apellidos, de la A a la Z
SELECT
    nombre,              -- Nombre del cliente
    apellidos,           -- Apellidos del cliente
    ciudad               -- Ciudad del cliente
FROM Cliente             -- Origen de los datos: tabla Cliente
ORDER BY apellidos ASC;  -- Orden ascendente
```

#### 6.26. Ordenar de forma descendente

```
-- Ordena los pedidos por importe, de mayor a menor
SELECT
    id_pedido,           -- Identificador del pedido
    fecha_pedido,        -- Fecha del pedido
    total                -- Importe total
FROM Pedido              -- Origen de los datos: tabla Pedido
ORDER BY total DESC;     -- Orden descendente
```

#### 6.27. Limitar resultados con `LIMIT`

```
-- Muestra los 5 pedidos más caros
SELECT
    id_pedido,           -- Identificador del pedido
    fecha_pedido,        -- Fecha del pedido
    total                -- Importe total
FROM Pedido              -- Origen de los datos: tabla Pedido
ORDER BY total DESC      -- Ordena primero los pedidos más caros
LIMIT 5;                 -- Muestra solo 5 resultados
```

#### 6.28. Valores distintos con `DISTINCT`

```
-- Muestra cada estado una sola vez
SELECT DISTINCT estado   -- Elimina valores repetidos
FROM Pedido;             -- Origen de los datos: tabla Pedido
```

### Funciones de agregación

#### 6.29. Funciones básicas

```
-- Calcula datos generales de los pedidos
SELECT
    COUNT(*) AS numero_pedidos,      -- Cuenta el número total de pedidos
    SUM(total) AS total_facturado,   -- Suma todos los importes
    AVG(total) AS promedio_pedido,   -- Calcula la media de los importes
    MIN(total) AS pedido_mas_barato, -- Obtiene el importe más bajo
    MAX(total) AS pedido_mas_caro    -- Obtiene el importe más alto
FROM Pedido;             -- Origen de los datos: tabla Pedido
```

#### 6.30. Agrupar con `GROUP BY`

```
-- Cuenta cuántos pedidos hay por cada estado
SELECT
    estado,                        -- Estado del pedido
    COUNT(*) AS cantidad_pedidos   -- Número de pedidos por estado
FROM Pedido                        -- Origen de los datos: tabla Pedido
GROUP BY estado;                   -- Agrupa los registros por estado
```

### Consultas con JOIN

#### 7.1. Relacionar Cliente y Pedido

La relación entre `Cliente` y `Pedido` es de uno a muchos: un cliente puede realizar varios pedidos.

```
-- Obtiene cada pedido junto con los datos de su cliente
SELECT
    c.nombre,            -- Nombre del cliente
    c.apellidos,         -- Apellidos del cliente
    p.id_pedido,         -- Identificador del pedido
    p.fecha_pedido,      -- Fecha del pedido
    p.total,             -- Importe total del pedido
    p.estado             -- Estado del pedido
FROM Cliente c           -- Tabla Cliente con el alias "c"
INNER JOIN Pedido p      -- Tabla Pedido con el alias "p"
    ON c.id_cliente = p.id_cliente;  -- Relación mediante la clave foránea
```

#### 7.2. JOIN con filtro y ordenación

```
-- Muestra pedidos entregados ordenados por importe
SELECT
    CONCAT(c.nombre, ' ', c.apellidos) AS cliente,  -- Nombre completo del cliente
    p.id_pedido AS pedido,       -- Identificador del pedido
    p.fecha_pedido AS fecha,     -- Fecha del pedido
    p.total AS importe,          -- Importe total
    p.estado AS estado           -- Estado del pedido
FROM Cliente c                   -- Tabla Cliente con el alias "c"
INNER JOIN Pedido p              -- Tabla Pedido con el alias "p"
    ON c.id_cliente = p.id_cliente  -- Relación entre cliente y pedido
WHERE p.estado = 'Entregado'     -- Filtra solo pedidos entregados
ORDER BY p.total DESC;           -- Ordena por importe, de mayor a menor
```

### Consulta opcional: LEFT JOIN

El LEFT JOIN permite mostrar todos los clientes, incluso aquellos que todavía no tienen ningún pedido registrado.

```
-- Muestra todos los clientes y, si existe, su pedido
SELECT
    c.id_cliente,        -- Identificador del cliente
    CONCAT(c.nombre, ' ', c.apellidos) AS cliente,  -- Nombre completo del cliente
    p.id_pedido,         -- Identificador del pedido; NULL si no tiene pedidos
    p.total              -- Importe del pedido; NULL si no tiene pedidos
FROM Cliente c           -- Tabla Cliente con el alias "c"
LEFT JOIN Pedido p       -- Conserva todos los clientes
    ON c.id_cliente = p.id_cliente  -- Relación entre cliente y pedido
ORDER BY c.id_cliente, p.id_pedido; -- Ordena por cliente y pedido
```

**Recuerda:** `INNER JOIN` muestra únicamente las coincidencias entre ambas tablas; `LEFT JOIN` conserva todos los registros de la tabla situada a la izquierda.Guía de consultas SQL — Cliente y Pedido
