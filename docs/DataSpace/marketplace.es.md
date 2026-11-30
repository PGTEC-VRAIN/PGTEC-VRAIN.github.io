---
hide:
  - toc
title: Marketplace
---

## Introducción

El espacio de datos de PGTEC incluye un marketplace central donde los proveedores publican sus datos y servicios como ofertas gobernadas. Publicar una oferta hace que el recurso se pueda descubrir y aplica las políticas de acceso definidas por el proveedor, incluidos los requisitos de credenciales y las políticas de uso ODRL.

Esta sección describe el proceso completo para publicar una oferta de datos. El ejemplo usa **VRAIN** como participante proveedor, con la interfaz en inglés.

El marketplace está en [marketplace.pgtec-vrain-dataspace.eu](https://marketplace.pgtec-vrain-dataspace.eu). Su interfaz está disponible en **español e inglés** e incluye una sección **Guides** (`/guides`) con ayuda paso a paso para proveedores y consumidores.

Tras iniciar sesión, la publicación tiene tres etapas principales:

1. Crear una **especificación de producto**, que define qué se ofrece y sus políticas de acceso.
2. Crear un **catálogo**, que agrupa una o varias ofertas bajo un nombre. En PGTEC cada proveedor tiene su catálogo, que es como los consumidores filtran las ofertas por proveedor.
3. Crear una **oferta de producto**, que une la especificación y el catálogo en una oferta publicada y consumible.

!!! tip "Antes de empezar"

    - Tu organización debe ser miembro del espacio de datos ([Alta en el espacio de datos](../getting_started/onboarding.md)) y su conector debe estar en funcionamiento.
    - El perfil de la organización en el marketplace debe incluir los datos de **contract-management** de tu conector. Sin ellos no se te pueden notificar las compras. Los valores son el *Client ID* `contract-management`, los *Scopes* `external-marketplace` y la dirección `https://contract-management-<participante>.pgtec-vrain-dataspace.eu`. La sección Guides del marketplace los muestra.
    - Añade **nombre** y **descripción** al perfil de la organización (un nombre legible en lugar del DID) y un **correo** de contacto: el nombre se muestra a los consumidores y el correo recibe las notificaciones de pedidos.

## Publicar una oferta de datos

### 1º: Iniciar sesión en el Marketplace

Accede al marketplace central e inicia sesión con una credencial verificable. Hay dos formas:

- **Cartera**: presenta la credencial guardada en la cartera del proveedor. El acceso usa el protocolo OID4VC, así que el usuario debe presentar la credencial emitida por su Keycloak (consulta [Keycloak y Lissi Wallet](keycloak.md)).
- **Certificado digital**: elige la opción de certificado y selecciona tu certificado FNMT/DNIe/ACCV. La [cartera custodiada](custodial_wallet.md) presenta la credencial en tu nombre.

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_login.png" alt="Acceso al Marketplace: certificado digital o cartera" width="460" height="auto">
</div>

Una vez dentro, abre el menú de usuario y selecciona **My Offerings**:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_user_menu.png" alt="Menú de usuario del marketplace con la entrada My Offerings" width="390" height="auto">
</div>

El menú lateral de *My offerings* da acceso a los catálogos, las ofertas de producto y las especificaciones. Cada lista tiene una pestaña por estado.

### 2º: Crear una especificación de producto

La especificación de producto describe el recurso ofrecido: sus metadatos, características y políticas de acceso.

En *My offerings*, selecciona **Products** (en *Specifications*) y pulsa **Add new product specification**:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_product_specs.png" alt="Lista de especificaciones de producto" width="100%" height="auto">
</div>

El formulario tiene ocho pasos. Avanza con **Save and continue**.

**General info**: el nombre de la especificación y una imagen del producto (ambos obligatorios), y adjuntos opcionales.

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_spec_general.png" alt="Especificación: información general" width="100%" height="auto">
</div>

**Product details**: la descripción del producto y cómo funciona (ambos obligatorios). En la descripción, explica qué ofreces y añade el enlace al servicio.

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_spec_details.png" alt="Especificación: detalles del producto" width="100%" height="auto">
</div>

**Dataspace configuration**: aquí se define el acceso al producto, con dos entradas.

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_spec_dataspace.png" alt="Especificación: configuración del espacio de datos con las dos políticas" width="100%" height="auto">
</div>

Pulsa **Add dataspace configuration** para cada una, ponle nombre, elige su tipo, pega el valor JSON y guarda:

- **Credentials configuration**: vincula la especificación con el Credential Config Service del proveedor, definiendo el tipo de credencial y el rol necesarios para acceder al servicio.
- **Authorization policy**: adjunta una política ODRL que restringe quién puede acceder al dato o servicio.

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_spec_dataspace_dialog.png" alt="Diálogo para añadir una configuración del espacio de datos" width="560" height="auto">
</div>

El JSON de ambas entradas se muestra a los consumidores en lenguaje natural, con el original disponible tras un icono de información. La sección Guides tiene plantillas de políticas (acceso por rol, por organización...). Consulta más abajo [Escribir políticas](#writing-policies).

El resto de pasos (opciones de configuración, especificaciones de servicio y recurso, preguntas frecuentes y perfil de cumplimiento) completan la descripción del producto. Termina el formulario para crearlo.

!!! warning "Valida la especificación de producto"

    Una especificación nueva queda en la pestaña **Draft** (borrador). Abre su menú de acciones (⋮) y selecciona **Validate**; pasa a la pestaña **Validated** y ya se puede usar en una oferta.

### 3º: Crear un catálogo

Un catálogo agrupa una o varias ofertas de producto bajo un nombre visible en el marketplace.

En *My offerings*, selecciona **Catalogues** y pulsa **Add new catalogue**:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_catalogues.png" alt="Lista de catálogos" width="100%" height="auto">
</div>

Rellena el nombre y la descripción y pulsa **Next step**:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_catalogue_new.png" alt="Creación de un catálogo" width="100%" height="auto">
</div>

Revisa el resumen y pulsa **Create catalogue**:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_catalogue_summary.png" alt="Resumen del nuevo catálogo" width="100%" height="auto">
</div>

!!! warning "Publica el catálogo"

    El catálogo se crea como **borrador**. Publícalo desde su menú de acciones (⋮) con **Publish**, para que sea visible en el marketplace y se puedan encontrar sus ofertas.

### 4º: Crear una oferta de producto

La oferta de producto es la entrada publicada en el marketplace. Une la especificación y el catálogo y define las condiciones en las que los consumidores pueden pedir acceso.

En *My offerings*, selecciona **Product offers** y pulsa **New product offer**:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_offers.png" alt="Lista de ofertas de producto" width="100%" height="auto">
</div>

**Paso 1, General info**: el nombre de la oferta, la especificación creada antes, el catálogo y un resumen breve.

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_offer_general.png" alt="Oferta: información general" width="100%" height="auto">
</div>

**Paso 2, Category**: la categoría de la oferta y, opcionalmente, etiquetas.

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_offer_category.png" alt="Oferta: categoría" width="100%" height="auto">
</div>

**Paso 3, Terms & Conditions**: las condiciones de uso que el consumidor debe aceptar antes de pedir la oferta. Puedes escribirlas o subir un documento.

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_offer_terms.png" alt="Oferta: términos y condiciones" width="100%" height="auto">
</div>

**Paso 4, Price plans**: elige gratis (**Free**), precio a medida o de pago en línea.

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_offer_price.png" alt="Oferta: planes de precio" width="100%" height="auto">
</div>

**Paso 5, Procurement mode**: elige cómo obtienen los consumidores la oferta y pulsa **Create offer**.

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt_offer_procurement.png" alt="Oferta: modo de adquisición" width="100%" height="auto">
</div>

!!! warning "Publica la oferta de producto"

    La oferta se crea como **borrador** y los consumidores aún no la ven. Publícala desde su menú de acciones (⋮) con **Publish**. Solo entonces aparece en el marketplace.

## Ejemplo: Marketplace de PGTEC

La captura siguiente muestra, como ejemplo, varias ofertas de datos y servicios climáticos publicadas por distintos participantes del espacio de datos:

<div style="text-align: center;">
<img src="../../../assets/images/dataspace/mkt.png" alt="Marketplace de PGTEC: ofertas publicadas por los participantes" width="100%" height="auto">
</div>

## Escribir políticas { #writing-policies }

El acceso a una oferta se define con dos documentos JSON:

- **Configuración de credenciales**: qué tipo de credencial y qué rol del emisor se requieren.
- **Política de autorización (ODRL)**: qué ruta y método se pueden usar y quién puede hacerlo.

Esta es la política que abre el servicio Water4Cast del IIAMA a quien tenga una `ServiceCredential` con el rol `clearence1` emitida por el propio IIAMA:

```json
{
  "@id": "https://iiama.pgtec-vrain-dataspace.eu/policy/iiama/water4cast-access",
  "odrl:uid": "https://iiama.pgtec-vrain-dataspace.eu/policy/iiama/water4cast-access",
  "@type": "odrl:Policy",
  "odrl:permission": {
    "odrl:assigner": "did:web:iiama.pgtec-vrain-dataspace.eu",
    "odrl:action": "odrl:use",
    "odrl:target": {
      "@type": "odrl:AssetCollection",
      "odrl:source": "urn:asset",
      "odrl:refinement": {
        "@type": "odrl:Constraint",
        "odrl:leftOperand": "http:path",
        "odrl:operator": "http:isInPath",
        "odrl:rightOperand": {
          "@value": "/water4cast",
          "@type": "xsd:string"
        }
      }
    },
    "odrl:assignee": {
      "@type": "odrl:PartyCollection",
      "odrl:source": "urn:user",
      "odrl:refinement": {
        "@type": "odrl:LogicalConstraint",
        "odrl:and": [
          {
            "@type": "odrl:Constraint",
            "odrl:leftOperand": "vc:currentParty",
            "odrl:operator": "odrl:eq",
            "odrl:rightOperand": {
              "@value": "did:web:iiama.pgtec-vrain-dataspace.eu",
              "@type": "xsd:string"
            }
          },
          {
            "@type": "odrl:LogicalConstraint",
            "odrl:and": [
              {
                "@type": "odrl:Constraint",
                "odrl:leftOperand": "vc:role",
                "odrl:operator": "odrl:hasPart",
                "odrl:rightOperand": {
                  "@value": "clearence1",
                  "@type": "xsd:string"
                }
              },
              {
                "@type": "odrl:Constraint",
                "odrl:leftOperand": "vc:type",
                "odrl:operator": "odrl:hasPart",
                "odrl:rightOperand": {
                  "@value": "ServiceCredential",
                  "@type": "xsd:string"
                }
              }
            ]
          }
        ]
      }
    }
  },
  "@context": {
    "odrl": {
      "@id": "http://www.w3.org/ns/odrl/2/",
      "@prefix": true
    },
    "dome-op": {
      "@id": "https://github.com/DOME-Marketplace/dome-odrl-profile#",
      "@prefix": true
    },
    "xsd": {
      "@id": "http://www.w3.org/2001/XMLSchema#",
      "@prefix": true
    },
    "json": {
      "@id": "https://odrl-pap.io/json#",
      "@prefix": true
    },
    "dspace": {
      "@id": "https://w3id.org/dspace/2024/1/",
      "@prefix": true
    },
    "vc": {
      "@id": "https://www.w3.org/2018/credentials#",
      "@prefix": true
    },
    "http": {
      "@id": "https://github.com/SEAMWARE/odrl-pap/http#",
      "@prefix": true
    }
  }
}
```

Cómo leerla:

- `odrl:target` es el recurso: cualquier petición cuya ruta esté dentro de `/water4cast` (`http:isInPath`).
- `odrl:assignee` es quién puede usarlo: una credencial cuya parte actual sea `did:web:iiama…` (`vc:currentParty`), **y** que lleve el rol (`vc:role`) y sea de tipo `ServiceCredential` (`vc:type`).
- Las políticas creadas por una compra tienen la misma forma, con el DID del comprador como `vc:currentParty` y el identificador del pedido añadido a `odrl:uid`, lo que permite revocar el acceso si se cancela.

A tener en cuenta:

- Toda política necesita un `odrl:uid`.
- Un objetivo de tipo `AssetCollection` necesita un refinamiento (aquí, la ruta).
- El almacén de políticas rechaza una lista de restricciones con **un solo** elemento (`Only @list is supported`): escribe un `odrl:and` explícito con al menos dos restricciones, o usa una única restricción sin lista.
- Declara el prefijo `xsd` en el `@context`.
- La política se aplica solo al conector del proveedor. Cómo se combinan las tres capas (emisor, lista local y política) se explica en [Control de acceso](access_control.md).

## Adquirir una oferta (consumidores)

El marketplace tiene una [guía paso a paso para consumir datos y servicios](https://marketplace.pgtec-vrain-dataspace.eu/guides?g=consume). En resumen:

1. Inicia sesión en el marketplace con la credencial de tu organización.
2. Busca en el catálogo (puedes filtrar por proveedor o categoría y ordenar) y abre una oferta: la página muestra la descripción, las condiciones y las políticas de acceso en lenguaje natural.
3. Acepta las condiciones y pide la oferta.
4. Se avisa al proveedor y su conector registra el acceso de tu organización (una entrada en la lista de confianza y una política restringida a tu organización). Al terminar, el pedido pasa a `completed`.
5. Las personas de tu organización con una credencial con el rol de la oferta ya pueden usar el servicio. No necesitan volver a comprarlo.

Tu pedido y su estado aparecen en tu perfil. Cancelar o finalizar un pedido revoca el acceso.

## Notificaciones

Cuando las notificaciones por correo están activadas, la plataforma envía mensajes a:

- **Proveedores**: un nuevo pedido de una de sus ofertas.
- **Compradores**: confirmación del pedido y cada cambio de estado.
- **Administradores**: un resumen mensual de actividad.

Los mensajes van al **correo** de contacto del perfil de la organización; sin correo no se reciben notificaciones. La plataforma detecta pedidos y cambios de estado consultando periódicamente la API de TM Forum, así que también se notifican los cambios hechos por Contract Management.

## Problemas con una compra

Si el proveedor no recibe el pedido o no se concede el acceso, sigue la lista de comprobación de [Operación](operations.md#purchases-in-the-marketplace).
