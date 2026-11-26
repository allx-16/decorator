# Respuestas – Patrón Decorator

## Salida obtenida

```
Catalogo Disney:
- El rey leon
- Toy Story
- Frozen

Catalogo Paramount:
Acceso denegado: Ana no tiene activa la suscripcion de Paramount

Catalogo Warner:
- Harry Potter
- Batman
- Duna

Ana activa Paramount:

Catalogo Paramount:
- Top Gun: Maverick
- Sonic
- Un lugar en silencio
```

## Pruebas

- Con suscripción activa (Disney, Warner) se muestran las películas.
- Sin suscripción (Paramount al inicio) se informa que el acceso fue denegado.
- Al activar Paramount, el mismo objeto `paramount` permite el acceso: no se reemplazó el catálogo ni se creó otra subclase.
- `Main` trata catálogos y decoradores igual, mediante la interfaz `CatalogoPeliculas`.

> Nota: un comentario TODO de `SuscripcionDecorator` decía devolver una lista vacía sin suscripción, pero el README y `Main` esperan una `IllegalStateException` (que `Main` atrapa para imprimir "Acceso denegado"). Se siguió el README.

## Preguntas de análisis

**¿Qué responsabilidad añade `SuscripcionDecorator`?** El control de acceso: antes de delegar `obtenerPeliculas()` al catálogo envuelto, verifica que el usuario tenga activa la suscripción de ese servicio. Si no la tiene, lanza una excepción. El catálogo sigue sin saber nada de usuarios ni suscripciones.

**¿Por qué `CatalogoDecorator` guarda un `CatalogoPeliculas` y no una clase concreta?** Para poder envolver cualquier catálogo (Disney, Paramount, Warner o uno futuro), e incluso otro decorador. Eso permite apilar decoradores, por ejemplo uno de registro de accesos encima del de suscripción, sin acoplarse a una implementación concreta.

**¿Qué ventaja tiene comprobar la suscripción al consultar, en vez de una clase por combinación?** Con 3 servicios habría muchas combinaciones de suscripciones posibles, y cada servicio nuevo las multiplicaría. Comprobando en tiempo de ejecución basta un decorador, y el resultado cambia en cuanto el usuario activa o cancela una suscripción, sin crear ni reemplazar objetos.

**¿Qué cambiarías para una suscripción de paquete?** Modelaría el paquete como algo que agrupa servicios, por ejemplo un enum `Paquete` con un `Set<ServicioStreaming>`. `Usuario.tieneSuscripcion(servicio)` devolvería `true` si el servicio está en sus suscripciones individuales o en alguno de sus paquetes activos. El decorador no necesitaría cambios, porque solo pregunta `tieneSuscripcion`.
