# Proyecto 09 --- Analizador de Velocidad de Sprint (Métricas SCRUM)

## Objetivo de negocio

Evaluar el progreso real de un equipo de desarrollo al cierre de un
sprint e identificar posibles desequilibrios en la distribución de la
carga de trabajo.

**Nivel:** Inicial\
**Tecnología:** Python puro

## Funcionalidades

El análisis contempla tres tareas principales:

1.  **Limpieza de estados y asignaciones**
    -   Unificar los estados para evitar diferencias como `Done` y
        `done`.
    -   Detectar tareas sin una persona responsable (`None`) y
        mostrarlas como **Sin Asignar**.
    -   Normalizar la presentación de los nombres de las historias y los
        estados.
2.  **Medición de la velocidad del equipo**
    -   Calcular los puntos totales comprometidos en el sprint.
    -   Sumar los puntos de las tareas completadas (`Done`).
    -   Obtener el porcentaje de avance real del sprint.
3.  **Auditoría de carga por persona**
    -   Calcular los puntos asignados a cada integrante.
    -   Calcular qué porcentaje del trabajo total representa cada
        asignación.
    -   Emitir una alerta cuando una persona concentra más del 40 % del
        trabajo.

## Dataset simulado

El proyecto utiliza una lista de diccionarios de Python con ocho tareas:

  ID     Historia                   Puntos Estado original   Responsable
  ------ ------------------------ -------- ----------------- ----------------------
  T-01   Login de usuarios               5 Done              Marta
  T-02   Base de datos clientes          8 Done              Carlos
  T-03   API de pagos                   13 In Progress       Marta
  T-04   Dashboard inicial               5 done              Lucia
  T-05   Exportar reporte CSV            3 To Do             Marta
  T-06   Pruebas de seguridad            5 In Progress       Sin asignar (`None`)
  T-07   Documentacion API               2 Done              Lucia
  T-08   Optimizacion consultas          8 To Do             Marta

## Resultados obtenidos

### 1. Tareas normalizadas

La salida del programa muestra las historias y los estados con un
formato unificado. Las tareas sin responsable se identifican como **Sin
Asignar**.

``` text
[T-01] Historia: Login De Usuarios | Puntos: 5 | Estado: Done | Responsable: Marta
[T-02] Historia: Base De Datos Clientes | Puntos: 8 | Estado: Done | Responsable: Carlos
[T-03] Historia: Api De Pagos | Puntos: 13 | Estado: In progress | Responsable: Marta
[T-04] Historia: Dashboard Inicial | Puntos: 5 | Estado: Done | Responsable: Lucia
[T-05] Historia: Exportar Reporte Csv | Puntos: 3 | Estado: To do | Responsable: Marta
[T-06] Historia: Pruebas De Seguridad | Puntos: 5 | Estado: In progress | Responsable: Sin Asignar
[T-07] Historia: Documentacion Api | Puntos: 2 | Estado: Done | Responsable: Lucia
[T-08] Historia: Optimizacion Consultas | Puntos: 8 | Estado: To do | Responsable: Marta
```

### 2. Velocidad del sprint

  Métrica                               Resultado
  --------------------------------- -------------
  Puntos comprometidos                         49
  Puntos completados (`Done`)                  20
  Puntos pendientes o en progreso              29
  Avance real del sprint              **40,82 %**

**Cálculo:** `(20 / 49) × 100 = 40,82 %`

### 3. Auditoría de carga por persona

  Integrante      Puntos asignados   Porcentaje del total Resultado
  ------------- ------------------ ---------------------- ----------------------------
  Marta                         29                59,18 % **Alerta: supera el 40 %**
  Carlos                         8                16,33 % Dentro del límite
  Lucia                          7                14,29 % Dentro del límite
  Sin asignar                    5                10,20 % Requiere asignación

Los porcentajes se calculan sobre los **49 puntos totales del sprint**,
incluidos los 5 puntos de la tarea sin responsable. Por eso, los
porcentajes de las tres personas suman 89,80 %; el 10,20 % restante
corresponde a la tarea sin asignar.

## Conclusiones

-   El equipo completó **20 de los 49 puntos comprometidos**,
    equivalente a un avance del **40,82 %**.
-   **Marta concentra 29 puntos (59,18 %)**, superando el umbral de
    alerta del 40 %. La distribución de trabajo presenta un
    desequilibrio.
-   **Carlos** tiene asignados 8 puntos (16,33 %) y **Lucia**, 7 puntos
    (14,29 %).
-   La tarea **T-06 --- Pruebas de seguridad**, con 5 puntos, no tiene
    responsable asignado.

## Recomendaciones

1.  Revisar la distribución de tareas para reducir la concentración de
    trabajo en Marta.
2.  Asignar una persona responsable a la tarea T-06.
3.  Revisar las tareas en progreso y pendientes para anticipar posibles
    bloqueos.
4.  Comparar la velocidad de este sprint con la de los siguientes para
    observar la evolución del equipo.

## Cómo ejecutar

Guarda el código Python del proyecto en un archivo, por ejemplo
`analizador_sprint.py`, y ejecútalo desde una terminal:

``` bash
python analizador_sprint.py
```

> Este README documenta el objetivo, los datos de entrada y los
> resultados proporcionados para el Proyecto 09.
