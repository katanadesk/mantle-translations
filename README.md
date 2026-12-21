# Mantle translations

The text players see in [Mantle](https://mantleplatform.com/)'s menus and game screens, in 30 languages. One file per language.

**Every translation here started as an AI draft.** If you speak one of these languages, you can make it sound right. Fixing a single line helps.

## Fix a line in your browser

1. Open your language's file from the list below.
2. Click the pencil icon. GitHub makes your own copy to edit.
3. Search for the English or the wrong wording, and change the `msgstr` text under it.
4. Click **Commit changes**, then **Propose changes**, then **Create pull request**.

Not sure how to do that? [Open an issue](../../issues/new) with the language, the wording now, and what it should say.

You can also download the file and use a free editor such as [Poedit](https://poedit.net/).

## What an entry looks like

```
#. Key:	Settings.Resume
msgctxt "Mantle,Settings.Resume"
msgid "Resume"
msgstr "Fortsetzen"
```

- Change only `msgstr`. Leave `msgctxt`, `msgid` and the `#` lines alone: the game uses them to find the text.
- Keep everything in curly brackets, such as `{0}` or `{Name}`. The game puts a name or a number there. You can move it to where your language needs it.
- Some lines have parts like `{0}|plural(one=player,other=players)`. Translate the words after each `=`. Use the plural forms your language needs: `zero`, `one`, `two`, `few`, `many`, `other`. Always keep `other`.
- Write a quote mark inside the text as `\"` and a line break as `\n`.
- Keep button text short. There is little room on screen.
- The same English can appear more than once, because it is used in different places. Fix each one.
- Leave names as they are: Mantle, Unreal Editor, Steam, Epic, NVIDIA Reflex.

## Languages

| Language | File |
| --- | --- |
| Arabic | [ar/Mantle.po](ar/Mantle.po) |
| Bulgarian | [bg/Mantle.po](bg/Mantle.po) |
| Chinese (Simplified) | [zh-Hans/Mantle.po](zh-Hans/Mantle.po) |
| Chinese (Traditional) | [zh-Hant/Mantle.po](zh-Hant/Mantle.po) |
| Czech | [cs/Mantle.po](cs/Mantle.po) |
| Danish | [da/Mantle.po](da/Mantle.po) |
| Dutch | [nl/Mantle.po](nl/Mantle.po) |
| Finnish | [fi/Mantle.po](fi/Mantle.po) |
| French | [fr/Mantle.po](fr/Mantle.po) |
| German | [de/Mantle.po](de/Mantle.po) |
| Greek | [el/Mantle.po](el/Mantle.po) |
| Hungarian | [hu/Mantle.po](hu/Mantle.po) |
| Indonesian | [id/Mantle.po](id/Mantle.po) |
| Italian | [it/Mantle.po](it/Mantle.po) |
| Japanese | [ja/Mantle.po](ja/Mantle.po) |
| Korean | [ko/Mantle.po](ko/Mantle.po) |
| Malay | [ms/Mantle.po](ms/Mantle.po) |
| Norwegian | [nb/Mantle.po](nb/Mantle.po) |
| Polish | [pl/Mantle.po](pl/Mantle.po) |
| Portuguese (Brazil) | [pt-BR/Mantle.po](pt-BR/Mantle.po) |
| Portuguese (Portugal) | [pt-PT/Mantle.po](pt-PT/Mantle.po) |
| Romanian | [ro/Mantle.po](ro/Mantle.po) |
| Russian | [ru/Mantle.po](ru/Mantle.po) |
| Spanish (Latin America) | [es-419/Mantle.po](es-419/Mantle.po) |
| Spanish (Spain) | [es/Mantle.po](es/Mantle.po) |
| Swedish | [sv/Mantle.po](sv/Mantle.po) |
| Thai | [th/Mantle.po](th/Mantle.po) |
| Turkish | [tr/Mantle.po](tr/Mantle.po) |
| Ukrainian | [uk/Mantle.po](uk/Mantle.po) |
| Vietnamese | [vi/Mantle.po](vi/Mantle.po) |

Want a language that is not here? Open an issue.

## What happens next

We review each change and copy it into the game. It reaches players with a later update, not right away. The English text is part of the game, so changes to the English go in an issue.

By sending a change, you confirm it is your own work and agree that Mantle may use, edit and ship it in the game and its materials.
