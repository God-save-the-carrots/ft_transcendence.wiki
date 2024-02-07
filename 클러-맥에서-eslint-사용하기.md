# Install

1. npm 설치
```bash
/bin/zsh -c "$(curl -fsSL https://raw.githubusercontent.com/veggie-garden/npm-node-installer/main/install_node.sh)"
```

2. npm으로 eslint / prettier 설치
```bash
# eslint
npm install eslint --save-dev

# prettier
npm install prettier --save-dev --save-exact
# prettier와 eslint 충돌 방지
npm install eslint-plugin-prettier eslint-config-prettier --save-dev
```

3. vscode extension 설치
- eslint 설치
- prettier 설치 (선택)

4. package 초기 설정
```bash
npm init

# 뭐라고 계속 나올텐데 수정할 거 없고 그냥 엔터 치기
```
- `node_modules` 폴더가 생성됨

5. eslint 초기 설정 (`.eslintrc.*` 파일이 존재한다면 생략)
```bash
npx eslint --init
```

6. eslint 실행
```bash
# 문제만 보고 싶을 떄 (모든 `*.js` 파일 검사)
npx eslint "**/*.js"

# 문제들을 수정하고 싶을 때
npx eslint "**/*.js" --fix
```

# Side things
1. eslint에서 제외하고 싶은 파일 추가 (.eslintrc.* 안에)
```json
// 여기에 이름 추가
"ignorePatterns": ["frontend/src/three.js", "backend", "frontend/src/threejs/", "frontend/src/game/"],
```