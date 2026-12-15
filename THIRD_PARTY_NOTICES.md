# Grabio Third-Party Notices

Grabio 0.9.0 Beta, Windows x64. Сверка лицензий от 15 декабря 2026 года. Версии ниже получены из работающих исполняемых файлов, метаданных установленных пакетов и конфигурации загрузки моделей. Проект скачивает зависимости отдельно. Перечень относится к этому окружению и не является разрешением комплектовать им дистрибутив. Лицензия каждого стороннего компонента применяется отдельно.

## Загрузки поставщиков · Supplier downloads

В архиве Grabio Standard отсутствуют колёса и исполняемые библиотеки PyAV, Qt, CUDA и cuDNN. При настройке Grabio получает PySide6 Essentials и Shiboken6 6.12.1 с PyPI. При использовании транскрибации Grabio получает колесо PyAV 19.0.2 с PyPI, включая нативные библиотеки FFmpeg. Колёса NVIDIA и CTranslate2 также поступают с PyPI от соответствующих издателей. Grabio проверяет закреплённые SHA-256. Издатель Grabio не зеркалирует эти файлы и не предоставляет сублицензию на них. Официальные ссылки на выпуски и контрольные суммы указаны в [манифесте начальной настройки](BOOTSTRAP.tsv) и [реестре пакетов](licenses/python-release.tsv).

The Grabio Standard archive contains no PyAV, Qt, CUDA or cuDNN wheels or executable libraries. Setup obtains PySide6 Essentials and Shiboken6 6.12.1 from PyPI. Transcription obtains the PyAV 19.0.2 wheel from PyPI, including its native FFmpeg libraries. NVIDIA and CTranslate2 wheels also come from their respective publishers on PyPI. Grabio verifies the pinned SHA-256 hashes. The Grabio publisher does not mirror or sublicense these files. See the [setup manifest](BOOTSTRAP.tsv) and [package inventory](licenses/python-release.tsv) for upstream downloads and checksums.

