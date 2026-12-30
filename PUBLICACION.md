# ✦ Plan de publicación

Este repositorio es el escaparate público, no una copia de todos los repositorios fuente. Los productos comerciales y archivos de mantenimiento permanecen privados.

## Orden propuesto para empezar

| Proyecto | Paquete previsto | Estado |
|---|---|---|
| HULK · Intérprete | Windows portable con ejemplos de programas HULK | Pendiente de compilar y probar |
| HULK · Compilador | Windows portable con ejemplos y dependencias declaradas | Pendiente de verificar compilación |
| Moogle Search | Aplicación o servidor local, corpus pequeño de ejemplo y guía | Pendiente de inspeccionar y probar |
| SchoolM | Aplicación web local con base de datos ficticia, instrucciones y credenciales de demostración | Pendiente de adaptar y probar |
| Resto de proyectos académicos | Formato adecuado según tecnología: ejecutable, servidor local, notebook o demo | Pendiente de revisar |
| Ibastelia | Enlaces a catálogo y versiones públicas autorizadas | Pendiente de pruebas y publicación |

## Lista de comprobación para cada versión

- [ ] Confirmar autoría, licencias, dependencias y permiso de redistribución.
- [ ] Trabajar en el repositorio fuente correspondiente, sin alterar el trabajo académico original innecesariamente.
- [ ] Compilar y ejecutar pruebas; comprobar además el arranque en un equipo limpio o equivalente.
- [ ] Incluir ejemplos representativos y documentación: requisitos, pasos, resultado esperado y solución de errores comunes.
- [ ] Si hay base de datos, incluir esquema/migraciones y datos ficticios; nunca datos reales, copias privadas ni credenciales de producción.
- [ ] Revisar que el binario, ZIP o APK no contenga secretos, claves de firma, credenciales, archivos de mantenimiento privado o materiales sin permiso.
- [ ] Indicar versión, plataforma, fecha, licencia o condiciones de uso y SHA-256.
- [ ] Publicar en GitHub Releases o en el destino oficial del producto solo las versiones autorizadas.
- [ ] Actualizar el catálogo y comprobar los enlaces como visitante.

## Cómo encontrar una descarga

En [Releases](https://github.com/Livi005/Universo-Livi/releases), abrir la versión del proyecto, consultar sus notas y elegir el activo adecuado. No descargar Source code si lo que se necesita es un programa listo para ejecutar. Si una ficha dice «en pruebas», todavía no hay una entrega pública garantizada.

## Formato recomendado de publicación

- Etiqueta independiente: `proyecto-vX.Y.Z`.
- Archivo: `Proyecto_X.Y.Z_Windows.zip` o `Proyecto_X.Y.Z_Android.apk`.
- Notas: cambios, requisitos, instalación, ejemplo, limitaciones, créditos y comprobaciones.

Cada proyecto conserva las condiciones y créditos de su repositorio original. Publicar el catálogo no concede licencia general de redistribución de los productos Ibastelia ni de los trabajos de terceros.
