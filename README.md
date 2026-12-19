
# Recogida y consolidación de datos OPC UA (Pesadora ULMA / ANRITSU)

Recolector de datos de una **pesadora y sistema de control de calidad ULMA**, conectado mediante un gateway **CONTEC CPS-MCS341-DS configurado por ANRITSU**, utilizando el protocolo **OPC UA**.

El proyecto consiste en desarrollar un servicio en **Python**, instalado y ejecutado en **Linux**, que captura las variables de la máquina, registra los eventos originales, consolida las estadísticas acumuladas de producción y almacena snapshots validados en **PostgreSQL**.

A partir del histórico de producción se calculan indicadores de rendimiento y **ritmos de producción (kg/hora)** para su posterior visualización en dashboards de Power BI.

Proyecto imaginado y desarrollado por Alexey Suzdalenko.  
---

## 1. Problema industrial y solución desarrollada

### ¿Por qué no utilizar directamente las pesadas individuales?

La pesadora proporciona información mediante diferentes variables (tags STAGxx) a través de OPC UA.

Cada notificación contiene un identificador de tag y su valor, pero no un registro completo de una pesada.

Por ejemplo, la información de una pesada individual está distribuida entre diferentes variables:

| Tag | Información |
|---|---|
| STAG10 | Número secuencial de la pesada |
| STAG11 | Producto |
| STAG12 | Clasificación del peso (zona / OK / NG) |
| STAG13 | Tipo de rechazo |
| STAG14 | Peso medido en gramos |

Estas variables se actualizan de forma independiente.

Por tanto, recibir una notificación con el número secuencial de una bolsa y posteriormente otra con un peso no garantiza que ambos valores correspondan a la misma pesada.

Además, las suscripciones OPC UA pueden no entregar todas las notificaciones intermedias. Esto puede provocar saltos en la numeración secuencial y pérdida de información individual.

En este escenario, utilizar exclusivamente las pesadas individuales para contabilizar la producción podría provocar diferencias entre los datos recibidos y la producción real registrada por la máquina.

### Solución: utilizar las estadísticas acumuladas de la pesadora

La máquina proporciona un segundo conjunto de variables que contienen estadísticas acumuladas de producción.

Estas variables permiten conocer, entre otros datos:

- Número acumulado de muestras buenas.
- Peso acumulado del producto bueno.
- Peso medio de las muestras.
- Número total de bolsas contabilizadas.

A diferencia de las notificaciones individuales, estos valores representan estadísticas consolidadas por la propia pesadora y se actualizan conforme avanza la producción.

La solución desarrollada utiliza estas estadísticas como referencia para contabilizar la producción, comprobar su coherencia y generar snapshots sucesivos.

De esta manera, aunque alguna notificación de una pesada individual no llegue al cliente OPC UA, la evolución de los contadores y del peso acumulado permite verificar la producción contabilizada.

**Importante:** las estadísticas acumuladas permiten verificar los totales y calcular los incrementos de producción, pero no reconstruir el peso exacto de cada pesada individual que no se recibió.

---

## 2. Arquitectura del sistema

El sistema está organizado en diferentes capas para desacoplar la adquisición de datos, el procesamiento y la persistencia.

```text
                       OPC UA SERVER
                    Pesadora / Gateway
                     CONTEC - ANRITSU
                            |
                            v
                    opcua_connection()
                       asyncua Client
                            |
                            v
                    OPC UA Subscription
                            |
                            v
                    SusctiptionHandler
                 datachange_notification()
                            |
                     Construcción event
                            |
             +--------------+---------------+
             |              |               |
             v              v               v
         EVENT_QUEUE    STATS_QUEUE      index_app()
         asyncio.Queue  queue.Queue         |
             |              |           Actualiza ESTADO
             |              |           Valida estadísticas
             v              v               |
         jsonl_writer   stats_writer        v
             |              |            DB_QUEUE
             v              v          queue.Queue
         YYYY/MM-all   YYYY/MM-stats        |
             |              |               v
             |              |        database_writer
             |              |             thread
             |              |               |
             |              |               v
             |              |           PostgreSQL
             |              |               |
             |              |               v
             |              |       pesadora_lineas
             |              |
             +--------------+
```

Un hilo independiente supervisa el estado de conexión y la actividad de escritura mediante un archivo heartbeat.

**Principio de diseño: recoger ≠ procesar ≠ guardar ≠ mostrar.**

Cada operación tiene su propio consumidor para evitar bloquear la adquisición de datos.

---

