# Decorator Pattern

## 1. Responsibility
Dynamically adds visual and functional attributes to plants (e.g., pots, charms, physical features, seasonal characteristics) without altering their core structure. This allows for flexible and stackable customizations, where multiple decorations can be applied incrementally to a `LivingPlant`.

## 2. File Structure
```
decorator/
├── PlantAttributes.h/.cpp # Abstract Decorator base class
├── ConcreteDecorators.cpp # Concrete Decorator implementations
├── customerDecorator/     # Contains customer-facing decorators
│   ├── PlantDecorationHeader.h
│   ├── LargePot.h
│   ├── PlantCharm.h
│   ├── RedPot.h
│   └── ShopThemedCharm.h
└── plantDecorator/        # Contains plant-specific and seasonal decorators
    ├── PlantAttributesHeader.h
    ├── Autumn.h
    ├── LargeFlowers.h
    ├── LargeLeaf.h
    ├── LargeStem.h
    ├── SmallFlowers.h
    ├── SmallLeaf.h
    ├── SmallStem.h
    ├── Spring.h
    ├── Summer.h
    ├── Thorns.h
    └── Winter.h
```

## 3. Participant Mapping

| Pattern Role | Photosyntech Class(es) | Responsibility |
|--------------|------------------------|----------------|
| **Component** | `PlantComponent` (abstract) | Defines the common interface for both concrete components (`LivingPlant`) and decorators, ensuring they can be used interchangeably. |
| **Concrete Component** | `LivingPlant` and its subclasses (`Herb`, `Shrub`, `Succulent`, `Tree`) | The core plant objects to which additional responsibilities (decorations) are attached. |
| **Decorator** | `PlantAttributes` (abstract) | Maintains a reference to a `PlantComponent` (`nextComponent`) and defines an interface that conforms to `PlantComponent`. It delegates operations to the wrapped component and can add its own behavior. |
| **Concrete Decorator** | `RedPot`, `LargePot`, `PlantCharm`, `ShopThemedCharm`, `Autumn`, `LargeFlowers`, `Thorns`, etc. | Implement specific customizations. Each concrete decorator adds particular visual attributes, modifies plant characteristics (e.g., price, water/sun affection), and extends the `getInfo()` string. |

## 4. Functional Requirements

### Primary Requirements
- **FR-11: Plant Decoration**: Directly enables the customization of plants with various additions like decorative pots, charms, and physical embellishments. It supports applying multiple customizations incrementally while maintaining the plant's core functionality.

### Supporting Requirements
- **NFR-2: Maintainability/Extensibility**: New decoration types can be introduced by creating new `ConcreteDecorator` classes without modifying existing plant or decorator code.
- **FR-1: Plant Species Creation and Configuration**: Decorators are integral to defining the final configuration of complex plant species during the building process.
- **FR-9: Seasonal Plant Filtering**: Seasonal decorators (e.g., `Spring`, `Summer`) categorize plants, which can then be used by iterators for season-based filtering.

## 5. System Role & Integration

The Decorator pattern provides the system's **dynamic plant customization** capabilities, integrating seamlessly with other patterns:

- **Chaining Decorators**: The `PlantAttributes::addAttribute()` method attaches a new decorator to the end of the existing decorator chain. It traverses the chain until it finds the last decorator and then links the new attribute, ensuring that decorators are applied in a specific, layered order.

- **Behavior Modification**: Methods like `getPrice()`, `affectWater()`, `affectSunlight()`, and `getInfo()` traverse the decorator chain. Each decorator in the chain contributes to the final value or string, aggregating or modifying the behavior of the wrapped component.

- **Deep Cloning**: Each concrete decorator's `clone()` method creates a new instance of itself and then recursively calls `clone()` on its `nextComponent`. This ensures that when a decorated plant is cloned, the entire decorator chain is deep-copied, providing an independent copy.

- **`correctShape()` for Base Component**: The `correctShape()` method is a helper function that traverses the decorator chain to retrieve the `LivingPlant` (the concrete component) at its base. This is essential after cloning to ensure that any new decorators are attached to the actual plant object, preserving the structural integrity of the composite object.

- **Pattern Integration**:
  - **Composite Pattern**: Decorators wrap `PlantComponent` objects, preserving the composite's hierarchical structure and allowing decorated plants to be treated uniformly within `PlantGroup`s.
  - **Prototype Pattern**: The `clone()` method of decorators is crucial for the deep copying of decorated plants, ensuring that cloned plants have independent customization chains.
  - **Builder Pattern**: Builders apply decorators to `LivingPlant` instances after their initial construction to create the final, customized plant product.
  - **Flyweight Pattern**: Decorator names are managed as flyweights via `Inventory::getInstance()->getString(name)` to optimize memory usage.
  - **Facade Pattern**: The `NurseryFacade` provides simplified methods for applying decorations to plants, abstracting the chaining logic from the client.

## 6. Design Rationale

The Decorator pattern was chosen for plant customization because:
1. **Flexibility**: It allows for any combination of decorations to be applied to a plant without leading to an explosion of subclasses.
2. **Runtime Application**: Decorations can be added or removed dynamically during a plant's lifecycle, providing greater adaptability.
3. **Separation of Concerns**: The logic for each decoration is isolated in its own class, keeping the core `LivingPlant` class clean and focused on its primary responsibilities.
4. **Extensibility**: New types of decorations can be introduced easily by creating new `ConcreteDecorator` classes without modifying existing code.

![Decorator Diagram](https://raw.githubusercontent.com/marcelstoltz00/Photosyntech/main/docs/images/Decorator.jpg)
