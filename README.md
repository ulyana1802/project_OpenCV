# README.md

## Мотивация

Сделав предыдущие домашние задания, вы могли взять изображение, уменьшить его в k раз, а потом увеличить в k раз. Изображение потеряет в качестве, а также мера похожести будет низкой.

## Задание

Изучить существующие библиотеки на C++, которые могут восстанавливать изображение (повысить меру похожести). Подключить две библиотеки: одну на основе нейронных сетей и одну без нейронных сетей, и сравнить на нескольких ваших примерах для разных значений k качество восстановления картинки.

---

## Масштабирование изображений by me

### `resize_up(image &I, int up_size)`

Увеличивает изображение в `up_size` раз (по каждой оси) с помощью nearest-neighbor (дублируя пиксели).
Размер нового буфера: `width * up_size × height * up_size`.

```cpp
int resize_up(image &I, int up_size) {
    size_t up_buffer_size = I.width * I.height * up_size * up_size;
    std::vector<Pixel> up_buffer(up_buffer_size);
    for (int i = 0; i < I.height; i++) {
        for (int i1 = 0; i1 < up_size; i1++) {
            for (int j = 0; j < I.width; j++) {
                int ind_1 = i * I.width + j;
                const Pixel& p = I.rgb_buffer[ind_1];
                for (int k = 0; k < up_size; k++) {
                    int ind_2 = ((i * up_size + i1) * I.width * up_size + j * up_size + k);
                    up_buffer[ind_2] = p;
                }
            }
        }
    }
    I.rgb_buffer = std::move(up_buffer);
    return 0;
}
```

### `resize_down(image &I, int down_size)`

Уменьшает изображение в `down_size` раз (по каждой оси) путём усреднения блоков `down_size × down_size`.
Размер нового изображения: `width / down_size × height / down_size`.

```cpp
int resize_down(image &I, int down_size) {
    int new_width = I.width / down_size;
    int new_height = I.height / down_size;
    std::vector<Pixel> down_buffer(new_width * new_height);

    for (int i1 = 0; i1 < new_height; i1++) {
        for (int j1 = 0; j1 < new_width; j1++) {
            int sum_b = 0, sum_g = 0, sum_r = 0;
            for (int i = 0; i < down_size; i++) {
                for (int j = 0; j < down_size; j++) {
                    int ind = (i1 * down_size + i) * I.width + j1 * down_size + j;
                    const Pixel& p = I.rgb_buffer[ind];
                    sum_b += p.b;
                    sum_g += p.g;
                    sum_r += p.r;
                }
            }
            int ind_new = i1 * new_width + j1;
            down_buffer[ind_new].b = static_cast<unsigned char>(sum_b / (down_size * down_size));
            down_buffer[ind_new].g = static_cast<unsigned char>(sum_g / (down_size * down_size));
            down_buffer[ind_new].r = static_cast<unsigned char>(sum_r / (down_size * down_size));
        }
    }
    I.rgb_buffer = std::move(down_buffer);
    return 0;
}
```

---

### 📁 Шаг 1: Уменьшение изображения

```bash
./hw --input-format bmp --output-format bmp --input input.bmp --output resized_down_my_x2.bmp --width 512 --height 512 --down-size 2
```

Результат: файл `resized_down_my_x2.bmp` (размер 256×256)

### 📁 Шаг 2: Увеличение обратно

```bash
./hw --input-format bmp --output-format bmp --input resized_down_my_x2.bmp --output resized_back_my_x2.bmp --width 256 --height 256 --up-size 2
```

Результат: файл `resized_back_my_x2.bmp` (восстановлен до 512×512)

---

### 📊 Сравнение с оригиналом

```bash
./hw --compare --first_file input.bmp --second_file resized_back_my_x2.bmp --input-format bmp
```

Вывод:

## MSE = 96.5969

---

## 🧪 Масштабирование с помощью библиотеки `cv::resize`

```text
project_OpenCV/
├── CMakeLists.txt       
├── input.bmp            
├── main_down.cpp         # уменьшение через cv::resize
├── main_up.cpp           # восстановление через cv::resize
├── yuv2bmp/…             
└── build/                
```

### ⚙️ CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.10)
project(OpenCVTest)

set(CMAKE_CXX_STANDARD 17)

find_package(OpenCV REQUIRED)
include_directories(${OpenCV_INCLUDE_DIRS})

# OpenCV-программы
add_executable(main_up main_up.cpp)
add_executable(main_down main_down.cpp)

target_link_libraries(main_up ${OpenCV_LIBS})
target_link_libraries(main_down ${OpenCV_LIBS})

add_executable(hw
    yuv2bmp/yuv2bmp/main.cpp
    yuv2bmp/yuv2bmp/convert_file.cpp
    yuv2bmp/yuv2bmp/compare_files.cpp
    yuv2bmp/yuv2bmp/arguments.cpp
    yuv2bmp/yuv2bmp/arguments_compare.cpp
    yuv2bmp/yuv2bmp/process.cpp
)

target_include_directories(hw PRIVATE yuv2bmp/yuv2bmp)
```

### 🛠️ Сборка

```bash
cd ~/Desktop/project_OpenCV
mkdir -p build && cd build
cmake ..
make       # собирает main_down, main_up и hw
```

### 📄 main_down.cpp

```cpp
#include <opencv2/opencv.hpp>

