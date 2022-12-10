Currently, WPF client can be deployed as a self-contained application for the following operating systems:

- [x] Windows
- [ ] Android

---

## Publish to Windows

```bash
wpf> dotnet publish --configuration Release --runtime win-x64 --self-contained true /p:PublishSingleFile=true
```