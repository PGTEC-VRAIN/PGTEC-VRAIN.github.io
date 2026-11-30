---
title: Operación y resolución de problemas
---

## Introducción

Esta página recoge los problemas más habituales al usar el espacio de datos y qué revisar. Cada entrada sigue el esquema *síntoma → qué comprobar*.

## Comprobaciones rápidas

Estos endpoints públicos indican si un participante está bien publicado y registrado:

```bash
curl -s https://<participant>.pgtec-vrain-dataspace.eu/.well-known/did.json | head -c 200
curl -s https://tir.citcom-vrain-dataspace.eu/v4/issuers | head -c 200
```

## Acceso y credenciales

### Un servicio rechaza a un usuario aunque la credencial es válida

1. **¿La credencial lleva el rol?** Una `ServiceCredential` o `MachineCredential` necesita el rol que concede la oferta (por ejemplo `tetis_user`).
2. **¿Se emitió la credencial después de asignar el rol?** Los roles solo aparecen en las credenciales emitidas después: pide una nueva.
3. **¿Ha terminado la compra?** El pedido debe estar en `completed` en el Marketplace.
4. **¿Sigue rechazada?** Espera un par de minutos y pide al proveedor del servicio que revise el acceso de tu organización.

## Compras en el Marketplace { #purchases-in-the-marketplace }

Si una compra no concede acceso, revisa:

1. **Estado del pedido.** El acceso solo se concede con el pedido en `completed`. Cualquier otro estado se trata como una parada (revocación), así que no devuelvas un pedido completado a `inProgress` para reintentarlo.
2. **Perfil de la organización del proveedor.** Debe incluir los datos de contract-management descritos en [Publicar ofertas](marketplace.md). Sin ellos no se crea el acceso.
3. **Especificación de producto.** La configuración de credenciales y la política ODRL deben guardarse tal cual, sin envolverlas en otra estructura.
4. **Notificaciones por correo.** Una organización sin correo de contacto en su perfil no las recibe.

## Acceso con certificado digital

Si el navegador no pide un certificado, comprueba que está instalado en el navegador y recarga la página. Consulta [Cartera custodiada](custodial_wallet.md).

## Páginas relacionadas

- [Control de acceso](access_control.md), [Marketplace](marketplace.md) y [Red y certificados](network_and_certificates.md).
