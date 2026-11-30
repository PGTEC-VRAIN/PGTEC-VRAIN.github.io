## Identidades y credenciales verificables

El espacio de datos de PGTEC necesita una forma fiable de identificar a las organizaciones, servicios y componentes técnicos que participan en él. Esta capa de identidad es la base de la gobernanza, el control de acceso y la auditabilidad.

Esta página describe a alto nivel cómo se usan las identidades y las credenciales verificables. Para los formatos de DID y cómo generarlos con Docker, consulta [Identificadores descentralizados](did.md).

### Roles en el espacio de datos

Desde el punto de vista de la identidad y el acceso, los roles principales son:

- <strong>Operador del espacio de datos</strong>   
  Gestiona los servicios centrales, define las reglas de gobernanza y opera la infraestructura compartida.

- <strong>Proveedor de datos</strong>   
  Publica datos climáticos, hidrológicos o de riesgo con los modelos de información e interfaces acordados.

- <strong>Consumidor de datos</strong>   
  Accede a datos y servicios para visualización, modelado, apoyo a la decisión o investigación.

- <strong>Proveedor de servicios</strong>  
  Ofrece aplicaciones o servicios analíticos que funcionan sobre los datos de PGTEC (por ejemplo, alerta temprana o simulaciones hidrológicas).

- <strong>Integrador técnico</strong>     
  Desarrolla y opera conectores, flujos o adaptadores que enlazan sistemas externos con el espacio de datos.

Cada organización puede tener uno o varios de estos roles, y el sistema de identidad y credenciales debe reflejarlo.

## Identificadores descentralizados en PGTEC

Para representar identidades de forma portable y verificable criptográficamente, PGTEC usa identificadores descentralizados (DID). Un DID:

- Es un identificador con forma de URI, único a nivel global y persistente
- Se resuelve a un documento DID con claves públicas y endpoints de servicio
- No depende de un único registro central ni de una autoridad de certificación

Las organizaciones pueden unirse con **cualquier método DID**, aunque **se recomienda did:web**. Estos son los dos métodos usados en PGTEC:

- <strong>did:web</strong>, que vincula las identidades a dominios web y a la infraestructura HTTPS existente. Es el método recomendado para organizaciones: los participantes desplegados por el espacio de datos usan `did:web:<participante>.pgtec-vrain-dataspace.eu`, y su documento DID se sirve en `https://<participante>.pgtec-vrain-dataspace.eu/.well-known/did.json`.
- <strong>did:key</strong>, que deriva el identificador directamente de la clave pública. Se usa para personas y pruebas, por ejemplo la identidad que la [cartera custodiada](custodial_wallet.md) crea para cada persona.

Los detalles prácticos de did:web y did:key, con ayudas basadas en Docker, están en [Identificadores descentralizados](./did.md).

## Credenciales verificables

Sobre los DID, el espacio de datos usa credenciales verificables para expresar afirmaciones sobre las identidades de forma estandarizada.

Una credencial verificable suele contener:

- El identificador del emisor (el DID de quien la emite)
- El identificador del sujeto (el DID de la entidad de la que habla)
- Un conjunto de atributos (por ejemplo, roles o permisos)
- Pruebas criptográficas que permiten a cualquier verificador comprobar su autenticidad e integridad

Las credenciales verificables están diseñadas para ser:

- Legibles por máquina e interoperables entre sistemas
- Selectivas, de modo que el titular revele solo lo necesario
- Verificables sin contactar cada vez con el emisor, usando las claves públicas de los documentos DID

### Tipos de credencial en PGTEC

El espacio de datos usa actualmente tres tipos de credencial, emitidos por el Keycloak de cada participante ([Obtener credenciales](keycloak.md)):

