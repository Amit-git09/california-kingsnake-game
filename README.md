import os
import random
import sys

import pygame


pygame.init()
pygame.mixer.init()

WIDTH, HEIGHT = 800, 600
GRID = 20
COLS, ROWS = 36, 25
BOARD_X, BOARD_Y = 40, 85

screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Anaconda game - By: Amit Bahuguna")
clock = pygame.time.Clock()

WHITE = (245, 248, 255)
BLACK = (8, 10, 24)
PANEL = (18, 22, 48)
GRID_COLOR = (27, 32, 68)
GREEN = (78, 255, 168)
RED = (255, 82, 111)
YELLOW = (255, 220, 92)
CYAN = (72, 202, 228)
PURPLE = (181, 126, 255)
ORANGE = (255, 166, 87)

FONT_LARGE = pygame.font.SysFont("arialroundedmtbold", 64)
FONT_BIG = pygame.font.SysFont("arialroundedmtbold", 38)
FONT_MED = pygame.font.SysFont("arialroundedmtbold", 24)
FONT_SMALL = pygame.font.SysFont("arial", 18)

SCORE_FILE = os.path.join(os.path.dirname(__file__), "snake_high_score.txt")


def load_high_score():
    try:
        with open(SCORE_FILE, "r", encoding="utf-8") as file:
            return int(file.read())
    except (OSError, ValueError):
        return 0


def save_high_score(score):
    try:
        with open(SCORE_FILE, "w", encoding="utf-8") as file:
            file.write(str(score))
    except OSError:
        pass


def make_tone(frequency, duration=0.07):
    try:
        sample_rate = 44100
        sample_count = int(sample_rate * duration)
        buffer = bytearray(sample_count * 2)
        for i in range(sample_count):
            value = int(2800 * __import__("math").sin(2 * __import__("math").pi * frequency * i / sample_rate))
            fade = max(0.0, 1.0 - i / sample_count)
            value = int(value * fade)
            buffer[i * 2] = value & 0xFF
            buffer[i * 2 + 1] = (value >> 8) & 0xFF
        return pygame.mixer.Sound(buffer)
    except pygame.error:
        return None


EAT_SOUND = make_tone(620, 0.08)
POWER_SOUND = make_tone(880, 0.12)
DIE_SOUND = make_tone(110, 0.22)


