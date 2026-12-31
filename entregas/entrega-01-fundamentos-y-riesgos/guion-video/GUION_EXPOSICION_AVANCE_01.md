# Guion de exposición · Entrega 01

**Seguridad Informática · Universidad Estatal Amazónica**  
GAD Municipal del Cantón Camilo Ponce Enríquez · Azuay, Ecuador

**Duración prevista de 6 minutos** · 10 diapositivas de 36 segundos. Jorge presenta las láminas 1 a 5 y Denisis, las láminas 6 a 10. El cambio de voz ocurre al minuto 3.

## Antes de grabar

- Abran la [presentación](../presentacion/DIAPOSITIVAS_AVANCE_01.pptx) en formato panorámico. Compartan solo la ventana de proyección para que las notas queden fuera de la grabación.
- Lean únicamente los párrafos de narración. Usen los tiempos para ensayar a unas 120 palabras por minuto. Hagan una pausa breve al cambiar de lámina y comprueben que el video dure entre 5 y 7 minutos.
- En la lámina 7, mantengan la matriz visible mientras señalan la celda 01 · 02. En la 9, pronuncien «tres, dos, uno» con una pausa entre números.
- Los riesgos y las medidas propuestas pertenecen al modelo académico. Eviten presentarlos como incidentes o implementaciones reales del municipio.

## 01 · La continuidad de la recaudación municipal

**00:00–00:36 · Jorge Ramírez**

**En pantalla** — Portada con el nombre del GAD y los dos integrantes.

¿Qué pasaría si mañana un municipio no pudiera consultar los pagos de sus contribuyentes? Esa pregunta guía nuestro trabajo. Somos Jorge Ramírez y Denisis Portilla, de la Universidad Estatal Amazónica. Para esta primera entrega de Seguridad Informática analizamos el caso del GAD Municipal de Camilo Ponce Enríquez, en Azuay. Vamos a explicar qué información sostiene la recaudación, qué podría interrumpirla y cómo proponemos recuperarla.

## 02 · ¿Qué sabemos del municipio?

**00:36–01:12 · Jorge Ramírez**

**En pantalla** — Señalar primero las fuentes públicas y luego el modelo académico.

Partimos de dos fuentes públicas. En el portal municipal identificamos servicios como el Portal Ciudadano y el sistema de trámites e-GOB. En la información de transparencia de noviembre de 2026 revisamos las áreas y funciones de la institución. Para estudiar la red interna construimos un modelo académico. La ubicación de los servidores y las condiciones de los respaldos son supuestos de ese modelo. El trabajo fue documental y no hicimos pruebas sobre sistemas municipales.

## 03 · Un pago depende de varios sistemas

**01:12–01:48 · Jorge Ramírez**

**En pantalla** — Seguir la secuencia desde el registro del pago hasta su recuperación.

Pensemos en una persona que pagó un impuesto y después necesita demostrarlo. El personal de Rentas debe encontrar el registro correcto en el sistema municipal SIIM. Si el servidor falla, el acceso se interrumpe. Si además se pierde la base de datos, hace falta una copia que permita recuperar los registros. Por eso incluimos en el inventario tanto la información de los pagos como los equipos y respaldos que la sostienen.

## 04 · Ocho de los quince activos son críticos

**01:48–02:24 · Jorge Ramírez**

**En pantalla** — Mostrar la distribución de los activos y sumar los tres valores del SIIM.

Para valorar los activos usamos tres criterios, cada uno con una escala del uno al tres. La confidencialidad protege los datos del contribuyente. La integridad permite confiar en que el monto registrado sea correcto. La disponibilidad permite consultarlo cuando hace falta. La base de datos del SIIM recibió tres puntos en cada criterio. La suma da nueve, el máximo posible. En total clasificamos ocho activos como críticos, seis como altos y uno como medio.

## 05 · ¿Dónde queda la copia de respaldo?

