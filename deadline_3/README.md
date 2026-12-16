classDiagram
    class SmartLight {
        +int brightness
        +str color
        -bool is_on
        +turn_on()
        +turn_off()
        +set_color(new_color)
    }


<!-- 3->

classDiagram
    class Character {
        +str name
        +move()
    }
    class Archer {
        +shoot()
    }
    class Knight {
        +attack_sword()
    }

    Character <|-- Archer
    Character <|-- Knight

<!-- 2->

classDiagram
    class CreditCard {
        -str number
        -int cvc
        +str owner_name
        #float balance
        +pay(amount)
        -check_pin(pin)
    }

<!-- 4-->

classDiagram
    class Song {
        +str title
        +int duration
    }
    class Playlist {
        +str name
        +list~Song~ songs
    }

    Playlist o-- Song : содержит


<!-- 5-->

classDiagram
    class Order {
        +str status
        +list~Product~ products
        +Deliverer deliverer
    }
    class Product {
        +str name
        +float price
    }
    class Deliverer {
        +float speed
    }
    class Courier {
        +call_client()
    }
    class Drone {
        +fly()
    }

    Order *-- Product : состоит из (Композиция)
    Order o-- Deliverer : закреплен за (Агрегация)
    Deliverer <|-- Courier : Наследование
    Deliverer <|-- Drone : Наследование

