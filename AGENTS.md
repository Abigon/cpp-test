## Сборка и проверки — пользоваться только кроссплатформенными скриптами из project/automation/:
- python automation/generate_project_files.py
- python automation/build_debug.py и python automation/build_release.py
- python automation/run_tests.py
- python automation/run_coverage.py --min 70
- python automation/format_files.py и python automation/format_files.py --check
- python automation/run_tidy.py
- python automation/run_asan.py
- python automation/build_docs.py

## Архитектура — цели CMake:
- вся предметная логика — в статической библиотеке AppLib (project/src/App/)
-  исполняемый файл App — только тонкий project/src/App/main.cpp с перехватом исключений
- модульные тесты — в AppTestRunner (project/src/App/Tests/)

## Стандарты кода C++23
- пространство имён LifeExe
- типы в PascalCase, функции, методы, поля и переменные в camelCase (приватные поля классов — с префиксом m_)
- унифицированная инициализация фигурными скобками {} (int width{0};, исключение — типы с конструктором от std::initializer_list, прежде всего nlohmann::json: они инициализируются через =; поля, тип которых — класс со своим конструктором по умолчанию, например std::string, std::vector или std::filesystem::path, объявляются без {}: std::string m_name;, иначе clang-tidy выдаст readability-redundant-member-init)
- строчный суффикс f для чисел float (0.0f)
- const по умолчанию
- передача строк для чтения через std::string_view
- публичные заголовки, включённые в project/Doxyfile, документируются через Doxygen (/// и ///<), в остальных заголовках комментарии пишутся только для неочевидных инвариантов и контрактов, все комментарии в коде (C++, CMake, Python) пишутся строго на английском языке и объясняют причину решения (why), а не синтаксис

## Git и доставка изменений
- ветка master защищена (project/protection.json, enforce_admins: true)
- прямой git push в master запрещён
- изменения идут через feature-ветку, проверку скиллом /code-review и Pull Request (gh pr create, gh pr checks --watch, gh pr merge --squash --delete-branch)

## Уровни риска (Change Tiers)
- Tier: Low — документация (project/README.md, project/docs/), правила и скиллы AI-агента (project/AGENTS.md, project/CLAUDE.md, project/.agents/skills/, project/.claude/skills/, project/.opencode/commands/), спецификации, прототипы, эксперименты, неблокирующие тесты;
- Tier: Standard (по умолчанию) — предметный код и модульные тесты целей из раздела «Архитектура», скрипты project/automation/;
- Tier: High — изменение существующих публичных заголовков (.h), от которых зависит другой код, общие форматы конфигов и сохранений, пайплайн CI (project/.github/workflows/, project/protection.json) и блокирующие правила анализаторов (project/.clang-tidy);
- правило старшего уровня: у коммита и Pull Request один уровень — максимальный из затронутых файлов, а при сомнении — Standard;
- ослабление проверок (удаление, отключение или смягчение теста, правила project/AGENTS.md, пункта чеклиста /code-review, правила project/.clang-tidy или шага CI) никогда не бывает Low и объясняется в теле коммита.
