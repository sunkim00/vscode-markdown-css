# vscode-markdown-css

VS Code Markdown 미리보기용 개인 스타일. 두 파일 모두 VS Code 테마와 상관없이 라이트로 표시하고, 글꼴은 VS Code 기본값을 따른다.

| 파일 | 설명 |
|---|---|
| `markdown.css` | 흰 배경, GitHub Light 계열 색 |
| `warm-ivory.css` | 아이보리 배경, 웜그레이 글자, 테라코타 강조색 |

```json
"markdown.styles": ["https://cdn.jsdelivr.net/gh/sunkim00/vscode-markdown-css@main/warm-ivory.css"]
```

`@main`은 jsdelivr 캐시 때문에 반영이 늦을 수 있으므로 `@<커밋해시>`로 고정해 쓰면 바로 반영된다.
