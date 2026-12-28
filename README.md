# Irtqa Arabic Terminology — مصطلحات عربية من المعاجم

A skill that helps Claude pick Arabic terms from published glossaries and official documents instead of guessing. It lists 33 source entries (27 of them Saudi), says which ones suit each field, and tells Claude to mark a term as unverified when it has not read the glossary entry.

## What it does
- Points to the right source by field: digital services, data and AI, cybersecurity, law, finance, e-learning, statistics, media and more.
- Ranks the sources within each field, so conflicts between a field's listed sources are settled by rank.
- States the Siwar platform's data retention and attribution terms.
- Prefers Saudi sources, then six supporting ones such as UNTERM and WIPO Pearl.
- Protects keys and placeholders such as `{count}` when editing translation files.
- Returns a table: English term, Arabic term, source and link, and whether the entry was read.

## Example prompts
- "Translate these UI strings into Arabic and cite the glossary for each term."
- «راجع مصطلحات هذا الملف ووحّدها بحسب المعاجم السعودية.»

## What it runs, sends and stores
The plugin is text only. It has no scripts, hooks, MCP servers or credentials, and it stores nothing. Claude may use its own web search or browsing tools to open a glossary, under your settings.

It contains source names and publishers, not glossary content. The publishers listed do not sponsor or endorse this plugin.

See the [privacy policy](PRIVACY.md).

## بالعربية
مهارة تعين Claude على اختيار المصطلح العربي من معاجم ووثائق منشورة بدل الاجتهاد. تضم أسماء 33 مصدرًا، منها 27 سعوديًّا، وترتيبها داخل كل مجال، وقواعد للترجيح والصدق في النسبة. لا تشغّل برامج، ولا تجمع بيانات، ولا تتضمن محتوى المعاجم. وذكر الجهات لا يعني رعايتها للإضافة أو اعتمادها لها.

## Author
Created by SLE for Irtqa Education Association (جمعية ارتقاء التعليمية).

## License
MIT. See `LICENSE` and `NOTICE`. The association's name and logo are not covered by the MIT license.
