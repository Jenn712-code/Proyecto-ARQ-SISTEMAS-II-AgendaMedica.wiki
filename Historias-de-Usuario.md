| Código | Nombre | Descripción | Responsable |
|---|---|---|---|
| [HU001](#hu001) | Crear álbum | Como coleccionista de música quiero crear un nuevo álbum para organizar las canciones y encontrarlas fácilmente. Esta HU es necesaria pues hace parte de las funcionalidades más importantes del sistema. | @ |
| [HU005](#hu005) | Ver información del álbum | Como coleccionista de música quiero ver la información de un álbum para conocer sus canciones y demás detalles relevantes. Esta HU es necesaria pues hace parte de las funcionalidades más importantes del sistema. | @ |

---

## HU001 {#hu001}

**Nombre:** Crear álbum

**Descripción:** Como coleccionista de música quiero crear un nuevo álbum para organizar las canciones y encontrarlas fácilmente. Debe tener los datos título, año de producción, descripción y medio.

**Criterios de aceptación:**
- El campo Título no debe estar vacío
- El campo Año de producción no debe estar vacío
- El campo Descripción no debe estar vacío
- El campo Medio sobre el cuál fue grabado no debe estar vacío
- En caso de que exista un álbum con el mismo nombre se debe informar al usuario y no guardar los cambios
- El nuevo álbum debe aparecer en la lista de álbumes luego de adicionarlo
- En caso de error al crear el álbum, se debe notificar al usuario y redirigirlo a la lista de álbumes

---

## HU005 {#hu005}

**Nombre:** Ver información del álbum

**Descripción:** Como coleccionista de música quiero ver la información de un álbum para conocer sus canciones y demás detalles relevantes.

[... resto del contenido de HU005 ...]
