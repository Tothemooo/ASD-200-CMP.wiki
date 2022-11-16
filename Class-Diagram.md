'''Mermaid

classDiagram
    class Character{
        String name DEFAULT_NAME
        +character(String name)
        +character()
        +getName() : string
        +enterMap(GameMap map)
        +getposition(): Position 
        +move(direction direction)
    }
class Position{
    Point coordinates
}

    GameController --> Character
    GameController --> GameStatus
    Character --> GameMap
    Character --> Position 