int main() {
    cv::Mat input = cv::imread("input.bmp");
    if (input.empty()) {
        std::cerr << "Error: Cannot load input.bmp";
        return 1;
    }

    cv::Mat resized;
    cv::resize(input, resized, cv::Size(), 0.5, 0.5);

    cv::imwrite("resized_down_x2.bmp", resized);
    std::cout << "Done: resized_down_x2.bmp saved";
    return 0;
}
```

Запуск: `./main_down`

### 📄 main_up.cpp

```cpp
#include <opencv2/opencv.hpp>
#include <iostream>

int main() {
    cv::Mat down = cv::imread("resized_down_x2.bmp");
    if (down.empty()) {
        std::cerr << "Error: Cannot load resized_down_x2.bmp
";
        return 1;
    }

    cv::TickMeter tm;
    tm.start();

    cv::Mat up;
    cv::resize(down, up, cv::Size(), 2.0, 2.0);
    cv::imwrite("resized_back_x2.bmp", up);

    tm.stop();
    std::cout << "Done: resized_back_x2.bmp saved
";
    std::cout << "Time elapsed: " << tm.getTimeMilli() << " ms
";
    return 0;
}
```

Запуск: `./main_up`

### 📊 Сравнение с оригиналом

```bash
./hw --compare --first_file input.bmp --second_file resized_back_x2.bmp --input-format bmp
```

Вывод:

## MSE = 83.2387

```
Time elapsed: 2.66958 ms
```

## 🧠 Масштабирование с помощью нейросети от OpenCV

У меня есть готовые предобученные модели для увеличения изображения:

* `FSRCNN_x2.pb`
* `FSRCNN_x4.pb`
* `EDSR_x2.pb`
* `EDSR_x4.pb`

### 🔹 FSRCNN_x2.pb

### 📄 upscale_*fsrcnn*_x2.cpp

```cpp
#include <opencv2/opencv.hpp>
#include <opencv2/dnn_superres.hpp>
#include <chrono>
#include <iostream>

int main() {
    std::string input_path = "build/resized_down_x2.bmp"; // входное уменьшенное
    std::string model_path = "FSRCNN_x2.pb";    // путь к модели
    std::string output_path = "build/upscaled_x2_fsrcnn.bmp"; // выходной файл

    cv::dnn_superres::DnnSuperResImpl sr;
    sr.readModel(model_path);
    sr.setModel("fsrcnn", 2);

    cv::Mat input = cv::imread(input_path);
    if (input.empty()) {
        std::cerr << "Error: cannot read image
";
        return 1;
    }

    cv::Mat output;

    auto start = std::chrono::high_resolution_clock::now();
    sr.upsample(input, output);
    auto end = std::chrono::high_resolution_clock::now();

    std::chrono::duration<double> duration = end - start;
    std::cout << "Upsample time: " << duration.count() << " seconds
";

    cv::imwrite(output_path, output);
    return 0;
}
```

### 📊 Сравнение с оригиналом

```bash
./hw --compare --first_file input.bmp --second_file upscaled_x2_fsrcnn.bmp --input-format bmp
```

## MSE = 59.5785

Upsample time: 0.027351 seconds\

### 🔹 EDSR_x2.pb

### 📄 upscale_edsr_x2.cpp

```cpp
#include <opencv2/opencv.hpp>
#include <opencv2/dnn_superres.hpp>

int main() {
    std::string input_path = "build/resized_down_x2.bmp"; // входное уменьшенное
    std::string model_path = "EDSR_x2.pb";    // путь к модели
    std::string output_path = "build/upscaled_x2_edsr.bmp"; // выходной файл

    cv::dnn_superres::DnnSuperResImpl sr;
    sr.readModel(model_path);
    sr.setModel("edsr", 2);

    cv::Mat input = cv::imread(input_path);
    if (input.empty()) {
        std::cerr << "Error: cannot read image";
        return 1;
    }

    cv::Mat output;

    auto start = std::chrono::high_resolution_clock::now();
    sr.upsample(input, output);
    auto end = std::chrono::high_resolution_clock::now();

    std::chrono::duration<double> duration = end - start;
    std::cout << "Upsample time: " << duration.count() << " seconds";

    cv::imwrite(output_path, output);
    return 0;
}
```

### 📊 Сравнение с оригиналом

```bash
./hw --compare --first_file input.bmp --second_file upscaled_x2_edsr.bmp --input-format bmp
```

## MSE = 50.5252

Upsample time: 5.13362 seconds

```bash
# Скомпилировать FSRCNN
g++ upscale_fsrcnn_x2.cpp -std=c++17 -o upscale_fsrcnn_x2 `pkg-config --cflags --libs opencv4`

# Скомпилировать EDSR
g++ upscale_edsr_x2.cpp -std=c++17 -o upscale_edsr_x2 `pkg-config --cflags --libs opencv4`

# Запуск
./upscale_fsrcnn_x2
./upscale_edsr_x2
```

## 📊 Таблица сравнения результатов

| Метод         | MSE ≈ | Время ≈ |
| ------------- | ----- | ------- |
| by me ×2      | 97    | —       |
| cv::resize ×2 | 83    | 3 ms    |
| FSRCNN ×2     | 60    | 27 ms   |
| EDSR ×2       | 50    | 5134 ms |
| by me ×4      | 17792 | —       |
| cv::resize ×4 | 226   | 2 ms    |
| FSRCNN ×4     | 232   | 13 ms   |
| EDSR ×4       | 200   | 1504 ms |
