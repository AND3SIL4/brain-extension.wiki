# Personal Brain Extension to Manage All Useful Resources

This page serves as a central hub for tracking all pending tasks and to-dos. Here you will find a comprehensive overview of your personal responsibilities, deadlines, and ongoing projects, helping you stay organized and focused on your priorities.

- [ ]  Correos electrónicos (priorizar urgentes/importantes).
- [ ]  Diligenciar tiempos de Click-Up y Formulario de ocupación.
- [ ]  Mensajes en herramientas como Teams, Slack, etc. Consolidación de actas de reuniones.
- [ ]  Revisar reuniones programadas y realizar actas según sea necesario.
- [ ]  Realizar Kata para entrenamiento.
- [ ]  Revisar backlog / lista de pendientes

## Git Useful Commands

```bash
git switch -c fix/error-logging develop
git checkout -b fix/error-logging develop
git log --graph --oneline --decorate --all
git merge --no-ff fix/error-logging
git branch -d fix/error-logging
git push origin --delete fix/error-logging
git clone --branch <nombre-del-tag> <URL-del-repositorio>
```

---

<details>
  <summary>Step-by-step to deploy any project to production</summary>

    1. Configurar navegador en caso de no tener la configuración recomendada
        1. No traducir las paginas
        2. No guardar contraseñas
        3. No rellenar o auto sugerir los correos, direcciones, etc.
    2. Exportar bots, globales, paquetes externos
    3. Importar exports
        1. Importar también los paquetes externos (dependencias externas bot)
    4. Ejecución HU00 para construcción de carpetas locales
    5. Validación de credenciales en el baúl
        1. Redireccionamiento de credencial sophia en UAMS
    6. Configuración de variables de entorno para el ambiente de producción
        1. Reubicación de discos para las carpetas. Disco E
        2. Configuración redireccionamiento de logs en file server
    7. Ejecución prueba en aplicativos y envío de mensajes por notificalo Email
    8. Realizar pruebas de ejecución (Accesos primarios):
        1. Validador De Usuarios
        2. Meditrack
        3. Sophia
        4. Envío correos
        5. Escritura de logs
        6. Creación de estructura basica
    9. Carga los siguientes paquetes necesarios para ejecución:
        1. A360BotFramework-3.0.4
        2. FileFolderAttributes-2.1.0-20211018-153636
        3. Math-1.0.6-20220114-173246
        4. PDFUtils-2.0.7-20210907-131237
        5. REGEXPackage-1.0.0-20201118-170243
        6. Utils-1.0.4-20200329-180246

</details>    

## Prompt structure to any LLM model

```txt
Rol / Persona: "Actúa como un experto en nutrición".
Contexto: "Necesito un correo para mi equipo de ventas sobre un nuevo producto".
3. Tarea / Instrucción: "Escribe un borrador de correo electrónico" o "Genera una lista de 5 ideas".
4. Formato y estilo: "En un tono amigable y conciso", "En forma de tabla con tres columnas", "Con un máximo de 100 palabras".
5. Restricciones y criterios adicionales: "No utilices jerga técnica", "Incluye dos ejemplos de casos de uso", "Omite cualquier información sobre el precio".
```