- **PyAV / FFmpeg.** BSD-3-Clause относится к коду обёртки PyAV. Для DLL действуют собственные условия. Наличие конфигурации с x264/x265 при сообщаемой LGPL не подтверждает разрешение на перепубликацию колеса. Для просмотра условий и материалов используйте [PyAV 19.0.2](https://pypi.org/project/av/19.0.2/), [сборку FFmpeg для PyAV](https://github.com/PyAV-Org/pyav-ffmpeg) и [условия FFmpeg](https://ffmpeg.org/legal.html).
- **NVIDIA.** При первой загрузке компонентов транскрибации с библиотеками NVIDIA применяется отдельное подтверждение. Условия использования и экспортные ограничения действуют и для DLL, полученных внутри CTranslate2. Сохранены тексты из колёс и ссылки на условия соответствующих поставщиков. [Условия NVIDIA и CTranslate2](licenses/NVIDIA.md)
- **Qt.** Применяется вариант LGPLv3 для используемых сменных библиотек. Права на модификацию, замену и обратную разработку для отладки изменений в этих библиотеках сохраняются. Источники версий, лицензионные тексты и инструкция по замене приведены в [LGPL.md](licenses/LGPL.md).

## Приложение, библиотеки и внешние инструменты

| Компонент и версия | Назначение | Лицензия и уведомления | Официальный источник |
| --- | --- | --- | --- |
| CPython 3.12.16 x64, Astral python-build-standalone 20261211 | Среда portable, загружается с GitHub Astral | PSF-2.0, исторические лицензии и условия вложенных компонентов. [Текст из сборки](licenses/external/CPython-3.12.16/LICENSE.txt), [дополнительные уведомления](licenses/external/CPython-3.12.16/) | [CPython](https://www.python.org/downloads/release/python-31216/), [сборка Astral](https://github.com/astral-sh/python-build-standalone/releases/tag/20261211) |
| PySide6 Essentials / Shiboken6 / Qt 6.12.1 | Интерфейс, SVG, системные интеграции | LGPL-3.0, GPL-2.0 или GPL-3.0 для привязок по метаданным колёс, либо отдельная коммерческая лицензия Qt. Проверяйте режим лицензирования каждого модуля и уведомления Qt | [Qt for Python, лицензии](https://doc.qt.io/qtforpython-6/licenses.html), [Qt, модули и сторонний код](https://doc.qt.io/qt-6/licensing.html), [исходники PySide](https://code.qt.io/cgit/pyside/pyside-setup.git/) |
| yt-dlp 2026.12.06, Windows x64 `yt-dlp.exe` | Получение метаданных и скачивание | Исходный код yt-dlp под Unlicense. Сборка PyInstaller содержит GPLv3+ код и распространяется под GPLv3+. Сохранить `THIRD_PARTY_LICENSES.txt` именно из использованного релиза | [релиз и файлы лицензий](https://github.com/yt-dlp/yt-dlp/releases/tag/2026.12.06), [раздел License](https://github.com/yt-dlp/yt-dlp#license) |
| FFmpeg и FFprobe 9.1 `essentials_build-www.gyan.dev` | Определение потоков, кодирование и контейнеризация | Статическая сборка Gyan под GPLv3 по README поставщика, вывод -L указывает GPLv3 или более позднюю версию. Бинарники сообщают `--enable-gpl --enable-version3 --enable-static`; `--enable-nonfree` отсутствует. Включает библиотеки с отдельными уведомлениями, например x264 и x265 | [пакеты Gyan и ссылки на FFmpeg](https://www.gyan.dev/ffmpeg/builds/), [ревизия FFmpeg](https://github.com/FFmpeg/FFmpeg/commit/74e4393595), [условия FFmpeg](https://ffmpeg.org/legal.html) |
| Deno 2.9.8, V8 15.0.245.2-rusty, TypeScript 6.0.3 | Выполнение JS-задач yt-dlp | Deno MIT, V8 и другие зависимости со своими уведомлениями, TypeScript Apache-2.0 | [релиз Deno](https://github.com/denoland/deno/releases/tag/v2.9.8), [лицензия и уведомления](https://github.com/denoland/deno/tree/v2.9.8) |
| Faster Whisper 1.2.1 | Транскрибация речи | MIT | [лицензия и исходники](https://github.com/SYSTRAN/faster-whisper/tree/v1.2.1) |
| CTranslate2 4.6.3 | Быстрый инференс Whisper и M2M-100 на CPU/CUDA | MIT. Сохранить сопутствующие уведомления нативного колеса | [релиз](https://github.com/OpenNMT/CTranslate2/releases/tag/v4.6.3) |
| PyAV 19.0.2 и встроенные DLL FFmpeg | Декодирование аудио для Faster Whisper | Код PyAV BSD-3-Clause. Локальная `avcodec` сообщает LGPLv3+ и одновременно конфигурацию с `--enable-libx264` и `--enable-libx265`. Метаданные BSD описывают обёртку. Для комплектации колеса требуется подтвердить GPL-совместимость всех его нативных частей | [PyAV](https://github.com/PyAV-Org/PyAV), [сборка DLL](https://github.com/PyAV-Org/pyav-ffmpeg), [вопрос о лицензиях колёс](https://github.com/PyAV-Org/PyAV/issues/2270) |
| ONNX Runtime 1.32.0 | VAD Silero в Faster Whisper | MIT. Сохранить `onnxruntime/ThirdPartyNotices.txt` | [ONNX Runtime и уведомления](https://github.com/microsoft/onnxruntime) |
| Silero VAD, модель ONNX из Faster Whisper 1.2.1 | Определение речевых интервалов | MIT; в составе установленного Faster Whisper | [Silero VAD](https://github.com/snakers4/silero-vad), [реализация VAD Faster Whisper](https://github.com/SYSTRAN/faster-whisper/blob/v1.2.1/faster_whisper/vad.py) |
| pyannote.audio 4.0.4 | Разделение говорящих | MIT, © 2020 CNRS. Файл `pyannote/audio/models/embedding/wespeaker/LICENSE.WeSpeaker` входит в установленный пакет и должен быть сохранён | [pyannote.audio](https://github.com/pyannote/pyannote-audio/tree/4.0.4), [WeSpeaker](https://github.com/wenet-e2e/wespeaker) |
| PyTorch 2.15.0+cpu | Локальное выполнение pyannote и Qwen | Метаданные колеса включают Apache-2.0, Apache-2.0 с LLVM-exception, BSD-2-Clause, BSD-3-Clause, BSL-1.0, ISC, MIT и Zlib. Сохранить все уведомления из колеса | [PyTorch](https://github.com/pytorch/pytorch/tree/v2.15.0) |
| TorchAudio 2.11.1 | Аудиооперации pyannote | BSD-2-Clause | [TorchAudio](https://github.com/pytorch/audio/tree/v2.11.1) |
| TorchCodec 1.0.0 | Зависимость аудиомодуля pyannote. Grabio передаёт декодированную аудиозапись в памяти | BSD-3-Clause. Отдельные лицензии вложенных библиотек в каталоге licenses пакета | [TorchCodec](https://github.com/pytorch/torchcodec/tree/v1.0.0) |
| Hugging Face Hub 2.7.0 | Интерфейс локальных моделей в библиотеках распознавания | Apache-2.0 | [исходники](https://github.com/huggingface/huggingface_hub/tree/v2.7.0) |
| Transformers 5.27.1, Tokenizers 0.23.3, Safetensors 0.8.0 | Локальный инференс Qwen, токенизация и чтение весов | Apache-2.0 для Transformers и Tokenizers, Apache-2.0 для Safetensors | [Transformers](https://github.com/huggingface/transformers/tree/v5.27.1), [Tokenizers](https://github.com/huggingface/tokenizers), [Safetensors](https://github.com/huggingface/safetensors) |
| SentencePiece 0.2.1 | Токенизация M2M-100 | Apache-2.0 | [исходники](https://github.com/google/sentencepiece/tree/v0.2.1) |
| yandex-music 3.2.3 | Неофициальный клиент Яндекс Музыки, доступ к разрешённым незашифрованным потокам | LGPL-3.0-only. Веб-инструмент для получения токена открывается отдельно, его код не поставляется с приложением | [пакет 3.2.3](https://pypi.org/project/yandex-music/3.2.3/), [исходники](https://github.com/MarshalX/yandex-music-api), [инструмент получения токена](https://github.com/MarshalX/yandex-music-token) |
| Babel 2.19.0 / CLDR | Локализованные названия аудиодорожек | BSD-3-Clause для Babel, Unicode License для данных CLDR. Сохранить уведомление о данных из колеса | [Babel](https://github.com/python-babel/babel), [Unicode CLDR](https://cldr.unicode.org/) |
| python-docx 1.2.0 / lxml 6.2.1 | Экспорт DOCX и обработка XML | MIT / BSD-3-Clause и уведомления libxml2/libxslt из колеса lxml | [python-docx](https://github.com/python-openxml/python-docx), [lxml](https://github.com/lxml/lxml) |
| Requests 2.34.2 / filelock 4.3.3 | HTTP-запросы и блокировки модели или обновления | Apache-2.0 / MIT | [Requests](https://github.com/psf/requests), [filelock](https://github.com/tox-dev/filelock) |
| NVIDIA cuBLAS 12.8.4.1 и cuDNN 9.10.2.21 | Дополнительное ускорение для совместимой видеокарты | Условия NVIDIA, лицензии CUDA Toolkit и cuDNN. Набор GPU загружается с согласия пользователя в Auto или CUDA. CTranslate2 отдельно содержит одну cuDNN DLL, в том числе при выборе CPU | [CUDA 12.8](https://docs.nvidia.com/cuda/archive/12.8.1/eula/index.html), [cuDNN](https://docs.nvidia.com/deeplearning/cudnn/backend/v9.10.2/reference/eula.html), [cuDNN redistributables](https://developer.download.nvidia.com/compute/cudnn/redist/) |
| .NET Framework 4.8.1 (Release 534296) и Visual C++ Redistributable x64 14.52.37029.00 | Среда запуска Windows-лаунчера и нативных библиотек | Условия Microsoft. Лаунчер использует установленную Windows-среду | [Microsoft .NET Framework](https://dotnet.microsoft.com/download/dotnet-framework), [Visual C++ Redistributable](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist) |
| Segoe UI и системные подстановки Windows | Отображение интерфейса | Системные шрифты Microsoft по лицензии Windows. Файлы шрифтов проект не копирует | [Segoe UI](https://learn.microsoft.com/typography/font-list/segoe-ui), [Microsoft YaHei](https://learn.microsoft.com/typography/font-list/microsoft-yahei) |

## Веса моделей и атрибуция

| Модель | Назначение | Лицензия и источник |
| --- | --- | --- |
| OpenAI Whisper Tiny, Base, Small, Medium и Large V3, преобразования SYSTRAN для CTranslate2 | Распознавание речи | MIT. [OpenAI Whisper](https://github.com/openai/whisper), [Tiny](https://huggingface.co/Systran/faster-whisper-tiny), [Base](https://huggingface.co/Systran/faster-whisper-base), [Small](https://huggingface.co/Systran/faster-whisper-small), [Medium](https://huggingface.co/Systran/faster-whisper-medium), [Large V3](https://huggingface.co/Systran/faster-whisper-large-v3) |
| OpenAI Whisper Large V3 Turbo, преобразование Dropbox Dash | Распознавание речи по умолчанию | MIT. [Исходные веса](https://huggingface.co/openai/whisper-large-v3-turbo), [используемые веса CTranslate2](https://huggingface.co/dropbox-dash/faster-whisper-large-v3-turbo) |
| pyannote Speaker Diarization Community-1 | Разделение говорящих. Сегментация, эмбеддинги и PLDA берутся из одного репозитория | CC BY 4.0. Атрибуция pyannote/pyannoteAI и цитирование указаны в [карточке весов](https://huggingface.co/pyannote/speaker-diarization-community-1#citations). [Текст лицензии](https://creativecommons.org/licenses/by/4.0/). Для загрузки требуется принять условия на [странице модели](https://huggingface.co/pyannote/speaker-diarization-community-1) |
| Meta M2M100 418M, INT8-преобразование gn64 для CTranslate2 | Локальный перевод текста на русский | MIT. [Исходная модель Meta](https://huggingface.co/facebook/m2m100_418M), [конверсия gn64](https://huggingface.co/gn64/M2M100_418M_CTranslate2) |
| Qwen2.5-0.5B-Instruct | Проверка допустимости удаления слов-паразитов | Apache-2.0. [Карточка весов](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct), [текст лицензии](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct/blob/main/LICENSE) |

Все девять репозиториев, точные ревизии и ссылки на условия перечислены в [реестре весов](licenses/models.tsv). Grabio получает файлы с Hugging Face при первом использовании. Проверяются контрольные суммы из поставляемого манифеста. Для gated-модели pyannote Community-1 требуется принять условия на странице авторов и использовать личный токен с правом чтения. Её публичная карточка указывает CC BY 4.0. Для исторической ревизии закрытый файл отдельно не извлекался. Исходные веса не модифицируются Grabio. Авторство pyannote / pyannoteAI, [ссылка на атрибуцию и публикации](https://huggingface.co/pyannote/speaker-diarization-community-1#citations), [лицензия](https://creativecommons.org/licenses/by/4.0/). Предоставляйте эти сведения вместе с компонентом, если он передаётся третьим лицам. В базовом комплекте нет весов. Silero VAD v6 входит в отдельное колесо Faster Whisper.

## Уведомления для получателя

- **Qt / PySide6 / Shiboken6 / yandex-music.** Используются сменные библиотеки под LGPLv3. См. [сведения об исходниках и порядке замены](licenses/LGPL.md), [LGPLv3](licenses/Qt-6.12.1/qtbase/b5e2e9e0d7-LGPL-3.0-only.txt) и [GPLv3](licenses/Qt-6.12.1/qtbase/a08c47220f-GPL-3.0-only.txt). Сохраняются права на модификацию и отладку изменений в библиотеке. [Условия Qt](https://www.qt.io/development/open-source-lgpl-obligations).
- **certifi 2026.11.20 и tqdm 4.70.1.** Покрытые MPL файлы доступны в исходной форме по точным адресам [в реестре](licenses/sources.tsv). Для распространения в исполняемой форме обеспечить доступ к этим исходникам и уведомить получателя согласно [MPL 2.0 §§3.1–3.2](https://www.mozilla.org/en-US/MPL/2.0/). Сохранить также MIT-уведомление tqdm.
- **FFmpeg 9.1 / FFprobe и yt-dlp 2026.12.06.** Это внешние программы. Официальные файлы и их SHA-256 приведены в [реестре инструментов](licenses/media-tools.tsv). В комплекте лицензий сохранены [GPL Gyan](licenses/external/Gyan-FFmpeg-9.1/LICENSE), [условия yt-dlp](licenses/external/yt-dlp-2026.12.06/LICENSE) и [уведомления Windows EXE](licenses/external/yt-dlp-2026.12.06/THIRD_PARTY_LICENSES.txt). Обновлённые версии получают отдельно от разработчика. При перепубликации бинарников обеспечить полный соответствующий исходный код именно передаваемой версии по [GPLv3 §6](https://www.gnu.org/licenses/gpl-3.0.html). Имеющийся набор исходников FFmpeg и yt-dlp неполон для такой поставки.
- **GPU и CTranslate2.** Применяются [условия NVIDIA](licenses/NVIDIA.md), включая ограничения использования и экспорта. Проверьте их до загрузки. Для PyAV 19.0.2 лицензия BSD относится к обёртке. Права на переупаковку встроенных FFmpeg DLL с x264/x265 отдельно не подтверждены. [Вопрос о лицензиях колёс PyAV](https://github.com/PyAV-Org/PyAV/issues/2270).
- **Системные компоненты.** Лаунчер использует установленный .NET Framework, нативные модули используют [Microsoft Visual C++ Runtime](https://learn.microsoft.com/cpp/windows/redistributing-visual-cpp-files). Файлы системных [шрифтов Windows](https://learn.microsoft.com/typography/fonts/font-faq) не поставляются.
- **Ресурсы Grabio.** Права на исходные логотипы ico_01.svg и ico_02.svg подтверждены автором. Из первого создана иконка приложения. Пиктограммы интерфейса рисуются кодом. Оба сигнала синтезированы для Grabio без сторонних записей и звуковых банков. Внешние изображения и звуковые фрагменты из исходных пользовательских MP3 не включены.

[Инвентарь Python](licenses/python-release.tsv), [системные компоненты и ресурсы](licenses/platform-resources.tsv), [указатель лицензионных текстов](licenses/README.md). При передаче сторонних материалов сохраняйте применимые авторские сведения, лицензии, уведомления и права на исходный код. Общие условия Grabio относятся только к собственным материалам приложения.

## Остальные пакеты в проверенном окружении

Компоненты ниже установлены зависимостями базовых и дополнительных возможностей. Наличие пакета в окружении не означает вызова всех его функций. Например, Grabio выполняет pyannote локально, хотя само колесо устанавливает SDK pyannoteAI. Для каждого перераспространяемого колеса сохраняются его собственные тексты лицензий и уведомления, включая уведомления о нативных компонентах.

| Пакет | Версия | Лицензия | Источник |
| --- | --- | --- | --- |
| aiohappyeyeballs | 2.7.1 | PSF-2.0 | [проект](https://github.com/aio-libs/aiohappyeyeballs) |
| aiohttp | 3.14.5 | Apache-2.0 AND MIT | [проект](https://github.com/aio-libs/aiohttp) |
| aiosignal | 1.4.0 | Apache-2.0 | [проект](https://github.com/aio-libs/aiosignal) |
| alembic | 1.20.1 | MIT | [проект](https://github.com/sqlalchemy/alembic) |
| annotated-doc | 0.0.7 | MIT | [проект](https://pypi.org/project/annotated-doc/0.0.7/) |
| annotated-types | 0.8.0 | MIT | [проект](https://pypi.org/project/annotated-types/0.8.0/) |
| anyio | 4.16.0 | MIT | [проект](https://pypi.org/project/anyio/4.16.0/) |
| asteroid-filterbanks | 0.4.0 | MIT | [проект](https://github.com/asteroid-team/asteroid-filterbanks) |
| attrs | 26.1.0 | MIT | [проект](https://github.com/python-attrs/attrs) |
| certifi | 2026.11.20 | MPL-2.0 | [проект](https://github.com/certifi/python-certifi) |
| charset-normalizer | 3.5.3 | MIT | [проект](https://github.com/jawah/charset_normalizer) |
| click | 8.5.1 | BSD-3-Clause | [проект](https://pypi.org/project/click/8.5.1/) |
| cloudpickle | 3.1.3 | BSD-3-Clause | [проект](https://github.com/cloudpipe/cloudpickle) |
| colorama | 0.4.6 | BSD-3-Clause | [проект](https://github.com/tartley/colorama) |
| colorlog | 6.12.0 | MIT | [проект](https://github.com/borntyping/python-colorlog) |
| contourpy | 1.4.0 | BSD-3-Clause | [проект](https://github.com/contourpy/contourpy) |
| cycler | 0.12.1 | BSD-3-Clause | [проект](https://github.com/matplotlib/cycler) |
| einops | 0.8.2 | MIT | [проект](https://github.com/arogozhnikov/einops) |
| flatbuffers | 25.12.19 | Apache-2.0 | [проект](https://github.com/google/flatbuffers) |
| fonttools | 4.69.1 | MIT | [проект](https://github.com/fonttools/fonttools) |
| frozenlist | 1.8.0 | Apache-2.0 | [проект](https://github.com/aio-libs/frozenlist) |
| fsspec | 2026.9.0 | BSD-3-Clause | [проект](https://github.com/fsspec/filesystem_spec) |
| googleapis-common-protos | 1.76.0 | Apache-2.0 | [проект](https://github.com/googleapis/google-cloud-python) |
| grpcio | 1.86.0 | Apache-2.0 | [проект](https://github.com/grpc/grpc) |
| h11 | 0.16.0 | MIT | [проект](https://pypi.org/project/h11/0.16.0/) |
| hf-xet | 1.8.2 | Apache-2.0 | [проект](https://pypi.org/project/hf-xet/1.8.2/) |
| httpcore2 | 2.18.1 | BSD-3-Clause | [проект](https://pypi.org/project/httpcore2/2.18.1/) |
| httpx2 | 2.18.1 | BSD-3-Clause | [проект](https://pypi.org/project/httpx2/2.18.1/) |
| idna | 3.21 | BSD-3-Clause | [проект](https://github.com/kjd/idna) |
| Jinja2 | 3.1.6 | BSD-3-Clause | [проект](https://github.com/pallets/jinja) |
| joblib | 1.6.0 | BSD-3-Clause | [проект](https://github.com/joblib/joblib) |
| julius | 0.2.8 | MIT | [проект](https://github.com/adefossez/julius) |
| kernels | 0.19.1 | Apache-2.0 | [проект](https://pypi.org/project/kernels/0.19.1/) |
| kiwisolver | 1.5.1 | BSD-3-Clause | [проект](https://github.com/nucleic/kiwi) |
| lightning | 2.6.6 | Apache-2.0 | [проект](https://github.com/Lightning-AI/lightning) |
| lightning-utilities | 0.15.3 | Apache-2.0 | [проект](https://github.com/Lightning-AI/utilities) |
| Mako | 1.4.3 | MIT | [проект](https://www.makotemplates.org/) |
| markdown-it-py | 4.3.0 | MIT | [проект](https://github.com/executablebooks/markdown-it-py) |
| MarkupSafe | 3.0.4 | BSD-3-Clause | [проект](https://github.com/pallets/markupsafe) |
| matplotlib | 3.11.2 | Matplotlib license (PSF-based) | [проект](https://github.com/matplotlib/matplotlib) |
| mdurl | 0.1.2 | MIT | [проект](https://github.com/executablebooks/mdurl) |
| mpmath | 1.3.0 | BSD-3-Clause | [проект](https://github.com/fredrik-johansson/mpmath) |
| multidict | 7.2.1 | Apache-2.0 | [проект](https://github.com/aio-libs/multidict) |
| narwhals | 2.31.0 | MIT | [проект](https://github.com/narwhals-dev/narwhals) |
| networkx | 3.7 | BSD-3-Clause | [проект](https://github.com/networkx/networkx) |
| numpy | 2.5.5 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 | [проект](https://github.com/numpy/numpy) |
| opentelemetry-api | 1.46.1 | Apache-2.0 | [проект](https://github.com/open-telemetry/opentelemetry-python) |
| opentelemetry-exporter-http-transport | 0.67b1 | Apache-2.0 | [проект](https://github.com/open-telemetry/opentelemetry-python) |
| opentelemetry-exporter-otlp | 1.46.1 | Apache-2.0 | [проект](https://github.com/open-telemetry/opentelemetry-python) |
| opentelemetry-exporter-otlp-common | 0.67b1 | Apache-2.0 | [проект](https://github.com/open-telemetry/opentelemetry-python) |
| opentelemetry-exporter-otlp-proto-common | 1.46.1 | Apache-2.0 | [проект](https://github.com/open-telemetry/opentelemetry-python) |
| opentelemetry-exporter-otlp-proto-grpc | 1.46.1 | Apache-2.0 | [проект](https://github.com/open-telemetry/opentelemetry-python) |
| opentelemetry-exporter-otlp-proto-http | 1.46.1 | Apache-2.0 | [проект](https://github.com/open-telemetry/opentelemetry-python) |
| opentelemetry-proto | 1.46.1 | Apache-2.0 | [проект](https://github.com/open-telemetry/opentelemetry-python) |
| opentelemetry-sdk | 1.46.1 | Apache-2.0 | [проект](https://github.com/open-telemetry/opentelemetry-python) |
| opentelemetry-semantic-conventions | 0.67b1 | Apache-2.0 | [проект](https://github.com/open-telemetry/opentelemetry-python) |
| optuna | 5.1.0 | MIT | [проект](https://github.com/optuna/optuna) |
| packaging | 26.4 | Apache-2.0 OR BSD-2-Clause | [проект](https://github.com/pypa/packaging) |
| pandas | 3.1.2 | BSD-3-Clause | [проект](https://github.com/pandas-dev/pandas) |
| pillow | 13.0.0 | MIT-CMU | [проект](https://github.com/python-pillow/Pillow) |
| pip | 26.3.1 | MIT | [проект](https://github.com/pypa/pip) |
| primePy | 1.3 | MIT, © 2018 Indrajit Jana. Совпадает код модуля из коммита ee9cc1666 после нормализации CRLF | [версия 1.3](https://pypi.org/project/primePy/1.3/), [исходный репозиторий](https://github.com/janaindrajit/primePy/tree/ee9cc1666bdd6e1e2984ad10d307213e481c937b) |
| propcache | 0.5.4 | Apache-2.0 | [проект](https://github.com/aio-libs/propcache) |
| protobuf | 7.36.2 | BSD-3-Clause | [проект](https://developers.google.com/protocol-buffers/) |
| pyannote-core | 6.1.0 | MIT | [проект](https://github.com/pyannote/pyannote-core) |
| pyannote-database | 6.3.0 | MIT | [проект](https://github.com/pyannote/pyannote-database) |
| pyannote-metrics | 4.3.0 | MIT | [проект](https://github.com/pyannote/pyannote-metrics) |
| pyannote-pipeline | 4.1.0 | MIT | [проект](https://github.com/pyannote/pyannote-pipeline) |
| pyannoteai-sdk | 0.4.0 | MIT | [проект](https://github.com/pyannote/pyannoteai-sdk) |
| pydantic | 2.14.4 | MIT | [проект](https://pypi.org/project/pydantic/2.14.4/) |
| pydantic-core | 2.50.5 | MIT | [проект](https://pypi.org/project/pydantic-core/2.50.5/) |
| Pygments | 2.21.0 | BSD-2-Clause | [проект](https://github.com/pygments/pygments) |
| pyparsing | 3.3.3 | MIT | [проект](https://github.com/pyparsing/pyparsing.git) |
| PySocks | 1.7.1 | BSD-3-Clause | [проект](https://github.com/Anorov/PySocks) |
| python-dateutil | 4.0.0 | BSD-3-Clause | [проект](https://github.com/dateutil/dateutil) |
| pytorch-lightning | 2.6.6 | Apache-2.0 | [проект](https://github.com/Lightning-AI/lightning) |
| pytorch-metric-learning | 2.9.0 | MIT | [проект](https://github.com/KevinMusgrave/pytorch-metric-learning) |
| PyYAML | 6.0.4 | MIT | [проект](https://github.com/yaml/pyyaml) |
| regex | 2026.12.6 | Apache-2.0 AND CNRI-Python | [проект](https://github.com/mrabarnett/mrab-regex) |
| rich | 15.0.0 | MIT | [проект](https://github.com/Textualize/rich) |
| scikit-learn | 1.9.1 | BSD-3-Clause | [проект](https://github.com/scikit-learn/scikit-learn) |
| scipy | 1.18.1 | BSD-3-Clause and wheel notices | [проект](https://github.com/scipy/scipy) |
| setuptools | 84.2.1 | MIT | [проект](https://github.com/pypa/setuptools) |
| shellingham | 1.5.4 | ISC | [проект](https://pypi.org/project/shellingham/1.5.4/) |
| sortedcontainers | 2.4.0 | Apache-2.0 | [проект](https://github.com/grantjenks/python-sortedcontainers) |
| SQLAlchemy | 2.1.10 | MIT | [проект](https://github.com/sqlalchemy/sqlalchemy) |
| sympy | 1.14.0 | BSD-3-Clause | [проект](https://github.com/sympy/sympy) |
| threadpoolctl | 3.8.0 | BSD-3-Clause | [проект](https://github.com/joblib/threadpoolctl) |
| tomlkit | 0.15.3 | MIT | [проект](https://pypi.org/project/tomlkit/0.15.3/) |
| torch-audiomentations | 0.12.0 | MIT | [проект](https://github.com/asteroid-team/torch-audiomentations) |
| torch_pitch_shift | 1.2.5 | MIT | [проект](https://github.com/KentoNishi/torch-pitch-shift) |
| torchmetrics | 1.9.0 | Apache-2.0 | [проект](https://github.com/Lightning-AI/torchmetrics) |
| tqdm | 4.70.1 | MPL-2.0 AND MIT | [проект](https://github.com/tqdm/tqdm) |
| truststore | 0.10.5 | MIT | [проект](https://pypi.org/project/truststore/0.10.5/) |
| typer | 0.29.3 | MIT | [проект](https://pypi.org/project/typer/0.29.3/) |
| typing-inspection | 0.4.5 | MIT | [проект](https://pypi.org/project/typing-inspection/0.4.5/) |
| typing_extensions | 4.16.0 | PSF-2.0 | [проект](https://github.com/python/typing_extensions) |
| tzdata | 2026.6 | Apache-2.0 | [проект](https://github.com/python/tzdata) |
| urllib3 | 2.8.0 | MIT | [проект](https://github.com/urllib3/urllib3) |
| yarl | 1.25.1 | Apache-2.0 | [проект](https://github.com/aio-libs/yarl) |

## Адаптеры yt-dlp · yt-dlp adapters

Исходники track_metadata.py и instagram_session.py предоставляются по GPL-3.0-or-later. The two adapters are licensed under GPL-3.0-or-later. См. [уведомление / notice](plugins/video_downloader/NOTICE.md) и [GNU GPL v3](plugins/video_downloader/COPYING).
