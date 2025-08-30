Welcome to the test-github wiki!

Github에서 세 사람(A,B,C)이 동시에 같은 문서를 고치고, 셋의 변경(a,b,c)이 모두 저장소에 반영되게 만드는 가장 안전한 방법은 \
각자 브랜치에서 작업 → PR(Pull Request) → 순차 병합입니다
- 각자: 문서1 편집 → Create a new branch… → PR 생성
- 병합 순서: A 머지 → B PR에서 Update branch(→ Resolve conflicts 필요 시) → B 머지 → C도 동일
- 최종: main에 a+b+c 모두 반영 완료

1.각자 브랜치에서 수정 시작
  - 저장소에서 문서1 열기 → 오른쪽 위 연필 아이콘(Edit this file) 클릭
  - 수정(A는 a, B는 b, C는 c 추가)
  - 화면 하단에서 Commit changes… 클릭
  - Create a new branch for this commit and start a pull request 선택
    - 브랜치 이름 예: A/feat-a, B/feat-b, C/feat-c
  - Propose changes → Pull request 생성

2.Pull Request 머지
  - 먼저 A의 PR을 main에 Merge → main에는 ‘a’ 반영
  - B의 PR로 가면 “This branch is out-of-date” 메시지가 뜸 → Update branch 클릭
    - 만약 충돌(conflict)이 발생하면 Resolve conflicts 버튼 클릭 → 웹 편집기로 a와 b 모두 남도록 수정 → Mark as resolved → Commit merge
    - 충돌이 없거나 해결 후 Merge pull request → main에 ‘a+b’ 반영
  - C의 PR도 동일하게 Update branch → Resolve conflicts → Merge
    - 최종적으로 main에 ‘a+b+c’ 모두 반영

저장소의 Default branch(main) 에 브랜치 보호 규칙이 걸려 있으면 더 안전합니다(Direct push 금지, PR 필수).