**02:24–03:00 · Jorge Ramírez**

**En pantalla** — Recorrer el esquema de izquierda a derecha y señalar el respaldo local.

Este esquema resume una parte de nuestro diagrama. En el modelo, el personal de Rentas accede por la red interna al servidor y a la base de datos del SIIM. El respaldo queda en un dispositivo conectado a esa misma red. Si un incidente alcanza tanto los datos como la copia, ¿con qué se recuperaría el servicio? Denisis explicará cómo evaluamos ese riesgo y qué medidas proponemos.

## 06 · Tres referencias para decidir qué proteger

**03:00–03:36 · Denisis Portilla**

**En pantalla** — Relacionar cada referencia con la decisión de la columna derecha.

Gracias, Jorge. Para responder a esa pregunta usamos tres referencias. Con las normas ISO identificamos qué proteger y qué controles aplicar a los respaldos. El marco del NIST nos ayudó a separar dos tareas que suelen confundirse, proteger las copias y recuperar el servicio. Por último, el control once de CIS orientó la propuesta práctica. Queremos mantener una copia aislada y comprobar que, al restaurarla, los registros de pago sigan siendo utilizables.

## 07 · Cinco de los catorce riesgos son críticos

**03:36–04:12 · Denisis Portilla**

**En pantalla** — Ubicar R-01 en la fila de probabilidad 4 y la columna de impacto 5.

Ahora pasamos de la importancia de cada activo a los riesgos que podrían afectarlo. En la matriz multiplicamos la probabilidad por el impacto, ambos del uno al cinco. Evaluamos catorce riesgos y cinco llegaron al nivel crítico. Fíjense en la casilla de probabilidad cuatro e impacto cinco. Allí está el riesgo uno, con veinte puntos. Comparte la puntuación más alta con otros dos y lo elegimos por su efecto en la recaudación.

## 08 · R-01 podría afectar los datos y su copia

**04:12–04:48 · Denisis Portilla**

**En pantalla** — Señalar el 20 sobre 25 y explicar el escenario hipotético.

Imaginemos que un programa malicioso cifra los archivos del servidor y exige un rescate. A esto se le llama ransomware. Si el programa también alcanza el respaldo conectado, el equipo de Rentas podría quedarse sin una copia disponible para restablecer el servicio. En el modelo estimamos una probabilidad de cuatro por la falta de aislamiento y un impacto de cinco por la posible interrupción de los cobros. Es un escenario hipotético.

## 09 · Una copia debe sobrevivir al incidente

**04:48–05:24 · Denisis Portilla**

**En pantalla** — Explicar la regla de izquierda a derecha y terminar con la prueba.

Durante los primeros treinta días proponemos aplicar la regla tres, dos, uno. Mantendríamos tres copias de la información, contando el original, en dos tipos de soporte, con una copia fuera del sitio y desconectada. Después haríamos una prueba en un entorno separado. El equipo restauraría la base y comprobaría que los pagos de una muestra coincidan con los registros esperados. También mediría cuánto tiempo tarda en volver a consultar esos pagos.

## 10 · ¿Podemos recuperar un pago?

**05:24–06:00 · Denisis Portilla**

**En pantalla** — Volver a la pregunta inicial y cerrar con los criterios de verificación.

Volvamos a la persona que necesita demostrar que pagó. Para atenderla después de una interrupción, el municipio tendría que recuperar el registro correcto y poder consultarlo a tiempo. Esa es nuestra conclusión principal. El inventario permitió reconocer qué proteger y la matriz ayudó a decidir por dónde comenzar. Proponemos que Informática y Rentas comprueben juntos la recuperación y documenten los resultados. Con esto cerramos nuestra primera entrega. Muchas gracias.

## Al terminar

Revisen que se escuchen ambas voces, que la tabla se lea en pantalla completa y que la grabación incluya el cierre. La duración indicada es una estimación de ensayo.
