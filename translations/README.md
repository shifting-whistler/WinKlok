# WinKlok translations / WinKlok 多语言

WinKlok ships with English, Simplified Chinese (`zh-CN`) and Traditional Chinese
(`zh-TW`). Select the language in **Settings → General → Language**, or keep
**Follow Windows**.

WinKlok 内置英文、简体中文（`zh-CN`）和繁体中文（`zh-TW`）。可在
**设置 → 常规设置 → 语言** 中切换，或保留“跟随系统”。

## Add a language without rebuilding / 无需重新编译添加语言

Put a UTF-8 `.wklang` file in `%LOCALAPPDATA%\WinKlok\translations\` and restart
Explorer. The language appears in the Language list. Missing rows fall back to
English, so a partial translation is valid.

将 UTF-8 编码的 `.wklang` 文件放入 `%LOCALAPPDATA%\WinKlok\translations\`，
重启 Explorer 后即可在语言列表中选择。缺失的条目会自动回退英文，因此可以逐步补全。

```text
# Lines starting with # are comments. code and name are required.
code=fr-FR
name=Français

# English source text <TAB> translation
Settings	Paramètres
Calendar	Calendrier
Tasks	Tâches
```

Use a tab between the columns; `English => translation` and `English=translation`
also work. Keep placeholders such as `%d` and `%s` unchanged.

两列之间使用制表符；也支持 `English => translation` 和 `English=translation`。
请保留 `%d`、`%s` 等占位符不变。

## Add a built-in language / 添加内置语言

Copy `kLangZhCN` or `kLangZhTW` in `WinKlok.wh.cpp`, translate the right-hand
column, then add one line in `i18n::Init()`:

复制 `WinKlok.wh.cpp` 中的 `kLangZhCN` 或 `kLangZhTW`，翻译右侧列，然后在
`i18n::Init()` 中添加一行：

```cpp
AddBuiltinLocked(L"fr-FR", L"Français", kLangFrFR, ARRAYSIZE(kLangFrFR));
```

To add a new string, add one row to each language table. Unknown text stays in
English, so existing translations keep working.

新增界面文字时，在每个语言表中添加一行即可；未翻译的文字保持英文，不会影响已有翻译。

## Notes / 说明

- Date patterns such as `dddd, MMMM d` are Windows date format strings.
- Weekday and month names follow the locale of the selected language.
- Event titles, task text and other user data are never translated.

- `dddd, MMMM d` 等日期格式使用 Windows 日期格式字符串。
- 星期和月份名称跟随所选语言对应的区域设置。
- 事件标题、任务内容等用户数据不会被翻译。
