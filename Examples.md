# Примеры кода
## Минимальный шаблон кода
Это минимальный шаблон кода, с него начинается каждый проект
```c++
#define _CRT_SECURE_NO_WARNINGS

#include <SFML/System.hpp>
#include <SFML/Window.hpp>
#include <SFML/Graphics.hpp>
#include "FPGEW_main.h"
#include <ctime>
#include <array>
#include <cassert>
#include <csignal>
#include <cstdio>
#include <cstdlib>
#include <thread>
#include <vector>
#include "discord/discord.h"

// Для удобной работы с SFML
using namespace sf;
// Для удобной работы с FPGEW
using namespace fpgew;

// Для работы активностей дискорда
namespace {
	volatile bool interrupted{ false };
}

int main() {
	// Код, необходимый для активностей дискорда
	struct DiscordState {
		discord::User currentUser;
		std::unique_ptr<discord::Core> core;
	};

	bool discord_activity_init = true;

	discord::Activity activity{};
	Clock discord_clock;
	DiscordState state{};
	discord::Core* core{};

	auto result = discord::Core::Create(1111225263234236476, DiscordCreateFlags_NoRequireDiscord, &core);
	state.core.reset(core);

	if (!state.core) {
		discord_activity_init = false;
	}
	else {

		core->UserManager().OnCurrentUserUpdate.Connect([&state]() {
			state.core->UserManager().GetCurrentUser(&state.currentUser);
			});

		discord_activity(activity);

		state.core->ActivityManager().UpdateActivity(activity, [](discord::Result result) {});
	}
	std::signal(SIGINT, [](int) {
		interrupted = true;
		});
	//-----------------------------------------------------

	// Шрифт для тестовой надписи
	Font font1;

	//Сцена
	Scene scene1;

	//ссылка на Engine
	Engine &engine = engine_get();

	// Главный цикл игры
	while (run()) {
		// Выполняется после запуска
		if (start(scene1)) {
			// Получение шрифта из файла
			font1.loadFromFile("fonts/Montserrat/Montserrat-Black.ttf");
			// Тестовая надпись
			scene1.objects.at(0).text_initialization(0, 210, 24, Color::White, L"FPGEW minimal by weksoftware", font1);
			// Вывод FPS
			scene1.objects.at(1).text_initialization(0, 100, 100, Color::White, L"FPS: 0", font1);
			engine.ms_delay_fps = 0;
		}

		// Обновление активности дискорда
		if (!interrupted && discord_activity_init && discord_clock.getElapsedTime().asMilliseconds() >= 5) {
			state.core->RunCallbacks();
			discord_clock.restart();
		}

		scene1.objects.at(1).text = L"FPS: " + std::to_wstring(engine.fps);

		// Выполняется перед закрытием программы
		if (close()) {}

		// Обновление engine
		update_engine(scene1);
	}
}
```

## Пример работы https
В этом примере показана работа с https
```c++
#define _CRT_SECURE_NO_WARNINGS

#include <SFML/System.hpp>
#include <SFML/Window.hpp>
#include <SFML/Graphics.hpp>
#include "FPGEW_main.h"
#include <ctime>
#include <array>
#include <cassert>
#include <csignal>
#include <cstdio>
#include <cstdlib>
#include <thread>
#include <vector>
#include "discord/discord.h"
#include "FPGEW_https.h"

// Для удобной работы с SFML
using namespace sf;
// Для удобной работы с FPGEW
using namespace fpgew;

// Для работы активностей дискорда
namespace {
	volatile bool interrupted{ false };
}

int main() {
	// Код, необходимый для активностей дискорда
	struct DiscordState {
		discord::User currentUser;
		std::unique_ptr<discord::Core> core;
	};

	bool discord_activity_init = true;

	discord::Activity activity{};
	Clock discord_clock;
	DiscordState state{};
	discord::Core* core{};

	auto result = discord::Core::Create(1111225263234236476, DiscordCreateFlags_NoRequireDiscord, &core);
	state.core.reset(core);

	if (!state.core) {
		discord_activity_init = false;
	}
	else {

		core->UserManager().OnCurrentUserUpdate.Connect([&state]() {
			state.core->UserManager().GetCurrentUser(&state.currentUser);
			});

		discord_activity(activity);

		state.core->ActivityManager().UpdateActivity(activity, [](discord::Result result) {});
	}
	std::signal(SIGINT, [](int) {
		interrupted = true;
		});
	//-----------------------------------------------------

	// Шрифт для тестовой надписи
	Font font1;

	//Сцена
	Scene scene1;

	//ссылка на Engine
	Engine& engine = engine_get();

	// Главный цикл игры
	while (run()) {
		// Выполняется после запуска
		if (start(scene1)) {
			// Получение шрифта из файла
			font1.loadFromFile("fonts/Montserrat/Montserrat-Black.ttf");
			// Выводим ответ сервера
			scene1.objects.at(0).text_initialization(0, 370, 15, Color::White, L"Response: " + string_to_wstring(https_get_request("https://api.weksoftware.ru/test_for_FPGEW.txt").body), font1);
			// Выводим полученное изображение
			scene1.objects.at(1).sprite_initialization(0, 0, 360, 360, https_get_image("https://media.discordapp.net/attachments/799616715029217310/1120775924221222992/fpgew_only_icon.png?width=585&height=468").image);
			engine.ms_delay_fps = 0;
		}

		// Обновление активности дискорда
		if (!interrupted && discord_activity_init && discord_clock.getElapsedTime().asMilliseconds() >= 5) {
			state.core->RunCallbacks();
			discord_clock.restart();
		}

		// Выполняется перед закрытием программы
		if (close()) {}

		// Обновление engine
		update_engine(scene1);
	}
}
```


