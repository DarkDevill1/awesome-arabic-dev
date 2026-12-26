# Awesome Arabic Dev

A curated list of resources for building software in Arabic: text processing, datasets, language models, fonts, RTL tooling, APIs, open-source apps and learning material in Arabic.

Arabic is spoken by hundreds of millions of people, but most developer documentation, tooling and models assume English. This list collects the projects that treat Arabic as a first-class language instead of an afterthought. It is aimed at people building Arabic products, processing Arabic text, or shipping a bilingual interface.

Every link below was opened and checked on 26 December 2026. Entries are chosen for usefulness, not popularity, and each one says why it belongs.

## Contents

- [Arabic NLP and text processing](#arabic-nlp-and-text-processing)
- [Speech, OCR and vision](#speech-ocr-and-vision)
- [Datasets and corpora](#datasets-and-corpora)
- [Language models and benchmarks](#language-models-and-benchmarks)
- [Fonts and typography](#fonts-and-typography)
- [RTL on the web and in apps](#rtl-on-the-web-and-in-apps)
- [Hijri dates and calendars](#hijri-dates-and-calendars)
- [APIs and data services](#apis-and-data-services)
- [Open-source Arabic apps](#open-source-arabic-apps)
- [Learning resources in Arabic](#learning-resources-in-arabic)
- [Communities and people to follow](#communities-and-people-to-follow)
- [Other Arabic lists](#other-arabic-lists)
- [Contributing](#contributing)

## Arabic NLP and text processing

- [CAMeL Tools](https://github.com/CAMeL-Lab/camel_tools) - Python toolkit from NYU Abu Dhabi's CAMeL Lab covering morphology, dialect identification, sentiment and named entity recognition in one package.
- [PyArabic](https://github.com/linuxscout/pyarabic) - Small, dependency-light helpers for Arabic text: diacritics, letter normalization, tokenization and number to words.
- [Tashaphyne](https://github.com/linuxscout/tashaphyne) - Arabic light stemmer and affix segmenter, for when you need roots rather than full lemmas.
- [Mishkal](https://github.com/linuxscout/mishkal) - Rule-based Arabic diacritization engine with a command line tool and a Python wrapper.
- [Qutrub](https://github.com/linuxscout/qutrub) - Arabic verb conjugator that handles the hollow, defective and hamzated cases most libraries get wrong.
- [Arramooz](https://github.com/linuxscout/arramooz) - Arabic dictionaries packaged for morphological analysis and lookup.
- [FarasaSegmenter](https://github.com/qcri/FarasaSegmenter) - QCRI's Arabic segmenter, a common baseline for tokenization in Arabic pipelines. Java, with a hosted demo.
- [ARBML](https://github.com/ARBML/ARBML) - Collection of Arabic NLP and computer vision projects with notebooks and live demos, a good way to watch a technique run before building on it.
- [Tkseem](https://github.com/ARBML/tkseem) - Arabic tokenization library that wraps several tokenizers behind one interface.
- [Arabic Reshaper](https://github.com/mpcabd/python-arabic-reshaper) - Reshapes Arabic into presentation forms for tools that do no shaping themselves, such as PIL and some PDF libraries.
- [bidi-js](https://github.com/lojjic/bidi-js) - Pure JavaScript implementation of the Unicode bidirectional algorithm, for ordering mixed Arabic and Latin text correctly.
- [AyaSpell](https://github.com/linuxscout/ayaspell) - Arabic Hunspell dictionary, the missing piece for spellchecking Arabic inside editors and apps.
- [stopwords-ar](https://github.com/stopwords-iso/stopwords-ar) - Arabic stopword lists collected from several sources and shipped in a machine-readable form.

## Speech, OCR and vision

- [SILMA TTS](https://github.com/SILMA-AI/silma-tts) - Lightweight open Arabic text-to-speech model, with the training and inference code.
- [Habibi-TTS](https://github.com/SWivid/Habibi-TTS) - Research code, model suite and benchmark for unified dialectal Arabic speech synthesis.
- [Audar TTS](https://github.com/AudarAI/Audar-TTS-V1) - Arabic-first zero-shot speech synthesis: clone a voice from a short sample and read Arabic with it.
- [Whisper Arabic dialectal](https://huggingface.co/oddadmix/whisper-large-v3-arabic-dialectal-v2) - Whisper large-v3 fine-tuned on Arabic dialects, for speech recognition where Modern Standard Arabic models fall apart.
- [Tesseract Arabic models](https://github.com/tesseract-ocr/tessdata) - The Arabic trained data for Tesseract, the quickest route to text out of a scanned Arabic page.

## Datasets and corpora

- [SANAD](https://huggingface.co/datasets/khalidalt/SANAD) - Single-label Arabic news corpus from several outlets, ready to load from Hugging Face.
- [MGB-2](https://huggingface.co/datasets/QCRI/mgb2) - Multi-dialect broadcast speech from Al Jazeera, the standard Arabic speech recognition benchmark.
- [Arabic NLP datasets collection](https://huggingface.co/collections/mena-open-data/arabic-nlp-datasets) - A maintained Hugging Face collection that groups Arabic datasets by task.
- [Hugging Face Arabic datasets index](https://huggingface.co/datasets?language=language%3Aar) - Live filter of every dataset tagged Arabic, useful for spotting what appeared this month.
- [Common Voice Arabic](https://commonvoice.mozilla.org/ar) - Crowdsourced Arabic speech under a public licence, for training and testing speech models.
- [Arabic Wikipedia dumps](https://dumps.wikimedia.org/arwiki/) - Full Arabic Wikipedia dumps in every format Wikimedia publishes.
- [OpenITI](https://github.com/OpenITI) - Large corpus of Islamicate texts in Arabic with tools for text reuse analysis.
- [Shamela](https://shamela.ws) - The Shamela library, a very large collection of Arabic books and the practical source for classical Arabic text.
- [Quranic Arabic Corpus](https://corpus.quran.com) - Word-by-word Quran corpus annotated with grammar, syntax and morphology.

## Language models and benchmarks

- [AraBERT](https://github.com/aub-mind/arabert) - The Arabic BERT that most Arabic work compares against, with pretraining code and several sizes.
- [CAMeL Lab on Hugging Face](https://huggingface.co/CAMeL-Lab) - The lab's Arabic models and datasets in one place, including dialect and sentiment models.
- [Jais family](https://huggingface.co/collections/inception42/jais-family) - Arabic and English model family from Inception, from small models up to a 30B chat model.
- [Fanar](https://huggingface.co/collections/QCRI/fanar) - QCRI's Arabic-centric model family, trained with Arabic as the first language rather than a translation target.
- [ALLaM](https://huggingface.co/humain-ai/ALLaM-7B-Instruct-preview) - SDAIA's Arabic language model, published with an instruct variant.
- [SILMA](https://huggingface.co/silma-ai) - Arabic models from a voice AI lab: a 9B instruct model, a 2B model, embeddings and speech models.
- [AceGPT](https://github.com/FreedomIntelligence/AceGPT) - Arabic-centric large language model built on Llama 2, with the Arabic instruction data released alongside.
- [ArabicMMLU](https://github.com/mbzuai-nlp/ArabicMMLU) - Thousands of Arabic multiple-choice exam questions across school subjects, the usual check on whether a model actually handles Arabic.
- [Arabic LLM Benchmarks](https://github.com/tiiuae/Arabic-LLM-Benchmarks) - Index of Arabic benchmarks for language models, with what each one measures.
- [Open Arabic LLM Leaderboard](https://huggingface.co/spaces/OALL/Open-Arabic-LLM-Leaderboard) - Live ranking of open models on Arabic tasks, the quickest way to see what currently works.

## Fonts and typography

- [Google Fonts Arabic subset](https://fonts.google.com/?subset=arabic) - Every Arabic font on Google Fonts behind one filter, all free to embed.
- [Amiri](https://github.com/aliftype/amiri) - Naskh typeface for body text, the classic choice for long Arabic reading.
- [Cairo](https://github.com/googlefonts/cairo) - Contemporary Arabic and Latin family designed for interfaces.
- [Almarai](https://github.com/googlefonts/almarai) - Neutral Arabic user interface family with a matching Latin, a good default for app screens.
- [Reem Kufi](https://github.com/googlefonts/reem-kufi) - Modern kufic display face for headings and logos.
- [Tajawal](https://github.com/googlefonts/tajawal) - Low-contrast Arabic sans with its own character, useful when Almarai and Cairo start looking alike.
- [Noto Arabic](https://github.com/notofonts/arabic) - Noto's Arabic sources, with Naskh and Kufi styles and wide coverage.
- [IBM Plex](https://github.com/IBM/plex) - Plex ships Arabic next to Latin, so a bilingual product can stay inside one family.
- [Scheherazade New](https://software.sil.org/scheherazade/) - SIL's extended Arabic font with wide diacritic support, built for Quranic and classical text.
- [KFGQPC fonts](https://fonts.qurancomplex.gov.sa/) - King Fahd Complex fonts, including the Uthmanic script most Quran apps use.
- [Aref Ruqaa](https://github.com/aliftype/aref-ruqaa) - Ruqaa style face, for headings that should read as written rather than typeset.
- [Readex Pro](https://github.com/ThomasJockin/readexpro) - Variable Arabic and Latin family built from Lexend, aimed at reading proficiency.

## RTL on the web and in apps

- [Material UI RTL](https://mui.com/material-ui/customization/right-to-left/) - The official path to RTL in MUI, including theme direction and the stylis plugin.
- [Bootstrap RTL](https://getbootstrap.com/docs/5.3/getting-started/rtl/) - Bootstrap ships an RTL build; this page explains how to use it and what changes.
- [Radix Direction Provider](https://www.radix-ui.com/primitives/docs/utilities/direction-provider) - Wraps a Radix app so components read direction from context instead of hard-coded left and right.
- [MDN logical properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_logical_properties_and_values) - The CSS properties that let one stylesheet work in both directions: margin-inline, padding-block and friends.
- [MDN :dir()](https://developer.mozilla.org/en-US/docs/Web/CSS/:dir) - Select elements by text direction in CSS, for the cases where a class is not enough.
- [UAX #9](https://unicode.org/reports/tr9/) - The Unicode bidirectional algorithm itself, the spec to read when mixed-direction text breaks.
- [postcss-rtlcss](https://github.com/elchininet/postcss-rtlcss) - PostCSS plugin that generates the RTL rules from your LTR CSS at build time.
- [rtl-detect](https://github.com/shadiabuhilal/rtl-detect) - Detects whether a locale or a piece of text is RTL, for choosing direction at runtime.
- [stylis-plugin-rtl](https://github.com/styled-components/stylis-plugin-rtl) - RTL plugin for styled-components and emotion, so styled CSS flips with the document direction.
- [tailwindcss-rtl](https://github.com/20lives/tailwindcss-rtl) - Tailwind plugin that adds direction-aware utilities, so one class list serves both directions.
- [Quasar RTL](https://quasar.dev/options/rtl-support) - Quasar's RTL support, including running both directions from one codebase.
- [Flutter internationalization](https://docs.flutter.dev/ui/accessibility-and-internationalization/internationalization) - Flutter's own guide to localization and RTL, including the widgets that flip on their own.

## Hijri dates and calendars

- [Umm al-Qura calendar](https://github.com/umalqura/umalqura) - Zero-dependency Hijri calendar in JavaScript using the Umm al-Qura tables, for dates that match Saudi official calendars.
- [Taqwim](https://github.com/boussadjra/taqwim) - Hijri date utilities plus an accessible calendar component, if you need the UI as well as the math.

## APIs and data services

- [AlQuran Cloud](https://alquran.cloud/api) - Free Quran API with text, translations, audio and tafsir by ayah.
- [Quran Foundation developer docs](https://api-docs.quran.com) - The official API documentation behind the Quran.com apps.
- [Aladhan](https://aladhan.com/prayer-times-api) - Prayer times and Hijri date conversion API, with calculation methods per country.
- [Hadith API](https://hadithapi.com) - Free hadith API with Arabic and English text and book and chapter structure.
- [Alfanous](https://github.com/Alfanous-team/alfanous) - Quran search engine with an API, including morphological search rather than plain substring matching.

## Open-source Arabic apps

- [Quran for Android](https://github.com/quran/quran_android) - Long-running open-source Quran reader for Android, a real app to learn from rather than a demo.
- [Mihrab](https://github.com/mihrabhq/mihrab) - Offline-first Muslim companion: prayer times from published timetables, adhan, mushaf with tajweed and hifz tracking.
- [Al-Azan Compose](https://github.com/meypod/al-azan-compose) - Ad-free adhan and qibla app in Kotlin Compose, small enough to read end to end.

## Learning resources in Arabic

- [Elzero Academy](https://elzero.org) - Arabic web development curriculum with full courses and roadmaps, the most used starting point for Arabic-speaking beginners.
- [Hsoub Academy](https://academy.hsoub.com) - Arabic courses with structured learning paths and projects, free and paid.
- [Satr](https://satr.codes) - Arabic learning platform for programming, with courses and exercises in Arabic.
- [Rwaq](https://www.rwaq.org) - Arabic open online courses from Arab instructors, including programming tracks.
- [Edraak](https://www.edraak.org) - Arabic MOOC platform with computer science and programming courses.
- [Khan Academy Arabic](https://ar.khanacademy.org) - Arabic math and science lessons, the groundwork before most computer science coursework.
- [freeCodeCamp Arabic](https://www.freecodecamp.org/arabic/) - freeCodeCamp's curriculum and articles in Arabic.
- [Tuwaiq Academy](https://tuwaiq.edu.sa) - Saudi academy running Arabic bootcamps in programming and data.
- [Doroob](https://www.doroob.sa) - Saudi government training platform with Arabic courses, including technical tracks.
- [free-programming-books Arabic](https://github.com/EbookFoundation/free-programming-books/blob/main/books/free-programming-books-ar.md) - The Arabic section of the free-programming-books list, books and courses grouped by language and topic.
- [Learn to program in C](https://github.com/Hamza5/Learn-to-program-with-C_AR) - Arabic translation of OpenClassrooms' C course, one of the few structured Arabic C texts.

## Communities and people to follow

- [Hsoub I/O](https://io.hsoub.com) - Arabic community forum for developers and designers, question and answer style, run by Hsoub.
- [awesome-in-arabic](https://github.com/abdumostafa/awesome-in-arabic) - Arabic-speaking developers, channels and podcasts worth following, collected in one list.
- [awesome-arabic-speakers](https://github.com/sahaba-ai/awesome-arabic-speakers) - Arabic speakers' open-source contributions in tech, kept up to date by contributors.

## Other Arabic lists

- [awesome-arabic-dev](https://github.com/hamdibenjarrar/awesome-arabic-dev) - A separate list under the same name. Worth checking before adding an entry here, to avoid duplicating what it already covers.
- [awesome-iraqi-developers](https://github.com/kasimmj/awesome-iraqi-developers) - Iraqi developers, projects and resources, for the regional side of the same idea.

## Contributing

An entry belongs here if a developer building for Arabic needs it and it is currently maintained or still clearly useful. One line per entry, saying what it does and why it earns the place.

To add one, open an issue or a pull request with the link, the section it belongs to and the line you propose. Links are checked before merging; a link that does not load is removed rather than fixed silently. Dead or abandoned projects are dropped, and a project that moved is updated to its new home.

Format: `- [Name](https://example.com) - What it does and why it belongs.` No emojis, no marketing language.
