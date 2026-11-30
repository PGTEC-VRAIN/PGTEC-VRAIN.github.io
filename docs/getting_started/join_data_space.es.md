# Unirse al espacio de datos
## Unirse al espacio de datos de PGTEC

Esta página explica cómo pueden participar las organizaciones en el espacio de datos de PGTEC.

El enfoque está alineado con otras iniciativas europeas de espacios de datos, en las que el acceso se basa en identidades digitales de confianza y en el despliegue de conectores interoperables.

## Roles de participación

Hay varias formas de interactuar con PGTEC:

- <strong>Consumidor de datos</strong>    
  Organización que quiere reutilizar datos de PGTEC (por ejemplo en cuadros de mando, herramientas de apoyo a la decisión o investigación).

- <strong>Proveedor de datos</strong>    
  Organización que quiere publicar en PGTEC sus propios datos climáticos, hidrológicos o de riesgo usando los Smart Data Models acordados.

- <strong>Proveedor de servicios</strong>  
  Socio que construye aplicaciones sobre PGTEC, como servicios de alerta temprana, plataformas de modelado o herramientas de analítica.

Los requisitos técnicos y de gobernanza dependen del rol elegido.

## ¿Qué necesitarás?

Para participar en el espacio de datos con tu propio conector necesitas dos elementos principales (en modo ciudadano no necesitas ninguno, consulta [más abajo](#joining-as-a-citizen)):

1. <strong>Una identidad digital de la organización</strong>    
   Suele materializarse en una credencial verificable o un certificado digital que identifica de forma única a tu organización y sus roles en el espacio de datos. Componentes como los emisores de credenciales y los Trust Anchor gestionan estas credenciales.

2. <strong>Un conector de espacio de datos</strong>    
   Software desplegado en tu propia infraestructura que gestiona la autenticación, la autorización y el intercambio de datos con el resto del ecosistema. En los espacios de datos basados en FIWARE hay implementaciones de referencia de código abierto.

PGTEC sigue este patrón: las organizaciones se conectan con componentes estándar y reutilizables (el FIWARE Data Space Connector, desplegado desde un módulo de Terraform compartido) en lugar de integraciones a medida. La identidad de la organización es un DID registrado en el Trust Anchor (se acepta cualquier método y se recomienda `did:web`), y las credenciales las emite el Keycloak del propio participante ([Identidades y credenciales](../DataSpace/identities_and_credentials.md)).

## Cómo unirse

Hay distintas formas de participar en el espacio de datos. Estos son los procesos detallados.

### Unirse como ciudadano { #joining-as-a-citizen }

Si quieres usar los servicios como persona, también si perteneces a una organización consumidora, **no** necesitas desplegar un conector ni tener un DID. El emisor ciudadano (`keycloak-ciudadania`) emite tu credencial verificable:

1. En el [portal de Onboarding](https://onboarding.pgtec-vrain-dataspace.eu/submit) elige *Ciudadano* e indica tu nombre y correo electrónico.
2. Recibes un correo con tu usuario, una contraseña temporal y un enlace para obtener tu credencial.
3. Instala Lissi Wallet en el móvil y guarda en ella la credencial.
4. Abre un servicio (por ejemplo TETIS) e inicia sesión con tu cartera.

La guía completa está en [cómo unirse como ciudadano](https://onboarding.pgtec-vrain-dataspace.eu/ciudadania). Cada proveedor decide qué pueden hacer los ciudadanos en sus servicios, y los ciudadanos no compran ofertas en el Marketplace.

### Unirse como consumidor de datos

Una organización consumidora puede elegir entre dos opciones:

- **Modo ciudadano**, sin desplegar nada: sus miembros se unen [como ciudadanos](#joining-as-a-citizen) y usan los servicios que los proveedores abren a la ciudadanía. En este modo no se pueden comprar ofertas en el Marketplace.
- **Conector propio**: la organización se une al espacio de datos con su DID, emite sus propias credenciales y adquiere ofertas en el Marketplace.

Con conector propio, los pasos son:

1. <strong>Solicitar el alta</strong>    
   Usa el [portal de Onboarding](onboarding.md): rellena los datos y el DID de tu organización y sube el acuerdo de adhesión firmado. Puedes seguir la solicitud con el identificador que recibes.

2. <strong>Obtener credenciales</strong>    
   Cuando los administradores aprueban la solicitud, tu DID se registra en el Trust Anchor. A partir de entonces tus usuarios obtienen sus credenciales del emisor de tu organización ([Obtener credenciales](../DataSpace/keycloak.md)). El acceso con certificado digital está disponible mediante la [cartera custodiada](../DataSpace/custodial_wallet.md).

3. <strong>Buscar y adquirir ofertas</strong>    
   Explora el [Marketplace](https://marketplace.pgtec-vrain-dataspace.eu) y solicita las ofertas que necesites siguiendo la [guía para consumir datos y servicios](https://marketplace.pgtec-vrain-dataspace.eu/guides?g=consume). Añade un correo de contacto al perfil de tu organización para recibir notificaciones. Cuando el pedido se completa, tu organización tiene acceso con el rol de la oferta.

4. <strong>Usar los datos y servicios</strong>    
   Llama a las API con tus credenciales, como se muestra en [Transacción de datos](../DataSpace/verifiable_credentials.md), o abre los cuadros de mando. Los datos siguen los Smart Data Models descritos en la documentación.

### Unirse como proveedor de datos

Si quieres aportar datos a PGTEC, al proceso del consumidor se añaden estas tareas:

1. <strong>Alinearse con los Smart Data Models</strong>   
   Relaciona tus estructuras de datos internas con los Smart Data Models de PGTEC para que tu información se interprete de forma coherente.

2. <strong>Implementar la ingesta</strong>   
   Reutiliza o adapta los scripts de ingesta de una capa de tiempo real, o equivalentes, para obtener o recibir tus datos y transformarlos en entidades de PGTEC.

3. <strong>Desplegar tu conector</strong>  
   El conector de un participante se despliega con el módulo compartido (una carpeta del participante con unas pocas variables), en su propio namespace, junto con una capa de tiempo real si publicas datos ([Despliegue](../DataSpace/deployment.md)). Incluye tu Keycloak como emisor de credenciales y tu pasarela.

4. <strong>Publicar tus ofertas</strong>  
   Crea la especificación de producto con su configuración de credenciales y su política ODRL, un catálogo y la oferta ([Publicar ofertas](../DataSpace/marketplace.md)). Define en qué condiciones se puede acceder a tus datos, incluidas las licencias, la conservación y las restricciones de uso.

5. <strong>Administrarlo</strong>  
   Usa el [FDSC Dashboard](../DataSpace/dashboard.md) para revisar tus políticas y emisores de confianza y ver quién usa tus servicios.

## Estado actual

PGTEC está **en producción**: el espacio de datos, el Marketplace y el proceso de alta están disponibles, y hay varios participantes conectados ([Participantes y servicios](../DataSpace/participants_and_services.md)). Ten en cuenta que:

- Los administradores del espacio de datos revisan manualmente las solicitudes de alta.
- Parte de la configuración del lado del proveedor (por ejemplo, dar acceso a un servicio a un nuevo emisor) la sigue haciendo el operador.
- Los endpoints, las políticas y los detalles de gobernanza pueden cambiar a medida que evoluciona el espacio de datos, y esta documentación se actualiza con ellos.

Mientras se revisa tu solicitud, puedes:

- Explorar el [Marketplace](https://marketplace.pgtec-vrain-dataspace.eu) y la página de [Participantes y servicios](../DataSpace/participants_and_services.md).
- Revisar las secciones de [Fuentes de datos](../data_sources/index.md) y [Smart Data Models](../SmartDataModels/index.md) para preparar tus sistemas.

Para cualquier consulta, contacta con la coordinación de PGTEC a través de la información de contacto de la web principal del proyecto.
