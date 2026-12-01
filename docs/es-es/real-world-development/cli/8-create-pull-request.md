---
title: "Lección 8 - Crea y fusiona la solicitud de cambios de la función"
description: "Revisa en conjunto el filtrado, las instrucciones, la habilidad, el perfil de QA y las pruebas; después crea una solicitud de cambios y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones, la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Es hora de revisarlos en conjunto y abrir una solicitud de cambios. Fusionaste por tu cuenta la solicitud de la valoración con estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la función, las actualizaciones de instrucciones y habilidades, y el agente de QA en varias solicitudes de cambios. Para simplificar el taller, has mantenido todo el flujo de trabajo de filtrado y calidad en una sola conversación y rama, y todos esos cambios irán en esta solicitud.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una solicitud de cambios;
- inspeccionarás todos los cambios de la función y las pruebas de verificación;
- crearás la solicitud de filtrado;
- activarás Agent Merge solo después de revisar los cambios y confirmarás que la solicitud se ha fusionado.

## Situación

Durante el flujo de trabajo de filtrado has usado Copilot para planificar, implementar y verificar una función. Ahora Tailspin Toys quiere automatizar el trabajo pendiente de la solicitud, pero mantener bajo el control del desarrollador la autorización para fusionarla.

## Conoce Agent Merge

**Agent Merge** automatiza el trabajo que falta para integrar una solicitud de cambios. Al habilitarlo, Copilot se ocupa de los obstáculos que impiden completar la solicitud: corrige las comprobaciones de integración continua (CI) que fallan, responde a comentarios de revisión y actualiza la rama mediante *rebase* cuando es necesario. Después, habilita la fusión automática de GitHub si la configuración del repositorio lo permite.

Hasta ahora seleccionabas **Merge pull request** por tu cuenta. Agent Merge puede ocuparse de ello. Revisa el trabajo y confirma que está listo antes de activarlo.

## Usa Agent Merge para gestionar la solicitud

Ya has creado todo el código. Ahora revisa los cambios en conjunto, crea la solicitud y deja que Agent Merge se ocupe del resto.

1. Vuelve a tu Codespace.
2. Abre el cuadro de diálogo de agentes con `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una solicitud con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la solicitud. Cuando todas las comprobaciones se superen, la fusionará.
7. Confirma que ves un mensaje de Copilot parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite las aprobaciones obligatorias, la protección de ramas, las colas de fusión, la configuración del repositorio ni los permisos que falten. Si se bloquea, lee el motivo y, cuando el repositorio lo permita, completa manualmente la fusión que ya has revisado.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: la generación de código, las pruebas y la validación y, ahora, el proceso de la solicitud de cambios. En esta lección:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de una solicitud de cambios;
- has inspeccionado todos los cambios de la función y las pruebas de verificación;
- has creado la solicitud de filtrado;
- has activado Agent Merge solo después de revisar los cambios y has confirmado la fusión.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para gestionar el contexto, los modelos, el uso compartido y la delegación opcional en la nube.

## Recursos

- [Gestión de solicitudes de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
