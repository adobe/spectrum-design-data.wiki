```mermaid
classDiagram
class ComponentTokenRelationship{
  +int id
  +Component component
  +String property
  +int tokenId
}


class ComponentOptions
<<interface>> ComponentOptions

class Component{
  <<interface>>
  +String title
  +String description
  +ComponentOptions componentOptions
}

class Color{
<<enumeration>>
  RED
  BLUE
  GREEN
  WHITE
  BLACK
}