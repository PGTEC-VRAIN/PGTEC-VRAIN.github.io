---
title: Control de acceso
---

## Introducción

Esta página explica cómo se autentica y autoriza una petición a un servicio del espacio de datos, qué componente toma cada decisión y cómo la compra de una oferta en el Marketplace acaba abriendo (o cerrando) el acceso.

El acceso se decide en **tres capas**, cada una de las cuales responde a una pregunta:

| Capa | Pregunta | Dónde está |
|---|---|---|
| 1. Membresía | ¿El emisor de la credencial es miembro del espacio de datos? | **Trusted Issuers Registry (TIR)** central en el Trust Anchor |
| 2. Autorización al servicio | ¿Esta credencial, con estos roles, puede usar los servicios de *este proveedor*? | **Trusted Issuers List (TIL) local** del proveedor, guiada por el **Credentials Config Service (CCS)** |
| 3. Política sobre la petición | ¿Alguna política permite *esta* ruta, método y parte? | **Políticas ODRL** del PAP del proveedor, evaluadas por **OPA** en APISIX |

## Componentes de un conector

| Componente | Función |
|---|---|
| **VCVerifier** | Recibe una presentación verificable (OID4VP), la valida y devuelve un token de acceso (JWT) |
| **Credentials Config Service (CCS)** | Base de datos de «servicios»: qué tipos de credencial acepta cada uno y qué listas de confianza consultar |
| **Trusted Issuers List (TIL local)** | Lista del proveedor con los emisores autorizados a acceder a sus servicios y los atributos que deben llevar (por ejemplo roles) |
| **ODRL-PAP** | Almacena las políticas ODRL del proveedor |
| **OPA** | Evalúa las políticas en cada petición (punto de decisión) |
| **APISIX** | Pasarela que intercepta cada petición, consulta a OPA y la reenvía o la rechaza |
| **API de TM Forum + Contract Management** | Catálogo y ciclo de vida de las compras; escribe políticas y entradas de la TIL cuando se adquiere un producto |

## Tipos de credencial

| Credencial | La tiene | Uso habitual |
|---|---|---|
| `LegalPersonCredential` | Representante de la organización | Acceso al Marketplace, identidad de la organización |
| `ServiceCredential` | Una persona o aplicación | Acceso a los servicios de un proveedor (cuadros de mando, API). Lleva roles como `tetis_user`, `hidris_user`, `citizen` |
| `MachineCredential` | Una máquina | Acceso máquina a máquina (por ejemplo SmartFlow API o API de datos) |

La primera solo se comprueba por membresía (emisor de confianza «*» en el verificador). `ServiceCredential` y `MachineCredential` se comprueban además contra la **TIL local del proveedor**.

## Capa 1: membresía (TIR)

El verificador resuelve el DID del emisor (`did:web:<participante>.<dominio>`), comprueba la firma y consulta el TIR central en `tir.citcom-vrain-dataspace.eu`. Si el emisor no está registrado, no se acepta nada. Un participante se registra tras aprobarse su [alta](../getting_started/onboarding.md); puedes listar los DID registrados con:

```bash
curl -s "https://tir.citcom-vrain-dataspace.eu/v4/issuers?page%5Bsize%5D=100" | jq '[.items[].did]'
```

## Capa 2: autorización al servicio del proveedor (TIL local)

Ser miembro no basta para usar el servicio de un proveedor. Para `ServiceCredential` y `MachineCredential`, el verificador consulta la **TIL local** del proveedor al que se llama. Cada entrada dice: «las credenciales emitidas por el DID X de tipo Y se aceptan si su atributo `roles` toma solo estos valores».

Dos propiedades son importantes:

- **Un rol es un derecho que otorga la compra**, no un permiso básico del usuario. Una credencial con `clearence1` no llega a un servicio si la TIL del proveedor no tiene una entrada para ese emisor.
- **El verificador rechaza una credencial con cualquier rol fuera de la lista permitida.** La entrada de un emisor debe incluir, por tanto, *todos* los roles que llevan sus credenciales (por ejemplo, una credencial ciudadana puede llevar `clearence1`, `hidris_user` y `tetis_user`).

La TIL la escribe Contract Management cuando alguien compra una oferta, y el proveedor en las concesiones manuales. Los ciudadanos no compran ofertas: cada proveedor decide en su lista de confianza y sus políticas qué pueden hacer las credenciales del [emisor ciudadano](https://onboarding.pgtec-vrain-dataspace.eu/ciudadania).

## Capa 3: política ODRL sobre la petición

APISIX envía el contexto de la petición a OPA, que evalúa las políticas ODRL del proveedor. Una política típica dice «una parte con el rol `X` puede usar (`use`) la ruta `Y`». Las políticas de las ofertas compradas añaden una restricción sobre el comprador (`vc:currentParty` igual al DID del comprador) y llevan el identificador del pedido en su `odrl:uid`, para poder eliminarlas si se cancela.

El Marketplace muestra estas políticas en lenguaje natural (por ejemplo, «Los participantes con el rol *tetis_user* pueden usar `/tetis/*`»), con el JSON original tras un icono de información, y el [FDSC Dashboard](dashboard.md) las muestra a los administradores agrupadas por servicio.

## Flujo de compra

1. El proveedor publica una **especificación de producto** con dos características: una *configuración de credenciales* (tipo de credencial y rol requeridos) y una *política de autorización* (ODRL). Consulta [Publicar ofertas](marketplace.md).
2. Un consumidor compra la oferta. El Marketplace central crea un **pedido de producto** en su API de TM Forum.
3. La gestión de contratos del Marketplace avisa a la del **proveedor** (una llamada a `/order/start` en su host).
4. La gestión de contratos del proveedor:
    1. registra el servicio en el **CCS** del verificador si hace falta,
    2. crea o actualiza una entrada en la **TIL** para el emisor del comprador con el rol de la oferta,
    3. escribe la **política ODRL** en el PAP, restringida al comprador.
5. Los usuarios del comprador, con una credencial que tenga ese rol, ya pueden obtener un token y llamar al servicio.

Cuando el pedido pasa a un estado distinto de `completed` (cancelación o finalización), se revierte el proceso y se revoca el acceso.

!!! warning "Qué proveedor gestiona un pedido"

    Todos los conectores están suscritos al TM Forum central, así que cada pedido llega a todos. Cada conector decide si es suyo comprobando el rol de proveedor de la especificación de producto. El Marketplace crea las especificaciones con el rol `seller`, así que los conectores se configuran con `organization.provider.role: seller`; si no, cada conector escribiría políticas de productos ajenos.

Los problemas de acceso habituales se describen en [Operación](operations.md).

## Páginas relacionadas

- [Identidades y credenciales](identities_and_credentials.md) y [DID](did.md).
- [Transacción de datos](verifiable_credentials.md): recorrido manual para obtener una credencial, presentarla y llamar a un servicio.
- [Marketplace](marketplace.md): publicar ofertas con credenciales y políticas ODRL.
- [FDSC Dashboard](dashboard.md).