| Credencial | Sujeto | Finalidad |
|---|---|---|
| `LegalPersonCredential` | Representante de una organización | Identifica a la organización; se usa, por ejemplo, para entrar en el Marketplace como proveedor o consumidor |
| `ServiceCredential` | Una persona o aplicación | Da acceso a los servicios de un proveedor. Lleva los **roles** (`tetis_user`, `hidris_user`, `smartflow_user`, `citizen`...) que comprueban las políticas del proveedor |
| `MachineCredential` | Una máquina o proceso | Acceso máquina a máquina a las API |

Otros tipos descritos en el diseño del espacio de datos (membresía, delegación, certificación del conector) aún no se emiten. Todas las credenciales siguen el mismo patrón de emisor, sujeto, atributos y prueba.

Los roles son un **derecho adquirido**: no se dan a todos los usuarios por defecto, sino que se vinculan a lo que una organización puede hacer, en muchos casos porque ha comprado una oferta. Consulta [Control de acceso](access_control.md).

### Ciclo de vida de las credenciales

El modelo de identidad y credenciales sigue un ciclo de vida sencillo:

1. <strong>Registro</strong>     
   Una organización solicita el alta en el [portal de Onboarding](../getting_started/onboarding.md) con su DID (se recomienda `did:web`) y firma el acuerdo de adhesión. Tras la aprobación de un administrador, su DID se registra en el Trust Anchor.

2. <strong>Emisión</strong>     
   El Keycloak del participante (OID4VC) firma las credenciales de sus usuarios con la clave DID del participante. No hay un emisor central único: cada participante registrado emite para sus usuarios. Las personas sin conector reciben su credencial del [emisor ciudadano](https://onboarding.pgtec-vrain-dataspace.eu/ciudadania) (`keycloak-ciudadania`).

3. <strong>Almacenamiento</strong>     
   El titular guarda las credenciales en una cartera de su dispositivo o, si entra con certificado digital, en la [cartera custodiada](custodial_wallet.md).

4. <strong>Presentación</strong>     
   Al acceder a datos o servicios, el titular presenta una o varias credenciales para demostrar que tiene los roles o permisos necesarios.

5. <strong>Verificación</strong>     
   El verificador del proveedor comprueba las pruebas, resuelve el documento DID del emisor, lo busca en el Trust Anchor y en su lista de confianza local, y después APISIX y OPA aplican las políticas ODRL ([Control de acceso](access_control.md)).

6. <strong>Revocación y actualización</strong>     
   Las credenciales se pueden revocar o sustituir si cambian los roles, se retira el acceso o se detectan errores.

### Identidades y credenciales para el control de acceso

En el espacio de datos de PGTEC, los servicios usan identidades y credenciales para decidir el acceso. El patrón habitual es:

- Autenticar a quien llama con su DID y su material criptográfico
- Pedir credenciales verificables que demuestren roles o atributos concretos
- Evaluarlas contra la política local (por ejemplo, «solo quien tenga una credencial válida de proveedor de datos de la región X puede publicar entidades en este contexto»)
- Conceder o denegar la operación según el resultado

Este enfoque permite:

- Un control de acceso detallado e independiente de cualquier plataforma
- Reglas de gobernanza explícitas en credenciales y políticas
- Mejor trazabilidad de quién accedió a qué y con qué autorización

## Estado actual

La capa de identidad está **en funcionamiento** en el espacio de datos de PGTEC:

- Cada participante tiene un DID registrado en el Trust Anchor.
- El Keycloak de cada participante emite `LegalPersonCredential`, `ServiceCredential` y `MachineCredential` con OID4VC. Se admiten carteras compatibles con OID4VCI/OID4VP, como la cartera de referencia EUDI y Lissi.
- Quien no tiene cartera puede entrar con certificado digital (FNMT/ACCV) mediante la cartera custodiada.
- El acceso a los servicios se decide con las credenciales, las listas de confianza locales de los proveedores y las políticas ODRL.

Sigue evolucionando: la revocación y actualización de credenciales, los esquemas de nuevos tipos de credencial y el descubrimiento de emisores cuando los participantes están en clústeres distintos. El proceso de alta se describe en [Unirse al espacio de datos](../getting_started/join_data_space.md).