## 3. Flujo de adquisición y procesamiento

### 3.1. Suscripción OPC UA

En `main.py`, el cliente utiliza `asyncua` para conectarse al servidor OPC UA.

Se crean los nodos correspondientes a los tags configurados y se establece una suscripción para recibir sus cambios.

Configuración actual:

- Intervalo de publicación: 222 ms.
- Intervalo de muestreo solicitado: 222 ms.
- Tamaño de cola solicitado por elemento monitorizado: 1000.

El callback `SusctiptionHandler.datachange_notification()` recibe las notificaciones.

### 3.2. Construcción y registro de eventos

En `suscription_hadler_file.py`, cada notificación se transforma en un evento independiente.

Se registran los siguientes campos:

- Identificador del tag.
- Valor original recibido (`value_raw`).
- Valor normalizado (`value`).
- Código de estado OPC UA.
- Indicador de validez (`good`).
- Timestamp de origen (`source_t`).
- Timestamp del servidor (`server_t`).
- Fecha de recepción (`date`).

El evento se distribuye a las colas correspondientes.

### 3.3. Separación mediante colas

El sistema utiliza tres colas independientes:

| Cola | Tipo | Consumidor | Función |
|---|---|---|---|
| EVENT_QUEUE | asyncio.Queue | jsonl_writer | Registro de todos los tags |
| STATS_QUEUE | queue.Queue | stats_writer | Registro de tags estadísticos |
| DB_QUEUE | queue.Queue | database_writer | Persistencia de snapshots en PostgreSQL |

Esta arquitectura permite desacoplar las operaciones de adquisición y escritura.

---

## 4. Tags utilizados

Todos los nodos se configuran como variables de tipo STRING y solo lectura.

Patrón de NodeId:

```text
ns=2;s=CPS-MCS341-DS.STAG.{tag}
```

### 4.1. Estado y producción

| Tag | Descripción |
|---|---|
| STAG00 | Estado operativo: funcionamiento, parada, ajuste o comprobación |
| STAG01 | Estado técnico del equipo |
| STAG02 | Producto seleccionado |
| STAG21 | Código de artículo de las estadísticas |
| STAG22 | Nombre del producto |
| STAG23 | Número de lote |
| STAG24 | Número de batch |
| STAG25 | Inicio del lote |
| STAG26 | Fin del lote |
| STAG27 | Método estadístico |

### 4.2. Pesadas individuales

| Tag | Descripción |
|---|---|
| STAG10 | Número secuencial de pesada |
| STAG11 | Producto de la pesada |
| STAG12 | Clasificación del peso |
| STAG13 | Tipo de rechazo |
| STAG14 | Peso individual en gramos |

Estas variables se conservan en el registro original de eventos, pero no constituyen la fuente oficial para contabilizar la producción.

### 4.3. Estadísticas acumuladas

| Tag | Descripción |
|---|---|
| STAG37 | Número de muestras buenas |
| STAG38 | Peso acumulado del producto bueno (kg) |
| STAG39 | Peso medio de las muestras (g) |
| STAG53 | Número total de bolsas contabilizadas |

### 4.4. Estadísticas por clasificación y rechazo

| Tag | Descripción |
|---|---|
| STAG28 | Zona A: peso bajo |
| STAG29 | Zona B: producto OK |
| STAG30 | Zona C |
| STAG31 | Zona D |
| STAG32 | Zona E: peso alto |
| STAG33 | Rechazos por metal |
| STAG34 | Rechazos externos |
| STAG35 | Dobles de producto |
| STAG36 | Fuera del objetivo estadístico |

**Nota:** STAG37 y STAG53 no representan lo mismo. STAG37 contabiliza las muestras buenas según el método estadístico, mientras que STAG53 representa el total de bolsas sin excluir categorías.

Las estadísticas acumuladas se reinician al comenzar un nuevo lote.

---

## 5. Consolidación y validación de estadísticas

La lógica principal se encuentra en `assets/app_recalculate_file.py`.

El sistema mantiene un estado (`ESTADO`) con el último valor conocido de cada variable estadística y los datos de identificación de la producción:

```python
ESTADO = {
    "art_erp": "",
    "art_name": "",
    "lote": "",
    "batch": "",
    "inicio_of": "",
    "fin_of": "",
    "bolsas_buenas": 0,
    "kg": 0.0,
    "peso_medio": 0.0,
    "bolsas_total": 0,
}
```

Cuando llega una notificación de alguno de los tags estadísticos relevantes, se actualiza el estado correspondiente.

