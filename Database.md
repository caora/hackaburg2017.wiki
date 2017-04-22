http://www.plantuml.com/plantuml/uml/

```
@startuml
class FoodMenu {
  + menuName
  +
}
class FoodItem {
  + foodMenuId
  + name
  + description
  + classification [0.5l, 30cm pizza]
  + price
  + category
  + ageRestricted
  + tags
  + img
}


FoodMenu -> FoodItem
@enduml
```