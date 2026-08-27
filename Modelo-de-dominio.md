# Operaciones principales del sistema
1. Configurar preferencias alimentarias del usuario y alérgenos.
2. Buscar productos en el catálogo externo/interno (por código de barras o texto) y consultar su detalle.
3. Agregar un producto a la despensa del usuario.
4. Administrar ítems de la despensa (modificar cantidad, ajustar fecha de vencimiento, registrar notas privadas y marcar como consumido).
5. Comparar alérgenos entre el perfil del usuario y los productos de la despensa.

---

# Diagrama conceptual de clases
classDiagram
    %% AGGREGATE 1: USER
    namespace UserAggregate {
        class User {
            <<AggregateRoot>>
            +Guid Id
            +string Nombre
            +string Email
        }
        class UserPreference {
            <<ValueObject>>
            +List~string~ AllergenosVigilados
            +int UmbralVencimientoDias
            +bool MostrarAlertas
        }
    }

    %% AGGREGATE 2: PRODUCT
    namespace ProductAggregate {
        class Product {
            <<AggregateRoot>>
            +string Barcode
            +string Nombre
            +string Marca
            +string NutriScore
            +string NovaScore
        }
        class Ingredient {
            <<ValueObject>>
            +string Nombre
        }
        class Allergen {
            <<ValueObject>>
            +string Nombre
        }
    }

    %% AGGREGATE 3: PANTRY
    namespace PantryAggregate {
        class Pantry {
            <<AggregateRoot>>
            +Guid Id
            +Guid UserId
        }
        class PantryItem {
            <<Entity>>
            +Guid Id
            +DateTime FechaVencimiento
            +bool Consumido
        }
        class Quantity {
            <<ValueObject>>
            +decimal Valor
            +string Unidad
        }
        class ItemNote {
            <<ValueObject>>
            +string Texto
        }
    }

    %% SERVICIOS Y REPOSITORIOS (Sin métodos, atributos ni dependencias)
    class UserPreferenceAppService {
        <<ApplicationService>>
    }
    class ProductCatalogAppService {
        <<ApplicationService>>
    }
    class PantryAppService {
        <<ApplicationService>>
    }
    class AllergenMatchingService {
        <<DomainService>>
    }
    class IUserRepository {
        <<Repository>>
    }
    class IProductRepository {
        <<Repository>>
    }
    class IPantryRepository {
        <<Repository>>
    }

    %% RELACIONES CONCEPTUALES DEL DOMINIO
    User "1" *-- "1" UserPreference
    Product "1" *-- "0..*" Ingredient
    Product "1" *-- "0..*" Allergen
    Pantry "1" *-- "0..*" PantryItem
    PantryItem "1" *-- "1" Quantity
    PantryItem "1" *-- "0..1" ItemNote
    PantryItem "1" --> "1" Product : referencia

---

# Invariantes del dominio
1. Una cantidad dentro de un ítem de la despensa debe ser estrictamente mayor a cero.
2. Cada ítem de despensa pertenece a un único usuario y no puede ser modificado por otro.
3. Un producto guardado se identifica de forma única por su código de barras.
4. Una advertencia de alérgeno solo se genera si la información de ingredientes/alérgenos está disponible; de lo contrario, se indica como no verificable.
5. Un ítem activo no se duplica dentro de la misma despensa.

---

# Servicios de dominio
No se identifica Domain Service adicional necesario en este modelo inicial.