El sistema comprueba que dispone de los datos necesarios para identificar la producción y que los valores estadísticos cumplen las condiciones de validación.

### 5.1. Comprobación matemática

Se verifica la coherencia entre el peso acumulado, el número de muestras buenas y el peso medio comunicado por la pesadora.

```text
Peso medio calculado (g) =
    (Peso acumulado (kg) × 1000) / Muestras buenas
```

El valor calculado debe coincidir con el peso medio proporcionado por la máquina, admitiendo una tolerancia máxima de 0,1 gramos.

En Python:

```python
peso_medio_calculado = (
    ESTADO["kg"] * 1000 / ESTADO["bolsas_buenas"]
)

if abs(
    ESTADO["peso_medio"] - peso_medio_calculado
) > 0.1:
    return
```

### 5.2. Detección de nuevos snapshots

La aplicación comprueba los cambios de las estadísticas de producción.

En la implementación actual, para guardar un nuevo snapshot deben haber cambiado tanto el peso acumulado como el número de muestras buenas respecto a los últimos valores guardados.

```python
if (
    old_peso_acumualado != ESTADO["kg"]
    and old_numero_bolsas != ESTADO["bolsas_buenas"]
):
    db_line_unique = dict(ESTADO)
    db_line_unique["date"] = current_date()
    save_to_db(db_line_unique)
```

De esta forma se generan registros sucesivos de una misma producción conforme avanzan los acumulados.

La validación matemática ayuda a detectar inconsistencias entre los diferentes valores estadísticos antes de persistirlos.

**Importante:** las variables se actualizan de forma independiente. La comprobación de coherencia no implica que todos los tags pertenezcan a una misma actualización atómica del servidor OPC UA.

---

## 6. Persistencia de datos

### 6.1. Registro original en JSONL

Todos los eventos recibidos se almacenan en ficheros organizados por año y mes.

```text
/var/lib/suz-opcua/
    2026/
        01-all.json
        01-stats.json
        01-head-bit.json
```

- `all`: registro de todos los tags recibidos.
- `stats`: registro de los tags estadísticos.
- `head-bit`: estado periódico del servicio.

Los registros se escriben como líneas JSON independientes para facilitar su procesamiento y diagnóstico.

### 6.2. PostgreSQL

Los snapshots validados se introducen en la tabla:

```sql
public.pesadora_lineas
```

Estructura principal:

| Campo | Descripción |
|---|---|
| art_erp | Código del artículo |
| art_name | Nombre del producto |
| lote | Número de lote |
| batch | Número de batch |
| inicio_of | Inicio de la producción |
| fin_of | Fin de la producción |
| bolsas_buenas | Muestras buenas acumuladas |
| kg | Peso acumulado bueno |
| peso_medio | Peso medio de las muestras |
| bolsas_total | Total de bolsas contabilizadas |
| date | Fecha de generación del snapshot |

### 6.3. Control de duplicados y reconexión

La persistencia utiliza `psycopg` y un hilo independiente para gestionar las operaciones de PostgreSQL.

Se implementan:

- Conexión persistente.
- Reconexión automática ante errores.
- Reintentos de inserción.
- Restricción de unicidad para evitar duplicados.
- `ON CONFLICT DO NOTHING` para garantizar idempotencia.

La clave de unicidad actual es:

```sql
UNIQUE (inicio_of, kg)
```

---

## 7. Cálculo de ritmos de producción

Una vez almacenados los snapshots sucesivos, es posible calcular los incrementos de producción comparando sus valores acumulados.

Por ejemplo:

| Momento | Peso acumulado |
|---|---:|
| 10:00 | 2.500 kg |
| 10:15 | 2.850 kg |
| 10:30 | 3.300 kg |

Entre las 10:00 y las 10:30 se han producido:

```text
3.300 - 2.500 = 800 kg
```

El ritmo medio de producción durante ese intervalo es:

```text
800 kg / 0,5 horas = 1.600 kg/h
```

La lógica de cálculo permite obtener ritmos para diferentes ventanas temporales:

- 5 minutos.
- 25 minutos.
- 60 minutos.

También permite analizar la evolución de la producción a lo largo de turnos, jornadas, semanas y meses, siempre que exista histórico suficiente.

### Consideraciones sobre los lotes

Los acumulados se reinician al comenzar una nueva producción.

Por tanto, no deben calcularse diferencias entre snapshots pertenecientes a lotes distintos.

Si el peso acumulado actual es inferior al anterior, debe tratarse como un posible reinicio de producción y no como una variación negativa de kilos.

