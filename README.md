# -
морской бой 

import random
 

class SeaBattle:
    def __init__(self):
        self.size = 10
        self.player_board = [[' ' for _ in range(self.size)] for _ in range(self.size)]
        self.computer_board = [[' ' for _ in range(self.size)] for _ in range(self.size)]
        self.player_hidden = [[' ' for _ in range(self.size)] for _ in range(self.size)]
        # Корабли: [количество, размер]
        self.ships = [(1, 4), (2, 3), (3, 2), (4, 1)]
        self.game_over = False
        self.player_ships_left = 0
        self.computer_ships_left = 0

    def print_boards(self):
        print("\n" + "="*50)
        print("ВАШЕ ПОЛЕ\t\t\tПОЛЕ КОМПЬЮТЕРА")
        print("="*50)

        # Заголовки столбцов
        header = "  " + " ".join(str(i) for i in range(self.size))
        print(header + "\t\t" + header)

        for i in range(self.size):
            # Строка для поля игрока
            player_row = f"{i} " + " ".join(self.player_board[i])
            # Строка для поля компьютера (скрываем корабли)
            computer_row = f"{i} "
            for cell in self.player_hidden[i]:
                if cell == 'S':  # Скрываем корабли компьютера
                    computer_row += "  "
                else:
                    computer_row += cell + " "
            print(player_row + "\t\t" + computer_row)

        print(f"\nВаши корабли: {self.player_ships_left}\t\tКорабли компьютера: {self.computer_ships_left}")

    def is_valid_placement(self, board, ship_size, row, col, horizontal):
        """Проверка возможности размещения корабля"""
        if horizontal:
            if col + ship_size > self.size:
                return False
            for c in range(col, col + ship_size):
                if board[row][c] != ' ':
                    return False
                # Проверяем соседние клетки (включая диагонали)
                for dr in [-1, 0, 1]:
                    for dc in [-1, 0, 1]:
                        nr, nc = row + dr, c + dc
                        if 0 <= nr < self.size and 0 <= nc < self.size and board[nr][nc] == 'S':
                            return False
        else:
            if row + ship_size > self.size:
                return False
            for r in range(row, row + ship_size):
                if board[r][col] != ' ':
                    return False
                for dr in [-1, 0, 1]:
                    for dc in [-1, 0, 1]:
                        nr, nc = r + dr, col + dc
                        if 0 <= nr < self.size and 0 <= nc < self.size and board[nr][nc] == 'S':
                            return False
        return True

    def place_ship(self, board, ship_size):
        """Автоматическое размещение корабля"""
        while True:
            row = random.randint(0, self.size - 1)
            col = random.randint(0, self.size - 1)
            horizontal = random.choice([True, False])
            if self.is_valid_placement(board, ship_size, row, col, horizontal):
                if horizontal:
                    for c in range(col, col + ship_size):
                        board[row][c] = 'S'
                else:
                    for r in range(row, row + ship_size):
                        board[r][col] = 'S'
                break

    def setup_game(self):
        """Инициализация игры — расстановка кораблей"""
        print("Расставляем корабли...")

        # Подсчёт общего количества клеток кораблей
        total_ship_cells = sum(count * size for count, size in self.ships)
        self.player_ships_left = total_ship_cells
        self.computer_ships_left = total_ship_cells

        # Расставляем корабли игрока
        for count, size in self.ships:
            for _ in range(count):
                self.place_ship(self.player_board, size)

        # Расставляем корабли компьютера
        for count, size in self.ships:
            for _ in range(count):
                self.place_ship(self.computer_board, size)

    def player_turn(self):
        """Ход игрока"""
        print("\n" + "-"*30)
        print("ВАШ ХОД!")
        while True:
            try:
                row = int(input(f"Введите номер строки (0-{self.size-1}): "))
                col = int(input(f"Введите номер столбца (0-{self.size-1}): "))

                if not (0 <= row < self.size and 0 <= col < self.size):
                    print("Координаты вне поля! Попробуйте снова.")
                    continue

                if self.player_hidden[row][col] in ['H', 'M']:
                    print("Вы уже стреляли в эту клетку! Выберите другую.")
                    continue

                break
            except ValueError:
                print("Пожалуйста, введите числа!")

        if self.computer_board[row][col] == 'S':
            print("💥 ПОПАДАНИЕ!")
            self.player_hidden[row][col] = 'H'
            self.computer_board[row][col] = 'H'
            self.computer_ships_left -= 1
        else:
            print("💧 ПРОМАХ!")
            self.player_hidden[row][col] = 'M'

    def computer_turn(self):
        """Ход компьютера"""
        print("\nХОД КОМПЬЮТЕРА...")
        while True:
            row = random.randint(0, self.size - 1)
            col = random.randint(0, self.size - 1)
            if self.player_board[row][col] not in ['H', 'M']:
                break

        if self.player_board[row][col] == 'S':
            print("💻 Компьютер попал в ваш корабль!")
            self.player_board[row][col] = 'H'
            self.player_ships_left -= 1
        else:
            print("💻 Компьютер промахнулся!")
            self.player_board[row][col] = 'M'

    def check_win(self):
        """Проверка условий победы"""
        if self.player_ships_left == 0:
            print("\n" + "!"*40)
            print("КОМПЬЮТЕР ПОБЕДИЛ! Все ваши корабли уничтожены.")
            print("!"*40)
            self.game_over = True
        elif self.computer_ships_left == 0:
            print("\n" + "!"*40)
            print("ПОЗДРАВЛЯЕМ! ВЫ ПОБЕДИЛИ! Все корабли компьютера уничтожены.")
            print("!"*40)
            self.game_over = True

    def play(self):
        """Основной игровой цикл"""
        print("🌊 ДОБРО ПОЖАЛОВАТЬ В МОРСКОЙ БОЙ! 🌊")
        print("Правила: Уничтожьте все корабли противника раньше, чем он уничтожит ваши.")
        print("Корабли: 1×4, 2×3, 3×2, 4×1 клетки")
        print("Обозначения: ' ' — вода, 'S' — корабль, 'H' — попадание, 'M' — промах")

        self.setup_game()

        while not self.game_over:
            self.print_boards()
            self.player_turn()
            self.check_win()
            if self.game_over:
                break
            self.computer_turn()
            self.check_win()

# Запуск игры
if __name__ == "__main__":
    game = SeaBattle()
    game.play()