class Particle:
    def __init__(self, x, y, color):
        self.x = x
        self.y = y
        self.color = color
        angle = random.uniform(0, 6.28)
        speed = random.uniform(2.0, 6.0)
        self.vx = __import__("math").cos(angle) * speed
        self.vy = __import__("math").sin(angle) * speed
        self.life = random.randint(18, 32)

    def update(self):
        self.x += self.vx
        self.y += self.vy
        self.vx *= 0.96
        self.vy *= 0.96
        self.life -= 1

    def draw(self):
        if self.life > 0:
            alpha = min(255, self.life * 10)
            surface = pygame.Surface((8, 8), pygame.SRCALPHA)
            pygame.draw.circle(surface, (*self.color, alpha), (4, 4), max(1, self.life // 5))
            screen.blit(surface, (int(self.x) - 4, int(self.y) - 4))


class Game:
    def __init__(self):
        self.high_score = load_high_score()
        self.reset()

    def reset(self):
        center_x, center_y = COLS // 2, ROWS // 2
        self.snake = [(center_x - 2, center_y), (center_x - 3, center_y),
                      (center_x - 4, center_y)]
        self.obstacles = []
        self.direction = (1, 0)
        self.next_direction = (1, 0)
        self.score = 0
        self.combo = 1
        self.combo_timer = 0
        self.speed = 8
        self.move_timer = 0
        self.shield = 0
        self.speed_boost = 0
        self.particles = []
        self.state = "menu"
        self.food = self.find_free_cell()
        self.special = None
        self.special_timer = 0
        self.flash = 0

    def find_free_cell(self):
        while True:
            cell = (random.randrange(COLS), random.randrange(ROWS))
            if cell not in self.snake and cell not in self.obstacles:
                return cell

    def start(self):
        self.reset()
        self.state = "playing"

    def add_obstacles(self):
        if len(self.snake) >= 15 and len(self.obstacles) < 8:
            for _ in range(3):
                cell = self.find_free_cell()
                self.obstacles.append(cell)

    def spawn_special(self):
        if self.special is None and random.random() < 0.16:
            kinds = ["gold", "speed", "shield"]
            self.special = (self.find_free_cell(), random.choice(kinds))
            self.special_timer = 180

    def grid_to_pixel(self, cell):
        return (BOARD_X + cell[0] * GRID, BOARD_Y + cell[1] * GRID)

    def burst(self, cell, color):
        x, y = self.grid_to_pixel(cell)
        for _ in range(18):
            self.particles.append(Particle(x + GRID / 2, y + GRID / 2, color))

    def update(self):
        if self.state != "playing":
            return

        self.move_timer += 1
        if self.speed_boost > 0:
            self.speed_boost -= 1
        if self.shield > 0:
            self.shield -= 1
        if self.combo_timer > 0:
            self.combo_timer -= 1
        else:
            self.combo = 1
        if self.special:
            self.special_timer -= 1
            if self.special_timer <= 0:
                self.special = None

        interval = max(3, int(60 / (self.speed + (2 if self.speed_boost > 0 else 0))))
        if self.move_timer < interval:
            self.update_particles()
            return
        self.move_timer = 0

        self.direction = self.next_direction
        head_x, head_y = self.snake[0]
        dx, dy = self.direction
        new_head = (head_x + dx, head_y + dy)

        if not (0 <= new_head[0] < COLS and 0 <= new_head[1] < ROWS):
            self.crash()
            return
        if new_head in self.obstacles:
            self.crash()
            return
        if new_head in self.snake:
            if not (self.shield > 0 and new_head == self.snake[-1]):
                self.crash()
                return

        self.snake.insert(0, new_head)

        if new_head == self.food:
            self.combo = self.combo + 1 if self.combo_timer > 0 else 1
            self.combo = min(self.combo, 5)
            self.combo_timer = 90
            points = 10 * self.combo
            self.score += points
            self.speed = min(18, 8 + self.score // 50)
            self.burst(new_head, RED)
            self.food = self.find_free_cell()
            self.add_obstacles()
            self.spawn_special()
            if EAT_SOUND:
                EAT_SOUND.play()
        else:
            self.snake.pop()

        if self.special and new_head == self.special[0]:
            kind = self.special[1]
            if kind == "gold":
                self.score += 30
                self.combo = 5
                self.combo_timer = 120
                self.burst(new_head, YELLOW)
            elif kind == "speed":
                self.speed_boost = 300
                self.burst(new_head, CYAN)
            else:
                self.shield = 300
                self.burst(new_head, PURPLE)
            self.special = None
            if POWER_SOUND:
                POWER_SOUND.play()

        if self.score > self.high_score:
            self.high_score = self.score
            save_high_score(self.high_score)

        self.update_particles()

    def crash(self):
        if self.shield > 0:
            self.shield = 0
            self.flash = 12
            return
        self.state = "gameover"
        self.burst(self.snake[0], RED)
        if DIE_SOUND:
            DIE_SOUND.play()
        save_high_score(self.high_score)

    def update_particles(self):
        for particle in self.particles:
            particle.update()
        self.particles = [particle for particle in self.particles if particle.life > 0]
        if self.flash > 0:
            self.flash -= 1

    def handle_key(self, key):
        if self.state == "menu":
            if key in (pygame.K_SPACE, pygame.K_RETURN):
                self.start()
            return
        if self.state == "gameover":
            if key in (pygame.K_SPACE, pygame.K_RETURN, pygame.K_r):
                self.start()
            return
        if key == pygame.K_p:
            self.state = "paused" if self.state == "playing" else "playing"
            return
        if key == pygame.K_ESCAPE:
            self.state = "menu"
            return
        if key in (pygame.K_UP, pygame.K_w) and self.direction != (0, 1):
            self.next_direction = (0, -1)
        elif key in (pygame.K_DOWN, pygame.K_s) and self.direction != (0, -1):
            self.next_direction = (0, 1)
        elif key in (pygame.K_LEFT, pygame.K_a) and self.direction != (1, 0):
            self.next_direction = (-1, 0)
        elif key in (pygame.K_RIGHT, pygame.K_d) and self.direction != (-1, 0):
            self.next_direction = (1, 0)

    def draw_background(self):
        screen.fill(BLACK)
        for y in range(HEIGHT):
            amount = y / HEIGHT
            color = (
                int(BLACK[0] + (PANEL[0] - BLACK[0]) * amount * 0.18),
                int(BLACK[1] + (PANEL[1] - BLACK[1]) * amount * 0.18),
                int(BLACK[2] + (PANEL[2] - BLACK[2]) * amount * 0.18),
            )
            pygame.draw.line(screen, color, (0, y), (WIDTH, y))

        pygame.draw.rect(screen, (12, 15, 36), (BOARD_X - 8, BOARD_Y - 8,
                                                COLS * GRID + 16, ROWS * GRID + 16),
                         border_radius=14)
        pygame.draw.rect(screen, (35, 41, 82), (BOARD_X - 4, BOARD_Y - 4,
                                                COLS * GRID + 8, ROWS * GRID + 8),
                         2, border_radius=11)

        for row in range(ROWS):
            for col in range(COLS):
                x = BOARD_X + col * GRID
                y = BOARD_Y + row * GRID
                pygame.draw.rect(screen, GRID_COLOR, (x, y, GRID - 1, GRID - 1), 1)

    def draw_text(self, text, font, color, center):
        image = font.render(text, True, color)
        rect = image.get_rect(center=center)
        screen.blit(image, rect)
        return rect

    def draw_hud(self):
        self.draw_text("NEON SNAKE", FONT_BIG, WHITE, (155, 42))

        score_label = FONT_SMALL.render("SCORE", True, CYAN)
        score_value = FONT_MED.render(str(self.score), True, WHITE)
        screen.blit(score_label, (430, 16))
        screen.blit(score_value, (430, 38))

        high_label = FONT_SMALL.render("BEST", True, YELLOW)
        high_value = FONT_MED.render(str(self.high_score), True, WHITE)
        screen.blit(high_label, (560, 16))
        screen.blit(high_value, (560, 38))

        if self.combo > 1:
            combo_text = FONT_MED.render(f"x{self.combo} COMBO", True, ORANGE)
            screen.blit(combo_text, (660, 26))

        if self.speed_boost > 0:
            self.draw_text("HYPER!", FONT_SMALL, CYAN, (690, 575))
        if self.shield > 0:
            self.draw_text("SHIELD", FONT_SMALL, PURPLE, (105, 575))

    def draw_food(self):
        x, y = self.grid_to_pixel(self.food)
        cx, cy = x + GRID // 2, y + GRID // 2
        pulse = 2 if (pygame.time.get_ticks() // 180) % 2 == 0 else 0
        pygame.draw.circle(screen, (255, 82, 111, 100), (cx, cy), 8 + pulse)
        pygame.draw.circle(screen, RED, (cx, cy), 7)
        pygame.draw.circle(screen, WHITE, (cx - 3, cy - 3), 2)
        pygame.draw.line(screen, GREEN, (cx, cy - 7), (cx + 2, cy - 11), 2)

    def draw_special(self):
        if not self.special:
            return
        cell, kind = self.special
        x, y = self.grid_to_pixel(cell)
        colors = {"gold": YELLOW, "speed": CYAN, "shield": PURPLE}
        color = colors[kind]
        cx, cy = x + GRID // 2, y + GRID // 2
        pygame.draw.circle(screen, color, (cx, cy), 8)
        pygame.draw.circle(screen, WHITE, (cx - 3, cy - 3), 2)

    def draw_snake(self):
        for index, (col, row) in enumerate(self.snake):
            x = BOARD_X + col * GRID
            y = BOARD_Y + row * GRID
            is_head = index == 0
            if is_head:
                color = CYAN if self.shield == 0 else PURPLE
                rect = pygame.Rect(x + 1, y + 1, GRID - 2, GRID - 2)
                pygame.draw.rect(screen, color, rect, border_radius=8)
                dx, dy = self.direction
                eye_x = x + GRID // 2 + dx * 5
                eye_y = y + GRID // 2 + dy * 5
                perpendicular = (-dy, dx)
                for side in (-1, 1):
                    ex = eye_x + perpendicular[0] * 4 * side
                    ey = eye_y + perpendicular[1] * 4 * side
                    pygame.draw.circle(screen, BLACK, (ex, ey), 2)
            else:
                fade = 55 + int(200 * (1 - index / max(1, len(self.snake))))
                color = (50, min(255, fade + 55), 150)
                pygame.draw.rect(screen, color, (x + 2, y + 2, GRID - 4, GRID - 4),
                                 border_radius=6)

    def draw_obstacles(self):
        for col, row in self.obstacles:
            x = BOARD_X + col * GRID
            y = BOARD_Y + row * GRID
            pygame.draw.rect(screen, (90, 96, 130), (x + 3, y + 3, GRID - 6, GRID - 6),
                             border_radius=4)
            pygame.draw.line(screen, (150, 156, 190), (x + 5, y + 5),
                             (x + GRID - 5, y + GRID - 5), 2)
            pygame.draw.line(screen, (150, 156, 190), (x + GRID - 5, y + 5),
                             (x + 5, y + GRID - 5), 2)

    def draw_overlay(self, title, subtitle, accent=CYAN):
        shade = pygame.Surface((WIDTH, HEIGHT), pygame.SRCALPHA)
        shade.fill((4, 6, 18, 205))
        screen.blit(shade, (0, 0))
        pygame.draw.rect(screen, (20, 24, 52), (210, 175, 380, 250),
                         border_radius=24)
        pygame.draw.rect(screen, accent, (210, 175, 380, 250), 3,
                         border_radius=24)
        self.draw_text(title, FONT_BIG, accent, (400, 235))
        self.draw_text(subtitle, FONT_MED, WHITE, (400, 310))
        self.draw_text("Press SPACE or ENTER", FONT_SMALL, (180, 190, 220),
                       (400, 375))

    def draw(self):
        self.draw_background()
        self.draw_hud()

        if self.state == "menu":
            self.draw_snake_preview()
        else:
            self.draw_obstacles()
            self.draw_food()
            self.draw_special()
            self.draw_snake()
            for particle in self.particles:
                particle.draw()

        if self.state == "menu":
            self.draw_overlay("NEON SNAKE", "Eat. Grow. Chase the high score.", CYAN)
        elif self.state == "paused":
            shade = pygame.Surface((WIDTH, HEIGHT), pygame.SRCALPHA)
            shade.fill((4, 6, 18, 160))
            screen.blit(shade, (0, 0))
            self.draw_text("PAUSED", FONT_BIG, YELLOW, (400, 280))
            self.draw_text("Press P to continue", FONT_MED, WHITE, (400, 330))
        elif self.state == "gameover":
            self.draw_overlay("GAME OVER", f"Score: {self.score}  |  Best: {self.high_score}",
                              RED)

        if self.flash > 0:
            screen.fill((255, 255, 255))

        pygame.display.flip()

    def draw_snake_preview(self):
        preview = [(12, 12), (11, 12), (10, 12), (9, 12), (8, 12)]
        for index, (col, row) in enumerate(preview):
            x = BOARD_X + col * GRID
            y = BOARD_Y + row * GRID
            color = CYAN if index == 0 else (50, 180, 150)
            pygame.draw.rect(screen, color, (x + 2, y + 2, GRID - 4, GRID - 4),
                             border_radius=7)


game = Game()

running = True
while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
        elif event.type == pygame.KEYDOWN:
            game.handle_key(event.key)

    game.update()
    game.draw()
    clock.tick(60)

pygame.quit()
sys.exit()
