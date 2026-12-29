# Огляд 47 інструментів із рілсів і чатів

**Українська** | [English](en/tools-review.md)

Усе це прийшло з рілсів, відео і чатів за один день. Ми пройшли кожен пункт і поставили 7, питаючи себе одне: чи стане робота з агентом кращою. Решта не обов'язково погана: вона або дублює те, що вже є, або потрібна під задачу, якої зараз нема.

**Це наш досвід, а не рекомендація.** Ми перевіряли на своїй системі станом на 30.10.2026. Перед установкою перевіряйте самі: за те, що запускається на вашому компʼютері, відповідаєте ви.

**Як читати вердикт:**
- ✅ поставили собі
- 📌 корисне під конкретну задачу, не ставити наперед
- 📖 матеріал для навчання, ставити нічого не треба
- ❌ нам не підійшло, причина поруч

**Що перевірено (30.10.2026):** автор, ліцензія, остання активність, README. Код скіла-кандидата ми читали, а записи про вразливості дивились в [OSV](https://osv.dev) лише для пакетів. Для більшості пунктів це огляд, а не аудит. Зірки не доказ, чек-лист нижче. Кількість зірок тут не наводимо навмисно.

**Перед установкою будь-чого:** що запускається під час встановлення, версія закріплена на коміті, тільки в проєкт, а не глобально. Скіл це текст плюс скрипти, які агент виконує з твоїми правами.

## Скіли і фреймворки для Claude Code

| Що | Вердикт | Кому і коли | Застереження |
|---|---|---|---|
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | ✅ | аудит власного коду з окремою перевіркою кожної знахідки | багато агентів, тому дорого. Без пісочниці сам не запускає чужий код. Ми скопіювали на закріпленому коміті, без `npx` |
| [obra/superpowers](https://github.com/obra/superpowers) | ✅ один скіл | хто хоче готовий процес «спека → план → TDD» | ми взяли лише `systematic-debugging`, без хука: хук вантажить текст у кожну сесію, логотип за замовчуванням іде з їхнього сервера (є в README) |
| [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | ✅ дві ролі | бібліотека ролей: читай 1-2 під задачу | сотні файлів, частина під китайські платформи. Ми взяли Discovery Coach і Reality Checker, застосунок та інсталятор не ставили |
| [aicodeking/leanrea](https://github.com/aicodeking/leanrea) | ✅ | розібрати, як влаштована програма. Це реверс-інжиніринг, а не клон сайту | це один текстовий файл без коду. Заточений під macOS, бенчмарк авторський. Розбирай лише те, що маєш право |
| [latent-spaces/brag](https://github.com/latent-spaces/brag) | ✅ `brag-slim` | коротке відео про свій проєкт для LinkedIn чи портфоліо. Це один файл | потрібні ffmpeg і час на рендер. Відео ще не робили |
| [Oldcircle/geo-sleuth](https://github.com/Oldcircle/geo-sleuth) | 📌 | знайти місце зйомки за фото | лише свої фото: ця сама техніка знаходить, де живе людина |
| [unclebob/swarm-forge](https://github.com/unclebob/swarm-forge) | 📌 ідея | варто вкрасти думку: QA перевіряє незалежно від автора коду | `zsh` + `tmux`, не для Windows, шість агентів, у репо нема ліцензії. Автор сам попереджає: токен SWARM купувати не треба |
| [google-research/harness2](https://github.com/google-research/harness2) | 📌 ідея | дослідникам: агент покращує власну обв'язку на задачі | Linux, Vertex AI, мережа без обмежень, не офіційний продукт Google |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | ❌ | | величезна надбудова, старт через `@latest`, моди працюють із правами акаунта |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | ❌ | | 71 агент, 314 скілів, хуки. Лягає поверх твоєї системи, а не поруч із нею. Сканер AgentShield ми пробували один раз: 4 «критичні» виявились відсутністю потрібних фраз у файлі, а не проблемою |
| [morluto/rea](https://github.com/morluto/rea) | ❌ | | 207 інструментів MCP. Якщо реверс справді потрібен, спершу `leanrea` |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | ❌ | | дублює [taste-skill і impeccable](../README.md#-що-ми-ставили-собі-і-що-відхилили), які вже стоять |

## Конектори

| Що | Вердикт | Кому і коли | Застереження |
|---|---|---|---|
| [Playwright CLI](https://github.com/microsoft/playwright-cli) | ✅ | керувати браузером, тестувати сайт, брати сторінку повним текстом | сам Microsoft радить кодинг-агентам CLI зі скілами замість MCP: так менше токенів. Можна взяти браузер Edge, що вже стоїть |
| [Firecrawl](https://docs.firecrawl.dev/mcp-server) | 📌 | сторінка в чистий текст | [1 000 кредитів на місяць](https://www.firecrawl.dev/pricing) безкоштовно |
| [PostHog](https://posthog.com/docs/model-context-protocol) | 📌 | коли є продукт із користувачами | підключення безкоштовне, але частина інструментів платна |
| [Perplexity](https://docs.perplexity.ai/getting-started/pricing) | ❌ | | платний за запит, а пошук у Claude Code вже є |
| [Composio](https://docs.composio.dev/docs/authentication) | ❌ | | за замовчуванням OAuth-токени твоїх акаунтів лежать у них. Клієнтські акаунти туди не підключай |

## Скрапінг і браузерні агенти

| Що | Вердикт | Кому і коли | Застереження |
|---|---|---|---|
| [crawl4ai](https://github.com/unclecode/crawl4ai) | 📌 | локально отримати Markdown із сайтів | багато записів у OSV, зокрема критичні для Docker API. Свіжа закріплена версія, порт не назовні |
| [browser-use](https://github.com/browser-use/browser-use) | 📌 | агент, якому потрібен браузер | модель іде на кожен крок, тож дорожче за прямий скрипт |
| [Maxun](https://github.com/getmaxun/maxun) | 📌 | скрапер без коду на своєму сервері | AGPL |
| [ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai) | 📌 | вказуєш сайт і поля, LLM їх витягує | платиш за модель на кожній сторінці. Збір лідів це персональні дані: RODO |

## Платформи і свій сервер

| Що | Вердикт | Кому і коли | Застереження |
|---|---|---|---|
| [Supabase](https://github.com/supabase/supabase) | 📌 | коли Google Sheets уже замало: Postgres, авторизація, API | |
| [Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF) | 📌 | PDF локально, без онлайн-сервісів | частина коду пропрієтарна |
| [Dify](https://github.com/langgenius/dify) | 📌 | RAG і чат-боти на своєму сервері | ліцензія обмежує мультитенант |
| [Voicebox](https://github.com/jamiepine/voicebox) | 📌 | локальна озвучка і клон голосу | лише свій голос або з письмової згоди |
| [Coolify](https://github.com/coollabsio/coolify) | ❌ для нас | якщо сервера ще нема, це зручний старт | у нас compose + Caddy, панель додала б ще один вхід із доступом до сервера |
| [OpenHands](https://github.com/OpenHands/OpenHands) | ❌ для нас | постійно ввімкнені агенти на сервері | задачі нема |
| [Open WebUI](https://github.com/open-webui/open-webui) | ❌ для нас | свій чат для локальних моделей | дуже багато записів в OSV, своя ліцензія |
| [Langflow](https://github.com/langflow-ai/langflow) | ❌ для нас | візуальний конструктор агентів | багато записів в OSV, зокрема RCE. Не виставляй у мережу |

## Запуск безкоштовно

| Що | Вердикт | Для чого |
|---|---|---|
| [free-for-dev](https://github.com/ripienaar/free-for-dev) | 📖 | список сервісів із безкоштовним тарифом |
| [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) | 📖 | що можна підняти самому |
| [FreeDomain](https://github.com/DigitalPlatDev/FreeDomain) | 📌 | піддомен для демо. Для бізнесу купи свій домен, він належить тобі |

## Навчання

| Що | Вердикт | Для чого |
|---|---|---|
| [freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | 📖 | безкоштовні сертифікати, серед них Python і Relational Databases, плюс англійська для розробників |
| [system-design-primer](https://github.com/donnemartin/system-design-primer) | 📖 | підготовка до співбесід із проєктування систем |
| [project-based-learning](https://github.com/practical-tutorials/project-based-learning) | 📖 | вчитись через свій проєкт |
| [build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) | 📖 | зібрати технологію з нуля, щоб зрозуміти |
| [developer-roadmap](https://github.com/nilbuild/developer-roadmap) | 📖 | карта навичок під роль |
| [free-programming-books](https://github.com/EbookFoundation/free-programming-books) | 📖 | безкоштовні книжки, є розділ українською |

## Додано 29.12.2026: 4 пости і 19 рілсів

README і ліцензії дивились 29.12, це огляд, а не аудит.

### Що взяли собі

Плагінів не ставили: з кожного взяли думку або один скрипт і дописали у свої файли. Готові рядки тут: [Кілька рядків замість плагінів](lines-not-plugins.md).

| Що | Вердикт | Кому і коли | Застереження |
|---|---|---|---|
| [MengTo/Skills](https://github.com/MengTo/Skills) | ✅ ідеї | велика збірка скілів: дизайн, 3D, ігри, відео, трохи про процес роботи | MIT. Бери один скіл під задачу. Процесні (`iterate-until-verified`, `audit-verify-explain-grade-5`, `score-to-target`) варто прочитати навіть без установки |
| [elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | ✅ ідеї | хто пише ТЗ і документи з агентом: рецензент без контексту розмови | Apache-2.0. Ми взяли дві думки, самі скіли не ставили |
| [session-report](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/session-report) | ✅ один скрипт | на що йдуть токени: кожне прохання, скіл, субагент | Apache-2.0, офіційний плагін Anthropic. Працює локально |
| [ponytail](https://github.com/DietrichGebert/ponytail) | ❌ плагін, ✅ ідея | хто отримує від агента забагато коду | MIT. Постійні хуки. Якщо у твоїх інструкціях уже є «мінімум коду», додасть мало |

### Решта: собі не ставили, але комусь може знадобитись

| Що | Вердикт | Кому і коли | Застереження |
|---|---|---|---|
| [wifi-optimizer](https://github.com/iAmCorey/wifi-optimizer) | 📌 | слабкий Wi-Fi: спершу заміри, зміни роутера лише з дозволу | MIT. Скрипт замірів для macOS і Linux, на Windows агент міряє сам. Паролі роутера в чат не кидай |
| [unslop](https://github.com/heydamir/unslop) | ❌ для нас | прибрати «AI-вигляд» інтерфейсу | CC-BY-4.0. Дублює taste-skill та impeccable, які вже стоять |
| [Sellbird](https://github.com/ethanplusai/sellbird) | ❌ для нас, ідея | агент холодних листів. Варта думка: один перевірений факт про фірму і одне питання | AGPL. У Польщі реклама поштою потребує згоди, також для фірм. Перевір закон своєї країни |
| [Agent-Reach](https://github.com/Panniantong/Agent-Reach) | ❌ для нас | читати Reddit, X, Instagram агентом | MIT. Для сайтів із входом копіює сесію цього сайту з твого Chrome у свій окремий браузер (за README, лишається на компʼютері). Автори самі радять другий акаунт: платформа може обмежити основний |
| [Gemini DemoLab](https://github.com/google-gemini/demolab) | ❌ для нас | скіли, якими роблять демо Gemini | Apache-2.0. Дублює наше, частині потрібен ключ Gemini |
| [UnhobbleX](https://github.com/villevu/UnhobbleX) | 📌 вузьке | старі ігри з PhysX (Metro 2033, Mafia II, Borderlands 2) на нових ПК | MIT. На нові ігри не впливає |
| [Kaggle](https://www.kaggle.com/docs/efficient-gpu-usage) | 📌 | безкоштовні GPU для навчання і ML-задач | для рендеру відео не годиться: [правила](https://www.kaggle.com/aup) забороняють те, що не стосується ML і data science |
| Dripwriter | ❌ | друкує готовий текст AI в Google Docs потроху, щоб історія правок виглядала людською | це обман того, хто читає. Не радимо |

**Навчання:** [learn-anything](https://learn-anything.xyz) (карти тем), [quickref.me](https://quickref.me) (шпаргалки), [візуалізації алгоритмів USFCA](https://www.cs.usfca.edu/~galles/visualization/Algorithms.html) (видно, як працює індекс у базі).

## Дві ідеї без репо

**Opus планує, Sonnet пише, Haiku шукає.** Вбудований `opusplan` вмикає Opus лише в режимі плану, решта роботи йде на Sonnet. Спершу подивись `/usage`: якщо в ліміти не впираєшся, якість важливіша. Дешевшу модель варто ставити точково: у скілі чи субагенті є поле `model`, а `context: fork` запускає скіл в окремому потоці.

**Модель має пам'ятати міркування між кроками.** Для Claude API це правило, а не порада: у циклі з інструментами блоки міркувань останнього ходу треба повертати без змін, інакше запит падає. Це важливо, коли пишеш власного агента. Claude Code робить це сам.

## Відео: як не впиратись у ліміти

[Austin Marchese](https://www.youtube.com/watch?v=SFh6MMe-XcM), 18 хв, англійською, є реклама. Корисні звички: `/usage` показує, куди йдуть ліміти, `/context` у порожньому чаті показує, що вантажиться завжди, `/clear` при зміні задачі, вимкнути непотрібні MCP. Скіли зі скриптами замість повторюваної роботи моделі теж добрий рецепт. Обіцянку 60-90% перевір на своїх командах: [RTK](../README.md#-що-ми-ставили-собі-і-що-відхилили) на наших замірах дав 0,25%. Заміну тексту картинками ми не беремо: це обхід з ризиком втратити точність.
