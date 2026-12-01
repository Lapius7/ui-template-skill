# Contributing

Thanks for your interest in UI Template SKILL.

## Reporting a problem or an idea

- Search [existing issues](https://github.com/Lapius7/ui-template-skill/issues) first.
- For a look that does not match a skill's description, include a screenshot and the browser.
- For a security problem, follow [SECURITY.md](SECURITY.md) instead of opening an issue.

## Pull requests

1. Open an issue first for a new UI type or anything larger than a small fix.
2. Keep each pull request to one skill.
3. Keep `SKILL.md`, the CSS and `example.html` in agreement: a value changed in one is changed in all three.
4. Open `assets/example.html` in a browser and check the hover and entrance motion before you push.

## Layout of a skill

```text
skills/ui-<type>/SKILL.md
skills/ui-<type>/assets/<type>.css
skills/ui-<type>/assets/example.html
```

`SKILL.md` needs `name` (the folder name) and a `description` that says when to use it.
