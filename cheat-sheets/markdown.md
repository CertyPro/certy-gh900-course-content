# Markdown cheat sheet

GitHub renders Markdown in READMEs, issues, pull requests, comments, and wikis.

## Text

```markdown
# Heading 1
## Heading 2
### Heading 3

**bold**  _italic_  ~~strikethrough~~  `inline code`

> A blockquote
```

## Lists

```markdown
- Bullet
- Another bullet
  - Nested bullet

1. First
2. Second

- [ ] Unchecked task
- [x] Completed task
```

## Links and images

```markdown
[Link text](https://example.com)
![Alt text for the image](path/to/image.png)
```

## Code blocks

````markdown
```bash
echo "fenced code block with syntax highlighting"
```
````

## Tables

```markdown
| Column A | Column B |
| --- | --- |
| Cell 1 | Cell 2 |
```

## GitHub extras

```markdown
Closes #12            <!-- links and closes an issue when a PR merges -->
@username             <!-- mentions a person -->
- [ ] task list       <!-- renders as a checkbox on GitHub -->
```

## Remember for the exam

Task lists, issue references (`#12`), and mentions (`@user`) are GitHub flavoured
Markdown features that show up in collaboration questions.
