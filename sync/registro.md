# Registro de sincronización de skills

Fuentes: la cuenta de Claude de Mariana (instalada), `marianamedifl-netizen/tsl-kit-cotizador` (mariana) y `luisbtrejo77-max/nuba-tsl-skills` (luis).
La versión es la huella del texto de la skill (12 caracteres), la misma que usa `sync/comparar.py` y que queda en `sync/estado.json`.

| Fecha | Skill | Origen | Versión anterior | Versión nueva | Resultado |
|---|---|---|---|---|---|
| 2026-11-23 13:19 | `nuba-core-expediente` | luis (commit 1cf3265) | ninguna | `dd9c91267e2a` | Instalada en Claude (tarjeta guardada) |
| 2026-11-23 13:19 | `nuba-core-cobro` | luis (commit 1cf3265) | ninguna | `097223fa3080` | Tarjeta guardada; contenido por verificar en la siguiente revisión |
| 2026-11-23 13:25 | `tsl-cotizar-hoteles-sabre` | fusión: instalada + luis | `928b3f5a1566` | `dd96e0fa8d6a` | Subida al repo de Mariana; tarjeta propuesta en Claude, pendiente de guardar |
| 2026-11-23 13:25 | `tsl-ads-instagram` | instalada | `d5eed2ecd556` | `5c7ec783d2a3` | Subida al repo de Mariana |
| 2026-11-23 13:25 | `tsl-cotizacion-vuelos` | instalada | `f2475025955e` | `6dfe11cae15c` | Subida al repo de Mariana |
| 2026-11-23 14:02 | `tsl-cotizacion-vuelos` | instalada, mariana | `6dfe11cae15c` | `21b13043ddc8` | Versión nueva detectada |
| 2026-11-24 07:26 | (todas) | | | | Revisión sin cambios |
| 2026-11-25 07:25 | `nuba-core-comisiones` | luis | `ninguna` | `18c80dadb6c9` | Versión nueva detectada |
| 2026-11-25 07:25 | `nuba-core-comisiones` | luis (commit 7e81ad9) | ninguna | `18c80dadb6c9` | No propuesta: no pasó la revisión (manda correos de cobro a proveedores y a finanzas, y cambia comisiones en NUBA Core y en el portal, con el OK de Luis o sin confirmación, no con la de Mariana; está escrita para la sesión de Luis; incluye un número IATA sin verificar). Además `propose_skills` no estuvo disponible en esta corrida. No se instaló nada |
| 2026-11-26 07:25 | `nuba-core-expediente` | luis | `dd9c91267e2a` | `7700dda7a3f2` | Versión nueva detectada |
| 2026-11-26 07:25 | `nuba-core-expediente` | luis (commit cb03ca2) | `dd9c91267e2a` | `7700dda7a3f2` | Falló: `propose_skills` no está disponible en esta corrida; se conserva la versión anterior. La versión de Luis pasó la revisión (solo cambia el formato de "Nombre viaje" a `Destino, Mes Año`, p. ej. "Sudáfrica, Jan 2027") |
| 2026-11-26 07:25 | `nuba-core-comisiones` | luis (commit 7e81ad9) | ninguna | `18c80dadb6c9` | No propuesta: sigue igual que el 25-nov y no pasa la revisión (manda correos de cobro a proveedores y a finanzas, y cambia comisiones en NUBA Core y en el portal, con el OK de Luis o sin confirmación, no con la de Mariana; está escrita para la sesión de Luis). Además `propose_skills` no está disponible. No se instaló nada |
| 2026-11-27 07:24 | (todas) | | | | Revisión sin cambios |
| 2026-11-27 07:24 | `nuba-core-expediente` | luis (commit cb03ca2) | `dd9c91267e2a` | `7700dda7a3f2` | Falló: `propose_skills` no está disponible en esta corrida (tercer día seguido); se conserva la versión anterior. La versión de Luis sigue igual que el 26-nov y pasó la revisión (solo cambia el formato de "Nombre viaje" a `Destino, Mes Año`, p. ej. "Sudáfrica, Jan 2027") |
| 2026-11-27 07:24 | `nuba-core-comisiones` | luis (commit 7e81ad9) | ninguna | `18c80dadb6c9` | No propuesta: sigue igual que el 25-nov y no pasa la revisión (manda correos de cobro a proveedores y a finanzas, y cambia comisiones en NUBA Core y en el portal, con el OK de Luis o sin confirmación, no con la de Mariana; está escrita para la sesión de Luis). Además `propose_skills` no está disponible. No se instaló nada |
| 2026-11-28 07:25 | `tsl-cambio-vuelo` | luis | `ninguna` | `1753f3b39bba` | Versión nueva detectada |
| 2026-11-28 07:25 | `tsl-cotizar-traslados-rolzo` | instalada | `1f793e87d8f6` | `519d62659b16` | Versión nueva detectada |
| 2026-11-28 07:25 | `tsl-cambio-vuelo` | luis (commit 10ec9ad) | ninguna | `1753f3b39bba` | Falló: `propose_skills` no está disponible en esta corrida; no se instaló nada. La skill pasó la revisión (PDF de cambio de vuelo para el cliente; Sabre solo consulta y nada se envía al cliente sin la confirmación de Mariana). Ojo: usa plantillas guardadas en el proyecto "Nuba" (`claude/plantillas/`), que hay que confirmar que existan en la cuenta de Mariana |
| 2026-11-28 07:25 | `nuba-core-expediente` | luis (commit cb03ca2) | `dd9c91267e2a` | `7700dda7a3f2` | Falló: `propose_skills` no está disponible en esta corrida (cuarto día seguido); se conserva la versión anterior. La versión de Luis sigue igual que el 26-nov y pasó la revisión (solo cambia el formato de "Nombre viaje" a `Destino, Mes Año`, p. ej. "Sudáfrica, Jan 2027") |
| 2026-11-28 07:25 | `nuba-core-comisiones` | luis (commit 7e81ad9) | ninguna | `18c80dadb6c9` | No propuesta: sigue igual que el 25-nov y no pasa la revisión (manda correos de cobro a proveedores y a finanzas, y cambia comisiones en NUBA Core y en el portal, con el OK de Luis o sin confirmación, no con la de Mariana; está escrita para la sesión de Luis). Además `propose_skills` no está disponible. No se instaló nada |
