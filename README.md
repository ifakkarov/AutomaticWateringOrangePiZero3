# AutomaticWateringOrangePiZero3
Домашний автополив на базе Orange Pi Zero 3
#include <iostream>
#include <wiringPi.h>
#include <unistd.h>  // Для sleep()

// Выбор пина (режим WiringOP)
const int OUT_PIN = 7;  // WiringOP №7 → PA14 (пин 12 на разъёме)
const int intervalSeconds = 5;    // Интервал переключения (сек)
const int totalDuration = 60;   // Общая длительность (сек)
void setupGPIO() {
    // Инициализация (режим WiringOP)
    if (wiringPiSetup() == -1) {
        std::cerr << "Ошибка инициализации WiringOP.\n";
        exit(EXIT_FAILURE);
    }
    // Настройка пина как выход
    pinMode(OUT_PIN, OUTPUT);
    // Дополнительно: установить начальное состояние
    digitalWrite(OUT_PIN, LOW);
}
void toggleOutput(int cycles) {
    for (int i = 0; i < cycles; ++i) {
        std::cout << "Включаю GPIO (цикл " << i + 1 << ")...\n";
        if (digitalWrite(OUT_PIN, HIGH) == -1) {
            std::cerr << "Ошибка записи в пин! << std::endl;
            return;
        }
        sleep(intervalSeconds);

        std::cout << "Выключаю GPIO (цикл " << i + 1 << ")...\n";
        if (digitalWrite(OUT_PIN, LOW) == -1) {
            std::cerr << "Ошибка записи в пин!" << std::endl;
            return;
        }
        sleep(intervalSeconds);
    }
}
int main() {
    try {
        setupGPIO();
        // Количество полных циклов (включение + выключение)
        int numCycles = totalDuration / (intervalSeconds * 2);
        std::cout << "Старт цикла (всего циклов: " << numCycles << ")\n";
        toggleOutput(numCycles);
        std::cout << "Завершено.\n";
        // Явно отключаем выход перед завершением
        digitalWrite(OUT_PIN, LOW);
        std::cout << "GPIO отключён. Завершение.\n";
    }
    catch (const std::exception& e) {
        std::cerr << "Ошибка: " << e.what() << "\n";
        digitalWrite(OUT_PIN, LOW);  // Гарантированное отключение
    }
    return 0;
}
