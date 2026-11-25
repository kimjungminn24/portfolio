## 프로젝트 소개

AI가 그림을 그리고 사람은 결과를 확인하는 일방적인 방식이 아니라, 같은 캔버스를 번갈아 수정할 수 있는 협업 도구를 만들었습니다.

AI가 브라우저에서 픽셀을 그리는 동안 사용자가 작업을 멈추고 직접 수정하거나 메모를 남길 수 있습니다. 이후 AI에게 작업을 넘기면 다음 작업을 이어갈 수 있습니다.

Go로 단일 바이너리를 제공하며, MCP 서버를 통해 Claude Code, Codex CLI 등 MCP를 지원하는 클라이언트에서 사용할 수 있습니다.

## 주요 기능

- 픽셀 그리기 및 캔버스 편집
- 도형, 셰이딩, 디더링 도구
- 스프라이트 갤러리
- 캔버스 읽기 및 수정 도구
- MCP 기반 AI 협업
- 작업 중 사용자 개입 및 메모 전달

`npx -y pixelduet` 또는 `go install`로 설치할 수 있습니다.

[![pixelduet MCP server](https://mcprush.com/badge/pixelduet-mcp/card.svg)](https://mcprush.com/to/pixelduet-mcp?ref=badge)
