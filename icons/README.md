# Icon Library

All icon files go in this folder. The subscription file is `icons.json` in the repository root.

## Naming rules

- PNG format only. File name: `<CharacterName><Number>.png`, numbering starts at 1, no spaces
  - Examples: `DanHeng1.png`, `Frieren1.png`, `Frieren2.png`
- One character can have multiple icons; just keep numbering up

## JSON rules

For each new icon, add one entry to `icons` in the root `icons.json`:

```json
{
  "name": "Frieren",
  "url": "https://raw.githubusercontent.com/Mai486/mai/main/icons/Frieren1.png"
}
```

- `name` is the character name only, without the number (multiple icons of the same character share the same name)
- `url` is the raw GitHub link of the file, always in this format:
  `https://raw.githubusercontent.com/Mai486/mai/main/icons/<file name>`

## Subscription URL

Once icons are uploaded and `icons.json` is updated, import with:

https://raw.githubusercontent.com/Mai486/mai/main/icons.json
