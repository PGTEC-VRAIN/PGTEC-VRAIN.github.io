---
title: Despliegue e infraestructura
---

## Introducción

Todo el espacio de datos se describe como código con **Terraform** y se ejecuta en un clúster Kubernetes **k3s** en un servidor de la UPV. Esta página explica cómo se organiza el despliegue. Está dirigida a organizaciones que quieran entender qué implica unirse con su propio conector.

## Capas del despliegue

El despliegue se construye por capas, cada una dependiente de las anteriores:

| Orden | Capa | Contenido |
|---|---|---|
| 1 | Certificados | Certificados HTTPS automáticos para los servicios públicos |
| 2 | Trust Anchor | Registro de los participantes admitidos en el espacio de datos |
| 3 | Marketplace central | Catálogo de ofertas y gestión de compras |
| 4 | Onboarding y cartera custodiada | Solicitudes de alta y acceso con certificado digital |
| 5 | Conectores de participantes | Un FIWARE Data Space Connector por participante, más la capa de tiempo real en los proveedores de datos |
| 6 | Servicios de los proveedores | Cuadros de mando, modelos y API publicados detrás de cada conector |

## Un módulo compartido para todos los conectores

Todos los conectores se despliegan desde el **mismo módulo de Terraform**, configurado con unas pocas variables por participante (nombre, dominio y funciones opcionales). Añadir un participante consiste en aportar esos valores, sin duplicar código de infraestructura, y las mejoras del módulo (por ejemplo el [panel de administración](dashboard.md)) llegan a todos en su siguiente actualización.

Un participante tiene hasta tres partes:

1. **Su propio namespace**, que lo aísla de los demás.
2. **El conector**: emisor de credenciales, verificador, pasarela, políticas y listas de confianza ([Arquitectura](arquitecture.md)).
3. **Una capa de tiempo real**, solo en proveedores de datos como AEMET, AVAMET y CHJ: Airflow, Orion-LD, Mintaka y TimescaleDB.

## Tras desplegar un conector

- El DID del participante se registra en el Trust Anchor mediante el [proceso de alta](../getting_started/onboarding.md).
- Los usuarios y roles se configuran en el Keycloak del participante ([Obtener credenciales](keycloak.md)).
- Las ofertas se publican en el [Marketplace](marketplace.md).

Las organizaciones interesadas en desplegar un conector deben contactar con el operador del espacio de datos.

## Páginas relacionadas

- [Arquitectura](arquitecture.md) y [Participantes y servicios](participants_and_services.md).
- [Operación](operations.md).
