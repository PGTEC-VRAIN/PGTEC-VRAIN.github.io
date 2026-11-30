---
title: Participantes y servicios
---

## Introducción

Esta página recoge las organizaciones que participan hoy en el espacio de datos de PGTEC y los servicios que publica cada una. Todos los servicios están protegidos por el conector de su proveedor: para usarlos necesitas una credencial verificable con el rol que concede la oferta (consulta [Control de acceso](access_control.md)), y las ofertas se descubren y adquieren en el [Marketplace](https://marketplace.pgtec-vrain-dataspace.eu).

Los nombres de host siguen la convención `<componente>-<participante>.pgtec-vrain-dataspace.eu` descrita en [Red y certificados](network_and_certificates.md).

## Participantes

| Participante | Organización | Rol principal | Namespace |
|---|---|---|---|
| `iiama` | Instituto de Ingeniería del Agua y Medio Ambiente, UPV | Proveedor de servicios (modelos hidrológicos y cuadros de mando) | `iiama` |
| `vrain` | Instituto Valenciano de Investigación en Inteligencia Artificial, UPV | Proveedor de servicios (simulación de inundaciones, nowcast, SmartFlow API) | `vrain-pgtec` |
| `aemet` | Agencia Estatal de Meteorología | Proveedor de datos (observaciones) | `aemet` |
| `avamet` | Associació Valenciana de Meteorologia | Proveedor de datos (observaciones) | `avamet` |
| `chj` | Confederación Hidrográfica del Júcar | Proveedor de datos (SAIH: aforos, embalses, pluviómetros) | `chj` |
| `ciudadania` | Emisor de credenciales ciudadanas (`keycloak-ciudadania`) | Emite una `ServiceCredential` a personas sin conector | `ciudadania` |
| *Marketplace* | Marketplace central (`marketplace-v10`) | Servicio compartido | `marketplace-v10` |
| *Trust Anchor* | TIR / TIL | Servicio compartido | `trust-anchor` |
| *Onboarding* | Portal de alta | Servicio compartido | `onboarding` |

!!! note "Namespace de VRAIN"

    El namespace de VRAIN es `vrain-pgtec` porque `vrain` ya lo usa otro espacio de datos en el mismo clúster.

## Proveedores de datos

AEMET, AVAMET y CHJ ejecutan cada uno un conector y una **capa de tiempo real** (Airflow, Orion-LD, Mintaka, TimescaleDB). Los DAG de Airflow ingieren la fuente cada **10 minutos** y publican los datos como entidades NGSI-LD ([Flujo de datos](../pipeline/index.md), [Smart Data Models](../SmartDataModels/index.md)). Cada oferta expone dos endpoints detrás de la pasarela APISIX del proveedor:

- `/ngsi-ld/v1/entities`: estado actual (Orion-LD).
- `/temporal/entities`: series históricas (Mintaka).

| Proveedor | Oferta | Fuente | Pasarela |
|---|---|---|---|
| AEMET | Observaciones de las estaciones de AEMET en la Comunitat Valenciana, en tiempo real e histórico | AEMET OpenData | `apisix-aemet.pgtec-vrain-dataspace.eu` |
| AVAMET | Observaciones de la red de estaciones de AVAMET, la más densa de la región | AVAMET | `apisix-avamet.pgtec-vrain-dataspace.eu` |
| CHJ | SAIH Júcar: aforos, embalses y pluviómetros, en tiempo real e histórico | SAIH de la Confederación Hidrográfica del Júcar | `apisix-chj.pgtec-vrain-dataspace.eu` |

En estos proveedores una única política cubre ambos endpoints y filtra por **tipo de entidad** (por ejemplo `WeatherStation`) en lugar de por ruta.

## Proveedores de servicios

### IIAMA

| Servicio | Qué hace | URL |
|---|---|---|
| **TETIS Dashboard** | Predicción de inundaciones y simulación de escenarios en los barrancos de l'Horta Sud con el modelo hidrológico distribuido TETIS. Trabaja en una malla de 100 m y calcula el caudal en 1.638 puntos. Lluvia prevista por 8 modelos meteorológicos, alertas por colores (periodos de retorno del SNCZI y umbrales del SAIH), tormentas históricas y de usuario, y datos en tiempo real del espacio de datos en el mismo mapa. | [tetis-dashboard-iiama.pgtec-vrain-dataspace.eu](https://tetis-dashboard-iiama.pgtec-vrain-dataspace.eu/) |
| **Water4Cast Dashboard** | Predicciones climáticas e hídricas para la gestión del regadío en el sistema del Júcar: horizontes a corto plazo (15 días), subestacional (8 semanas) y estacional (6–7 meses); índices de sequía, aportaciones a embalses y necesidades netas y brutas de riego de 37 unidades de demanda agrícola. | [water4cast-dashboard-iiama.pgtec-vrain-dataspace.eu](https://water4cast-dashboard-iiama.pgtec-vrain-dataspace.eu/) |

Roles de TETIS: `tetis_user` da acceso a las predicciones de los modelos meteorológicos (mapa, hidrogramas y alertas); `tetis_admin` añade las tormentas históricas, las simulaciones de escenarios y el historial de ejecuciones.

### VRAIN

| Servicio | Qué hace | URL |
|---|---|---|
| **Hidris** | Simulación 2D de inundaciones (ecuaciones de aguas someras con ANUGA) en un clúster de computación de altas prestaciones. Elección del terreno (modelo digital de 5 m de la Comunitat Valenciana, LiDAR de 50 cm), tormentas e hidrogramas de entrada (importables desde TETIS con «Send to Hidris»), resultados 2D/3D e indicadores de impacto (superficie inundada, edificios e infraestructuras críticas afectados). Rol `hidris_user`. | [hidris-vrain.pgtec-vrain-dataspace.eu](https://hidris-vrain.pgtec-vrain-dataspace.eu/) |
| **Nowcast** | Predicción de lluvia a muy corto plazo para la alerta temprana de inundaciones, combinando radar y pluviómetros de AEMET, pluviómetros de AVAMET y modelos numéricos; verificación continua con las observaciones; mapa interactivo y API REST y NGSI-LD. | [nowcast-vrain.pgtec-vrain-dataspace.eu](https://nowcast-vrain.pgtec-vrain-dataspace.eu/) |
| **SmartFlow API** | Predicciones meteorológicas de varios modelos en un formato único. Acceso máquina a máquina con una `MachineCredential` o desde aplicaciones web con una `ServiceCredential`, ambas con el rol `smartflow_user`. Documentación Swagger en [smartflow-vrain.pgtec-vrain-dataspace.eu/docs](https://smartflow-vrain.pgtec-vrain-dataspace.eu/docs). | Web: [smartflow-vrain.pgtec-vrain-dataspace.eu/auth](https://smartflow-vrain.pgtec-vrain-dataspace.eu/auth)<br>API: `https://apisix-vrain.pgtec-vrain-dataspace.eu/smartflow/` |
| **Servicio de MDT** | Catálogo, recortes y edición de modelos del terreno, con importación del terreno de 50 cm del IGN. Lo usa Hidris y se expone a otras aplicaciones con el rol `dem_user`. Actualmente solo está desplegado en el entorno de desarrollo. | a través de la pasarela de VRAIN |

!!! info "Reorganización de octubre de 2026"

    Hidris, nowcast, el servicio de terreno y la SmartFlow API son servicios de **VRAIN**. Las antiguas direcciones `*-iiama` de Hidris y nowcast redirigen a las nuevas `*-vrain`. El acceso lo controla el conector de VRAIN, con VRAIN como asignador de las políticas.

### Ciudadanos

Las personas que no pertenecen a una organización con conector, incluidas las de organizaciones consumidoras que deciden no desplegarlo, obtienen su credencial del participante `ciudadania`, cuyo Keycloak (`keycloak-ciudadania`) actúa como emisor de credenciales verificables para ellas. Sus credenciales llevan el rol `citizen` (y, mientras lo exija la política de TETIS, `tetis_user`). Cada proveedor decide en su lista de confianza y sus políticas qué permite una credencial ciudadana: por ejemplo, en Hidris un ciudadano solo ve las simulaciones **publicadas**, y TETIS, Water4Cast y Nowcast tienen políticas ciudadanas específicas.

Para unirte, sigue [cómo unirse como ciudadano](https://onboarding.pgtec-vrain-dataspace.eu/ciudadania): solo necesitas tu nombre y un correo electrónico.

## Cómo se conectan los servicios

Los servicios se combinan entre sí a través del propio espacio de datos:

- TETIS Dashboard muestra observaciones en tiempo real de AEMET, AVAMET y CHJ y usa predicciones de Open-Meteo.
- TETIS puede enviar un hidrograma a Hidris, que ejecuta la simulación 2D detallada.
- Nowcast usa el radar y las estaciones de AEMET, las estaciones de AVAMET y modelos numéricos de predicción.
- La SmartFlow API es la fuente común de datos de predicción. Se apoya en un servidor Open-Meteo propio del espacio de datos (modelos AROME, ICON-EU, IFS, GFS, GEM y de la Met Office) y en AEMET HARMONIE-AROME.

```
 AEMET   AVAMET   CHJ            NWP models (Open-Meteo, HARMONIE-AROME)
   │       │       │                 │
   └───────┴───┬───┴─────────────────┤
               ▼                     ▼
        NGSI-LD (Orion/Mintaka)   SmartFlow API
               │                     │
     ┌─────────┼─────────┬───────────┘
     ▼         ▼         ▼
  TETIS     Nowcast   Water4Cast
     │
     └──► Hidris (2D simulation, HPC)
```

## Cuadros de mando y portales

| Portal | URL |
|---|---|
| Marketplace | `marketplace.pgtec-vrain-dataspace.eu` |
| Portal de Onboarding | `onboarding.pgtec-vrain-dataspace.eu` |
| Panel de administración de cada conector | `dashboard-<participante>.pgtec-vrain-dataspace.eu` ([FDSC Dashboard](dashboard.md)) |
| Trust Anchor (lectura) | `tir.citcom-vrain-dataspace.eu` |

Los cuadros de mando para usuarios (TETIS, Water4Cast, Hidris, Nowcast y la documentación de SmartFlow) están detrás de un **portal de acceso OID4VC**: el usuario entra escaneando un código QR con una cartera compatible o con un certificado digital.
