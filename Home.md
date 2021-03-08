# mdbook 설치

https://rust-lang.github.io/mdBook/cli/index.html 을 참고해서 mdbook 을 설치합니다.

cargo 가 이미 설치되어있다면 `cargo install mdbook` 만 실행하면 됩니다.

# mdbook 실행

프로젝트 최상위 폴더에서 `mdbook serve` 를 실행합니다.

브라우저에서 https://localhost:3000 에 접속하면 현재 소스가 보입니다.

# 소스 폴더

`src-en/*` 에는 참조용 영어원문이 들어있습니다. 나중에 새버전의 원문이 나올 경우, 이곳에 복사한 후 diff 해서 확인하려합니다.

`src/*` 에 번역 작업용 파일들이 있습니다.

# 작업 방식

Issues 에 "OOO파일을 작업하겠습니다" 라고 올려주시고, 댓글로 진행상황을 공유해주세요.

작업후에는 PR로 작업한 내용을 올려주세요. 