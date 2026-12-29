# 에이치 컷 (H Cut)

**에이치 컷**은 무료 오픈소스 영상 편집기 [Concat](https://github.com/jub0t/Concat)을 고친 한국어판입니다. 에이치 크리에이티브가 AI 영상 수업용으로 만들었습니다.

Powered By Concat

## 원본 Concat과 다른 점

- 처음 켜면 한국어 화면으로 열립니다.
- **C** 키로 재생 위치에서 컷을 자릅니다. 원래 키인 Ctrl+B도 그대로 쓸 수 있고, 크롭은 **Shift+C**로 옮겼습니다.
- 프로그램 이름과 아이콘을 에이치 컷으로 바꿨습니다.
- 설정 폴더를 따로 씁니다(`app.hcut.editor`). 원본 Concat과 같이 깔아도 서로 부딪히지 않습니다.
- 자동 업데이트를 껐습니다. 새 판은 이 저장소의 릴리스에서 받습니다.

## 설치

[릴리스](https://github.com/jinhyeongkim0312-alt/h-cut/releases)에서 `HCut-...-windows-x86_64-setup.exe`를 받아 실행합니다. 내 계정에만 설치되므로 관리자 권한이 필요 없습니다.

## 클로드로 편집하기

에이치 컷에는 원본 Concat의 MCP 서버가 그대로 들어 있습니다.

```
claude mcp add hcut -- "%LOCALAPPDATA%\Programs\HCut\hcut.exe" --mcp
```

## 라이선스

원본 Concat은 Jareer Abdullah의 저작물이며 AGPL-3.0-or-later로 공개되어 있습니다. 에이치 컷도 같은 [AGPL-3.0-or-later](LICENSE)를 따르며, 고친 소스 전체를 이 저장소에 공개합니다. Concat의 이름과 로고는 원작자의 상표이며 에이치 컷은 원본 Concat 프로젝트가 만들거나 보증하는 프로그램이 아닙니다([TRADEMARK.md](TRADEMARK.md)). 원본 프로젝트의 안내는 [README_CONCAT.md](README_CONCAT.md)에 그대로 있습니다.
