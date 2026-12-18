# FoodModKC2MP-foods

🇬🇧 [English version](README.md)

Comidas y bebidas nuevas del mod de cocina **[FoodModKC2MP](https://github.com/RobertoAran/FoodModKC2MP)** para KCD:MP.

> **Estado: diseño.** Todavía no hay código. Esta página explica **cómo** funcionaría el módulo. Para saber **qué** comidas y bebidas se proponen y su contexto histórico, mira el [diseño de comidas](https://github.com/RobertoAran/FoodModKC2MP/blob/main/docs/es/comidas.md).

## Qué aporta este módulo

Un **catálogo** de objetos nuevos, todos ambientados en Bohemia en 1403, y las **versiones Banquet** de platos y bebidas:

| Grupo | Qué es | Ejemplo |
|---|---|---|
| Platos del día a día | Platos elaborados para la cocina normal (guisos, sopas, empanadas…) | *por diseñar* |
| Componentes | Partes de un plato combinado, que se preparan primero y se juntan después | Jabalí asado, verduras guisadas |
| Platos combinados | Platos completos hechos con componentes | Jabalí con verduras |
| Bebidas nuevas | Recetas nuevas del brewery | Vino especiado, leche de almendras, mosto |
| Versiones Banquet | Se generan **automáticamente** para cada plato o bebida permitido en banquetes. No son comidas nuevas: es el mismo objeto cocinado con la casilla "Banquet" | Wine (Banquet), Roast Boar (mastercooked) (Banquet) |

Este módulo **solo define los objetos**. Cocinarlos es cosa del sistema de cocina del servidor, y la lógica del banquete está en [`FoodModKC2MP-banquets`](https://github.com/RobertoAran/FoodModKC2MP-banquets).

## Requisitos

| Necesita | Para qué |
|---|---|
| [`FoodModKC2MP-core`](https://github.com/RobertoAran/FoodModKC2MP-core) | Configuración, textos |

## Versiones Banquet

La cocina del servidor ya tiene una casilla **"Master"** que da *Plato (mastercooked)*. La casilla **"Banquet"** funciona igual. En la cocina se pueden marcar las dos a la vez:

| Casillas (cocina) | Objeto |
|---|---|
| — | Roast Chicken |
| Master | Roast Chicken (mastercooked) |
| Banquet | Roast Chicken (Banquet) |
| Master + Banquet | Roast Chicken (mastercooked) (Banquet) |

En el **brewery** solo existe **Banquet**, porque las bebidas no pueden ser mastercooked: *Wine* → *Wine (Banquet)*.

Para cada plato o bebida permitido en banquetes, este módulo **genera** su versión Banquet (y, en los platos, también la versión Banquet de su variante mastercooked) al arrancar el servidor. Nadie tiene que crearlas a mano.

*Qué platos y bebidas se permiten está por decidir.*

## Cómo se crean los objetos

KCD:MP permite crear objetos con `DefineItem(name, def)`, que se llama en `OnGameModeInit`. Un objeto nuevo siempre es una **variante de un objeto del juego** (su *base*):

| Campo | Qué es |
|---|---|
| `base` | Objeto del juego en el que se basa (**obligatorio**). Sus **efectos al usarlo** (alimento, vida, alcohol, buffs) vienen de aquí. |
| `name` / `text` | Nombre y descripción que ven los jugadores |
| `weight`, `price` | Por unidad |
| `health` | Frescura 0–100 |
| `quality` | 1–4. En las versiones Banquet es el **rango** |
| `model` | Otro objeto cuyo aspecto e icono de inventario usa |
| `stack` | Si las unidades se apilan en una fila |

Como los efectos vienen del objeto base, **hay que elegir bien la base**:

| Objeto | Base | Por qué |
|---|---|---|
| Vino especiado | `wine` | Mantiene el alcohol |
| Leche de almendras | `milk` | Sin alcohol |
| Mosto | `water` o `milk` | Sin alcohol |
| Platos del día a día y componentes | Una comida cocinada parecida | Su alimento **sí** se usa, así que la base decide cuánto alimentan |
| Versiones Banquet | El plato o bebida original | Mismo aspecto y alcohol; el módulo de banquetes cancela el alimento |

### Reglas de nombres

KCD:MP solo admite en los nombres de objetos `a-z`, `0-9`, `_`, `-`, `.`, hasta 36 caracteres, empezando por letra y sin coincidir con un objeto del juego. Convención propuesta, con un prefijo para que nada choque:

```
fm_<objeto>               plato del día a día, componente, plato combinado o bebida nueva
fm_<objeto>_banquet       versión Banquet (generada)
```

Ejemplos: `fm_roast_boar`, `fm_boar_with_vegetables`, `fm_spiced_wine`, `fm_spiced_wine_banquet`, `fm_wine_banquet`.

El ID de la variante *mastercooked + Banquet* depende de cómo nombre el servidor sus objetos mastercooked.

El **nombre que ven los jugadores** sale del archivo de textos (de momento en inglés).

## Entrada del catálogo

Cada objeto es una entrada en una tabla de datos. Campos propuestos:

| Campo | Ejemplo | Lo usa |
|---|---|---|
| `id` | `fm_roast_boar` | todo |
| `base` | un objeto de jabalí cocinado | `DefineItem` |
| `model` | igual que `base` | `DefineItem` (icono) |
| `menuType` | `meat` | agrupación del menú de cocina |
| `kind` | `dish` / `drink` / `component` | cocina, banquetes |
| `banquetAllowed` | `true` | genera la versión Banquet |
| `course` | `main` (`starter`, `soup`, `main`, `dessert`) | banquetes (orden) |
| `mainCategory` | `meat` (`meat`, `rabbitFish`, `vegetables`) | banquetes (atributo del buff) |
| `level` | `8` | cocina (quién puede hacerlo; rango máximo = nivel ÷ 2) |
| `basePrice` | `20` | cocina (coste = base + 5 gr por rango) |
| `components` | `fm_roast_boar`, `fm_stewed_vegetables` | cocina (platos combinados) |
| `weight` | `0.5` | `DefineItem` |

Los platos y bebidas del juego base que se permitan en banquetes llevan una entrada corta con solo `banquetAllowed`, `course` y `mainCategory`.

*Todos los valores son ejemplos. El menú real está por diseñar.*

## Tipos de menú

Cada objeto tiene un `menuType` para poder agrupar el menú de cocina:

`meat` (carnes) · `fish` (pescados) · `breads` (panes y masas) · `soups` (sopas y guisos) · `vegetables` (verduras y setas) · `dairy` (lácteos y embutidos) · `desserts` (postres) · `preparations` (preparaciones)

## Configuración (propuesta)

```
foods.enabled             = true
foods.everyday.enabled    = true    # platos del día a día
foods.combined.enabled    = true    # componentes y platos combinados
foods.drinks.enabled      = true    # bebidas nuevas
foods.banquet.enabled     = true    # versiones Banquet
```

### ⚠ Al desactivar un grupo

KCD:MP carga los objetos guardados cuyo nombre ya no está definido como **el objeto base normal**. Si un admin desactiva un grupo, los jugadores que ya tengan esos objetos los conservan, pero se convierten en el objeto base (por ejemplo, *Wine (Banquet)* pasa a ser vino normal). Al volver a activarlo, vuelven a ser lo que eran.

## API de KCD:MP que se usaría

| Necesidad | API |
|---|---|
| Crear objetos | `DefineItem` (en `OnGameModeInit`) |
| Consultar objetos | `GetItemDefinition`, `GetItemDefinitions` |
| Dar objetos con rango | `GivePlayerItem(pid, item, amount, health, quality)` |

Límite: 4096 objetos definidos por servidor, mucho más de lo que necesita este mod.

## Pendiente

- **Menú:** faltan los platos, componentes, ingredientes, niveles y precios concretos.
- **Banquet:** qué platos y bebidas se pueden hacer como Banquet y a qué tanda va cada uno.
- **Mastercooked:** cómo crea el servidor sus objetos mastercooked, para que las versiones Banquet sigan el mismo patrón.
- **Iconos:** `DefineItem` solo puede reutilizar el aspecto de otro objeto. Para iconos propios haría falta un `.pak` de cliente, que depende de la nueva actualización de mods autodescargables (todavía sin documentación).
- **Componentes:** sin decidir si se pueden comer solos.
