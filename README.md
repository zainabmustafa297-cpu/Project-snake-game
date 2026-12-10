# Project-snake-game
Snake Game developed in C++.  using Programming Fundamentals concepts.
group members.
1.zainab mustafa.
2.sahiba saleem.
3 zunaira bint-e tanveer.
4 safia fida.
 
•program
#include <iostream>
#include <cstdlib>
#include <ctime>
#include <chrono>
#include <thread>
using namespace std;

const int WIDTH = 20;
const int HEIGHT = 20;
const int MAX = 400;

int snakeX[MAX], snakeY[MAX];
int length;
int foodX, foodY;
int score;
bool gameOver;
int direction;

void createFood()
{
    bool onSnake;

    do
    {
        onSnake = false;
        foodX = rand() % (WIDTH - 2) + 1;
        foodY = rand() % (HEIGHT - 2) + 1;

        for (int i = 0; i < length; i++)
        {
            if (snakeX[i] == foodX && snakeY[i] == foodY)
            {
                onSnake = true;
                break;
            }
        }
    } while (onSnake);
}

void setup()
{
    gameOver = false;
    score = 0;
    length = 3;
    direction = 1;

    snakeX[0] = WIDTH / 2;
    snakeY[0] = HEIGHT / 2;

    snakeX[1] = snakeX[0] - 1;
    snakeY[1] = snakeY[0];

    snakeX[2] = snakeX[0] - 2;
    snakeY[2] = snakeY[0];

    createFood();
}

void draw()
{
    cout << "\n===== SNAKE GAME =====" << endl;
    cout << "Score: " << score << endl;

    for (int y = 0; y < HEIGHT; y++)
    {
        for (int x = 0; x < WIDTH; x++)
        {
            if (y == 0 || y == HEIGHT - 1 || x == 0 || x == WIDTH - 1)
            {
                cout << "#";
            }
            else if (x == foodX && y == foodY)
            {
                cout << "F";
            }
            else
            {
                bool printed = false;

                for (int i = 0; i < length; i++)
                {
                    if (snakeX[i] == x && snakeY[i] == y)
                    {
                        if (i == 0)
                            cout << "O";
                        else
                            cout << "o";

                        printed = true;
                        break;
                    }
                }

                if (!printed)
                    cout << " ";
            }
        }
        cout << endl;
    }

    cout << "\nMove (W/A/S/D) or X to exit: ";
}

void input()
{
    char key;
    if (!(cin >> key))
    {
        gameOver = true;
        return;
    }

    switch (key)
    {
        case 'w':
        case 'W':
            if (direction != 2) direction = 0;
            break;
        case 'd':
        case 'D':
            if (direction != 3) direction = 1;
            break;
        case 's':
        case 'S':
            if (direction != 0) direction = 2;
            break;
        case 'a':
        case 'A':
            if (direction != 1) direction = 3;
            break;
        case 'x':
        case 'X':
            gameOver = true;
            break;
    }
}

void logic()
{
    int newX = snakeX[0];
    int newY = snakeY[0];

    if (direction == 0) newY--;
    if (direction == 1) newX++;
    if (direction == 2) newY++;
    if (direction == 3) newX--;

    if (newX <= 0 || newX >= WIDTH - 1 || newY <= 0 || newY >= HEIGHT - 1)
    {
        gameOver = true;
        return;
    }

    bool ateFood = (newX == foodX && newY == foodY);

    int limit = ateFood ? length : length - 1;
    for (int i = 0; i < limit; i++)
    {
        if (newX == snakeX[i] && newY == snakeY[i])
        {
            gameOver = true;
            return;
        }
    }

    if (ateFood)
    {
        if (length >= MAX)
        {
            gameOver = true;
            return;
        }
        length++;
        score += 10;
        createFood();
    }

    for (int i = length - 1; i > 0; i--)
    {
        snakeX[i] = snakeX[i - 1];
        snakeY[i] = snakeY[i - 1];
    }

    snakeX[0] = newX;
    snakeY[0] = newY;
}

int main()
{
    srand((unsigned)time(0));
    char again;

    do
    {
        setup();

        while (!gameOver)
        {
            draw();
            input();

            if (!gameOver)
                logic();

            this_thread::sleep_for(chrono::milliseconds(100));
        }

        cout << "\n\nGAME OVER!";
        cout << "\nFinal Score: " << score;
        cout << "\nPlay Again? (Y/N): ";
        cin >> again;

    } while (again == 'Y' || again == 'y');

    cout << "\nThank You For Playing!" << endl;
    return 0;
}
