# Icon Library

All icon files go in this folder. The subscription file is `icons.json` in the repository root.

## Naming rules

- PNG format only
- File name is the character's Chinese name, with NO number suffix: `<CharacterName>.png`
  - Examples: `樱岛麻衣.png`, `星野爱.png`, `雷姆.png`
- If the same character has more than one icon, tell them apart with a scene word instead of a number
  - Examples: `樱岛麻衣生气.png`, `星野爱喝咖啡.png`, `星野爱抱兔子.png`

## JSON rules

For each new icon, add one entry to `icons` in the root `icons.json`:

```json
{
  "name": "樱岛麻衣",
  "url": "https://raw.githubusercontent.com/Mai486/mai/main/icons/樱岛麻衣.png"
}
```

- `name` is the character's Chinese name only, without any suffix (multiple icons of the same character share the same name)
- `url` is the raw GitHub link of the file, always in this format:
  `https://raw.githubusercontent.com/Mai486/mai/main/icons/<file name>`

- Entries in `icons.json` are sorted by the pinyin of the character's name, A-Z
  - Icons of the same character stay together, ordered by the scene word's pinyin
  - If two different characters share the same pinyin spelling, order by tone (e.g. 梅 méi before 美 měi)
  - New icons are inserted at their sorted position, not appended at the end

## Subscription URL

Once icons are uploaded and `icons.json` is updated, import with:

https://raw.githubusercontent.com/Mai486/mai/main/icons.json
