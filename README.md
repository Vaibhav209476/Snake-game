#!/usr/bin/env python3
"""Terminal Snake game using curses."""
import curses, random, time, json, os

DB = os.path.expanduser("~/.snake_scores.json")

def load_hi():
    try: return json.load(open(DB)).get("hi", 0)
    except: return 0

def save_hi(score):
    hi = max(score, load_hi())
    json.dump({"hi": hi}, open(DB, "w"))

def main(stdscr):
    curses.curs_set(0)
    curses.start_color()
    curses.init_pair(1, curses.COLOR_GREEN, curses.COLOR_BLACK)  # snake
    curses.init_pair(2, curses.COLOR_RED,   curses.COLOR_BLACK)  # food
    curses.init_pair(3, curses.COLOR_CYAN,  curses.COLOR_BLACK)  # border
    curses.init_pair(4, curses.COLOR_YELLOW,curses.COLOR_BLACK)  # score

    H, W = stdscr.getmaxyx()
    if H < 20 or W < 40:
        stdscr.addstr(0,0,"Terminal too small (need 40×20)"); stdscr.getch(); return

    # Game area
    gh, gw = H-4, W-2
    gy, gx = 2, 1
    win = curses.newwin(gh, gw, gy, gx)
    win.keypad(True); win.timeout(100)

    def draw_border():
        stdscr.attron(curses.color_pair(3))
        stdscr.border()
        stdscr.attroff(curses.color_pair(3))

    def new_food(snake):
        while True:
            pos = (random.randint(1, gh-2), random.randint(1, gw-2))
            if pos not in snake: return pos

    hi = load_hi()
    level = 1; speed = 100

    # --- start screen ---
    stdscr.clear(); draw_border()
    stdscr.addstr(H//2-2, W//2-8, "🐍  SNAKE GAME  🐍", curses.color_pair(1)|curses.A_BOLD)
    stdscr.addstr(H//2,   W//2-10, "Arrow keys / WASD to move")
    stdscr.addstr(H//2+1, W//2-8,  "Press any key to start")
    stdscr.addstr(H//2+2, W//2-6,  f"High score: {hi}", curses.color_pair(4))
    stdscr.refresh(); stdscr.getch()

    while True:
        snake = [(gh//2, gw//2), (gh//2, gw//2-1), (gh//2, gw//2-2)]
        dy, dx = 0, 1
        food   = new_food(snake)
        score  = 0

        while True:
            # Draw
            stdscr.clear(); draw_border()
            stdscr.addstr(0, 2, f" Score: {score} ", curses.color_pair(4)|curses.A_BOLD)
            stdscr.addstr(0, W-14, f" Best: {max(score,hi)} ", curses.color_pair(4))
            stdscr.addstr(0, W//2-4, f" Lv {level} ", curses.color_pair(3))

            win.clear()
            try:
                win.addch(food[0], food[1], "●", curses.color_pair(2)|curses.A_BOLD)
                for i, (sy, sx) in enumerate(snake):
                    ch = "█" if i == 0 else "▓"
                    win.addch(sy, sx, ch, curses.color_pair(1))
            except curses.error:
                pass
            win.refresh(); stdscr.refresh()

            key = win.getch()
            if key in (curses.KEY_UP,    ord('w'), ord('W')) and dy == 0: dy,dx = -1,0
            elif key in (curses.KEY_DOWN, ord('s'), ord('S')) and dy == 0: dy,dx =  1,0
            elif key in (curses.KEY_LEFT, ord('a'), ord('A')) and dx == 0: dy,dx =  0,-1
            elif key in (curses.KEY_RIGHT,ord('d'), ord('D')) and dx == 0: dy,dx =  0,1
            elif key == ord('q'): save_hi(score); return

            ny = (snake[0][0] + dy) % gh
            nx = (snake[0][1] + dx) % gw
            head = (ny, nx)

            if head in snake[1:]:   # self-collision
                break

            snake.insert(0, head)
            if head == food:
                score += 10 + level
                food = new_food(snake)
                if score // 50 >= level:
                    level += 1; speed = max(40, speed - 10)
                    win.timeout(speed)
            else:
                snake.pop()

        # Game over
        save_hi(score); hi = max(score, hi)
        stdscr.addstr(H//2-1, W//2-6, "  GAME OVER!  ", curses.color_pair(2)|curses.A_BOLD)
        stdscr.addstr(H//2,   W//2-8, f"  Score: {score}  Best: {hi}  ")
        stdscr.addstr(H//2+1, W//2-9, "  [R] Restart   [Q] Quit  ")
        stdscr.refresh()
        while True:
            k = stdscr.getch()
            if k in (ord('r'), ord('R')): level=1; speed=100; break
            if k in (ord('q'), ord('Q')): return

curses.wrapper(main)
