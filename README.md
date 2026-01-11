#include <iostream>
#include <cstdlib>
#include <ctime>
#include "rlutil.h"

using namespace std;

const int GRID = 3;
int cursorX = 1, cursorY = 1;
int moleX = 2, moleY = 2;
int score = 0;
int timeLeft = 20;

void draw() {
    rlutil::cls();

    rlutil::locate(1, 1);
    cout << "剩餘時間: " << timeLeft << "秒   得分: " << score;

    for (int y = 0; y < GRID; y++) {
        rlutil::locate(1, 3 + y * 2);
        cout << "+---+---+---+";

        rlutil::locate(1, 4 + y * 2);
        for (int x = 0; x < GRID; x++) {
            cout << "| ";
            if (x + 1 == moleX && y + 1 == moleY)
                cout << "M";
            else if (x + 1 == cursorX && y + 1 == cursorY)
                cout << "X";
            else
                cout << " ";
            cout << " ";
        }
        cout << "|";
    }

    rlutil::locate(1, 3 + GRID * 2);
    cout << "+---+---+---+";

    rlutil::locate(1, 3 + GRID * 2 + 2);
    cout << "↑↓←→移動  Space打擊  ESC離開";
}

void updateMole() {
    moleX = rand() % GRID + 1;
    moleY = rand() % GRID + 1;
}

int main() {
    srand((unsigned)time(NULL));
    rlutil::hidecursor();

    int start = time(NULL);

    while (true) {
        draw();

        int now = time(NULL);
        if (now - start >= 1) {
            timeLeft--;
            start = now;
            updateMole();
        }

        if (timeLeft <= 0) break;

        if (rlutil::kbhit()) {
            int key = rlutil::getkey();

            if (key == rlutil::KEY_ESCAPE) break;
            if (key == rlutil::KEY_UP && cursorY > 1) cursorY--;
            if (key == rlutil::KEY_DOWN && cursorY < GRID) cursorY++;
            if (key == rlutil::KEY_LEFT && cursorX > 1) cursorX--;
            if (key == rlutil::KEY_RIGHT && cursorX < GRID) cursorX++;

            if (key == ' ') {
                if (cursorX == moleX && cursorY == moleY) {
                    score++;
                    updateMole();
                }
            }
        }

        rlutil::msleep(80);
    }

    rlutil::cls();
    rlutil::locate(1, 1);
    cout << "遊戲結束！總得分：" << score << endl;
    rlutil::anykey("按任意鍵離開...");
    rlutil::showcursor();
    return 0;
}
