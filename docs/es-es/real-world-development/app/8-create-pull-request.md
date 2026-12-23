---
title: "Lección 8 - Crea y combina la PR de la función"
description: "Revisa conjuntamente el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas; después, autoriza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación del filtrado, las actualizaciones de las instrucciones y la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una sola rama. Es hora de revisarlos conjuntamente y abrir una solicitud de incorporación de cambios. Has combinado personalmente la solicitud de incorporación de cambios (PR) de valoración por estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente dividiríamos la función, las actualizaciones de instrucciones y la habilidad, y el agente de control de calidad en varias PR. Para simplificar el taller, has mantenido todo el flujo de trabajo de filtrado y calidad en una sola sesión y rama; todo ese trabajo se incluirá en esta PR.

En esta lección, aprenderás a:

- conocer Agent Merge y cómo automatiza el ciclo de vida de la combinación.
- inspeccionar la PR de la función y las pruebas de verificación.
- autorizar Agent Merge solo después de revisar los cambios y confirmar que la PR se ha combinado.

## Escenario

A lo largo del flujo de trabajo de filtrado, has utilizado Copilot para planificar, implementar y verificar una función. Ahora Tailspin Toys quiere automatizar el trabajo restante de la PR, pero mantener la autorización de combinación bajo el control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante para incorporar una solicitud de incorporación de cambios en la aplicación GitHub Copilot. Al habilitarlo, la sesión de la aplicación lee la PR y resuelve los impedimentos: corrige comprobaciones de integración continua (CI) fallidas, responde a comentarios de revisión y vuelve a aplicar la base si es necesario. La combina en cuanto GitHub lo permite. Se ejecuta en segundo plano, sigue activo al reiniciar la aplicación y se desactiva cuando se combina la solicitud.

Hasta ahora has seleccionado **Merge pull request** manualmente. Agent Merge puede encargarse de ello, pero su capacidad para editar código y combinar todavía requiere tu autorización explícita. Revisa las acciones permitidas y el trabajo antes de conceder permiso para combinar.

## Utiliza Agent Merge para gestionar la PR

Ya has creado y revisado todo el código. Vamos a dejar que Agent Merge gestione el proceso de la PR.

1. Utiliza el selector de agentes para seleccionar **Default agent**.
2. Selecciona el menú desplegable junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambiará a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Elegir la opción en el menú desplegable no lo inicia por sí solo.

El proceso de Agent Merge comenzará. Se encargará de:

- crear la solicitud de incorporación de cambios con un título y una descripción.
- si has iniciado la sesión desde una incidencia, hacer referencia a ella en el cuerpo de la descripción.
- volver a aplicar la base o gestionar posibles conflictos de combinación con la rama de destino.
- supervisar la integración continua y comprobar que se superen todas las comprobaciones.
- supervisar los comentarios de otros desarrolladores o de la revisión de código de Copilot y actualizar el código para resolverlos.
- combinar automáticamente la PR una vez que todo se haya completado correctamente, si así lo autorizas.

Dejemos que Agent Merge también combine la PR cuando se hayan superado todas las comprobaciones.

5. Revisa las diferencias de la PR y las pruebas de verificación antes de conceder permiso para combinar.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Comprueba que esté marcada la opción **Merge pull request**.
8. Pide explícitamente al agente que combine la PR:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Supervisa el progreso y resuelve los impedimentos que se comuniquen. Antes de continuar, confirma que el estado de la PR sea **Merged**; habilitar el permiso de combinación o tener un agente en ejecución no confirma que la PR se haya combinado.

> [!IMPORTANT]
> Agent Merge no evita las protecciones del repositorio ni los permisos que falten. Resuelve esos impedimentos antes de continuar.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo, como la generación, las pruebas y la validación del código, y ahora también el proceso de solicitudes de incorporación de cambios. En concreto:

- has conocido Agent Merge y cómo automatiza el ciclo de vida de la combinación.
- has inspeccionado la PR de la función y las pruebas de verificación.
- has autorizado Agent Merge solo después de revisar los cambios y has confirmado que la PR se ha combinado.

A continuación, [utilizarás un lienzo existente y crearás uno de clasificación][next-lesson] para explorar una forma más completa de examinar, planificar y visualizar el trabajo con el agente.

## Recursos

- [Gestionar incidencias y solicitudes de incorporación de cambios con la aplicación GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
