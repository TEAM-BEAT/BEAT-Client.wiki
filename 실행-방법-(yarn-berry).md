본 프로젝트는 package manager로 yarn berry 를 선택하였다.
일반적으로 프론트 프로젝트 작업에 VSC를 사용하기 때문에 사전 설치 및 세팅 작업이 필요하다.


1. 
![image](https://github.com/Project-Catcher/catcher-service/assets/49890780/3ec143fa-3638-4e7c-96a8-18552608b0ec)

위 사진과 같은 vsc extension을 설치한다.

2. 
```
yarn dlx @yarnpkg/sdks vscode
```

위 커맨드를 입력하여 vsc용 에디터 sdk를 설치한다.

3.
- `cmd + shift + p` 를 누른 뒤, `> select typescript version` 를 입력한다.
- "TypeScript 버전 선택"을 선택한다.
- "Workspace 버전 사용"을 선택한다.

현재 (init 직후) 기준으로 Workspace 버전은 `5.2.2` 이다.
(아닐경우 댓글 혹은 수정)