Los resultados permiten alimentar dashboards de Power BI con información sobre:

- Ritmo de producción (kg/h).
- Producción acumulada.
- Evolución temporal de las líneas.
- Comparación entre producciones.
- Indicadores de rendimiento industrial.

---

## 8. Ejecución como servicio Linux (systemd)

El recolector se ejecuta como servicio de Linux, permitiendo su funcionamiento independiente de una sesión interactiva.

Ejemplo de configuración:

```ini
[Unit]
Description=suz OPC UA collector
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=suz
WorkingDirectory=/opt/suz-opcua
ExecStart=/opt/suz-opcua/.venv/bin/python /opt/suz-opcua/main.py
Environment=PYTHONUNBUFFERED=1
StateDirectory=suz-opcua
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Comandos de gestión:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now suz-opcua
sudo systemctl restart suz-opcua
journalctl -u suz-opcua -f
```

---

## 9. Configuración e instalación

### Requisitos

- Python 3.
- Linux.
- Acceso al servidor OPC UA.
- PostgreSQL.
- Variables de entorno configuradas.

### Entorno virtual

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Configuración `.env`

El archivo `.env` debe estar junto a `config.py`.

```dotenv
OPCUA_URL=opc.tcp://xxx:4840
OPCUA_NODE_ID_PREFIX=ns=2;s=CPS-MCS341-DS.STAG.
JSONL_BASE_DIRECTORY=/var/lib/suz-opcua
HEARTBEAT_FILE_NAME=head-bit.json

POSTGRES_HOST=127.0.0.1
POSTGRES_PORT=5432
POSTGRES_DB=suz******
POSTGRES_USER=suz*******
POSTGRES_PASSWORD=********
```

La aplicación valida las variables de entorno obligatorias al arrancar.

---

## 10. Supervisión y monitorización

Un hilo independiente genera periódicamente un archivo heartbeat.

Se registran:

- Fecha y hora.
- Estado de conexión OPC UA.
- Estado de envío a la cola de PostgreSQL.
- Estado de inserción en PostgreSQL.

Esto permite supervisar el funcionamiento del recolector y detectar problemas de comunicación o persistencia.

---

## 11. Estructura del repositorio

```text
opcua-client-python/
│
├── main.py
├── config.py
├── requirements.txt
│
├── assets/
│   ├── suscription_hadler_file.py
│   ├── event_queue_file.py
│   ├── jsonl_writer.py
│   ├── stats_writer_file.py
│   ├── app_recalculate_file.py
│   ├── database_file.py
│   ├── hertbeat_writer_file.py
│   ├── conection_state_file.py
│   ├── supervised_file.py
│   ├── utils_file.py
│   └── print_all_tags_file.py
│
└── db-test/
    └── test.db.connect.py
```

---

## 12. Tecnologías utilizadas

| Área | Tecnologías |
|---|---|
| Lenguaje | Python |
| Comunicación industrial | OPC UA, asyncua |
| Programación asíncrona | asyncio |
| Concurrencia | threading, queue.Queue |
| Persistencia | PostgreSQL, psycopg |
| Registro de eventos | JSONL |
| Sistema operativo | Linux |
| Gestión de servicios | systemd |
| Reporting | Power BI |

---

## 13. Principios de diseño

1. **Adquisición independiente:** el callback OPC UA realiza un procesamiento mínimo y distribuye los eventos mediante colas.
2. **Separación de responsabilidades:** adquisición, registro, consolidación y persistencia funcionan de manera desacoplada.
3. **Procesamiento asíncrono:** se utilizan consumidores independientes para evitar bloquear la comunicación industrial.
4. **Validación estadística:** se comprueba la coherencia matemática entre los valores acumulados antes de generar snapshots.
5. **Persistencia idempotente:** se evita insertar registros duplicados.
6. **Tolerancia a errores:** se implementan mecanismos de reintento y reconexión.
7. **Trazabilidad:** se conservan los eventos originales para facilitar el diagnóstico y la auditoría.
8. **Supervisión:** heartbeat y registros de estado para monitorizar el funcionamiento del servicio.

---

## Resultado

Un sistema de adquisición y procesamiento de datos industriales capaz de transformar las variables de una pesadora ULMA en información histórica estructurada y validada.

La solución desacopla la comunicación OPC UA del almacenamiento, utiliza las estadísticas acumuladas de la máquina para contabilizar la producción y proporciona una base de datos preparada para calcular ritmos de producción y alimentar sistemas de reporting industrial.
