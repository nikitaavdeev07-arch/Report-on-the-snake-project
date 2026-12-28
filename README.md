# Project-the-snake

Финальный проект спринта «ООП и другие полезные вещи, которые нужно знать» в Яндекс Практикуме.

«Змейка» — консольная игра, в которой питон ползает по полю, собирает еду и растёт. Программа умеет управлять змейкой, проверять столкновения со стенами и собственным хвостом, считать очки и завершать игру при проигрыше.

## Как устроена игра

Игровое поле описывается константами `FIELD_WIDTH` и `FIELD_HEIGHT`. Змейка представлена объектом класса `Snake`: её тело — список координат `(row, column)`, голова — первый элемент. Направление движения задаётся переменной `direction`. Еда хранится в кортеже `food` с координатами `(row, column)`. При каждом ходе змейка сдвигается, проверяет, съедена ли еда, и при необходимости увеличивает длину. Для отрисовки поля используется символьная матрица.

## Функции и методы

| Функция / метод | Что делает |
| --- | --- |
| `Snake.__init__(start_row, start_column)` | Создаёт змейку с начальными координатами головы. |
| `Snake.move(direction)` | Перемещает змейку в заданном направлении. |
| `Snake.grow()` | Увеличивает длину змейки после поедания еды. |
| `display(field, snake, food)` | Печатает текущее состояние поля. |
| `make_move(field, row, column, player)` | Устанавливает значение в ячейку поля. |
| `check_collision(snake, field_width, field_height)` | Проверяет столкновение со стенами и хвостом. |
| `spawn_food(field_width, field_height, snake_body)` | Случайно размещает еду на свободной ячейке. |
| `Game.run()` | Основной цикл игры: ввод, ход, проверка условий, отрисовка. |

## Пример из Яндекс Практикума

```python
from random import randint

FIELD_WIDTH = 10
FIELD_HEIGHT = 10


class Snake:
    def __init__(self, start_row, start_column):
        self.body = [(start_row, start_column)]
        self.direction = 'right'

    def move(self, direction):
        head_row, head_column = self.body[0]
        if direction == 'right':
            new_head = (head_row, head_column + 1)
        elif direction == 'left':
            new_head = (head_row, head_column - 1)
        elif direction == 'up':
            new_head = (head_row - 1, head_column)
        else:
            new_head = (head_row + 1, head_column)
        self.body.insert(0, new_head)
        self.body.pop()

    def grow(self):
        tail = self.body[-1]
        self.body.append(tail)


def display(field, snake, food):
    for row in field:
        print(' '.join(row))


def make_move(field, row, column, player):
    if 0 <= row < FIELD_HEIGHT and 0 <= column < FIELD_WIDTH:
        field[row][column] = player
    else:
        raise IndexError('Выход за пределы поля')


def spawn_food(field_width, field_height, snake_body):
    while True:
        row = randint(0, field_height - 1)
        column = randint(0, field_width - 1)
        if (row, column) not in snake_body:
            return row, column


def check_collision(snake_body, field_width, field_height):
    head_row, head_column = snake_body[0]
    if not (0 <= head_row < field_height and 0 <= head_column < field_width):
        return True
    return (head_row, head_column) in snake_body[1:]
```
   #  Ссылка на репозиторий с проектом

https://github.com/nikitaavdeev07-arch/Project-the-snake

![Скриншот выполнения спринта](yandex.PNG)

*Скриншот выполнения спринта «ООП и другие полезные вещи, которые нужно знать».*
