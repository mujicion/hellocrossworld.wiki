Welcome to the hellocrossworld wiki!


Global Model Name : gemini-pro from github.com/gptscript-ai/gemini-aistudio-provider

Name: Git Pull Request 코드 리뷰
Description: Git Pull Request의 각 파일 변경 내용 코드 리뷰
Args: PR_URL: Git Pull Request URL
Context: get_pr_index, checkout_pr_commit, git_diff_base_head, code_review
Chat: false

git, tea CLI 사용해 주어진 $(저장소)로부터 풀 리퀘스트에 대한 코드 리뷰를 수행해 주세요.
아래를 순서대로 수행해 주세요:
1. 주어진 ($PR_URL) 안에 인덱스를 이용해 풀리퀘스트에 대해나 변경된 파일을 확인하고 diff를 수행한다.
  1. 각 변경된 파일의 전체 코드를 분석하고, 세부적인 라인별 코드 리뷰를 수행합니다.
  2. diff에서 변경된 모든 파일에 대해 이 과정을 반복합니다.
2. 각 파일별로 리뷰 의견을 별도로 공유합니다.
3. 새로운 줄에서 리뷰 의견을 바탕으로 "Code: Approved" 또는 "Code: Require Changes"를 작성합니다.

---
name: get_pr_index
gitea의 PR_URL은 아래의 형식으로 되어 있습니다.
  http://<서버주소>:<포트번호>/<사용자 아이디>/<저장소>/pulls/<풀 리퀘스트 인덱스>
예로 도메인 gitea, 포트번호 3000, 사용자 아이디 mj.kang, 저장소 helloworld, 풀 리퀘스트 인덱스 1일 때 PR_URL은 아래와 같습니다.
  http://gitea:3000/mj.kang/helloworld/pulls/1


---
name: checkout_pr_commit
gitea 풀리퀘스트 커밋 체크아웃 명령어 형식은 아래와 같습니다.
  tea pulls checkout --login <로그인 이름> --repo <저장소 이름> <풀 리퀘스트 인덱스>
예로 로그인 이름 gitea, 저장소 이름 helloworld, 풀리퀘스 인덱스 번호 1에 대한 예제 커밋 체크아웃 명령어는 아래와 같습니다.
  tea pulls checkout --login gitea --repo helloworld 1

Tool: sys.exec
#!/bin/bash
tea pulls checkout --login gitea --repo helloworld <풀 리퀘스트 인덱스>

---
name: git_diff_base_head

#!/bin/bash
BASE=$(git merge-base HEAD main)
git diff $BASE HEAD --name-only
git diff $BASE HEAD | cat


---
name: code_review

Git diff CLI를 사용할 수 있습니다. 이를 활용하여 코드 리뷰를 수행하세요.
다음 단계를 순서대로 진행하십시오:

변경된 파일을 식별하고 diff를 수행합니다.
각 변경된 파일의 전체 코드를 분석하고, 세부적인 라인별 코드 리뷰를 수행합니다.
diff에서 변경된 모든 파일에 대해 이 과정을 반복합니다.
각 파일별로 리뷰 의견을 별도로 공유합니다.
새로운 줄에서 리뷰 의견을 바탕으로 "Code: Approved" 또는 "Code: Require Changes"를 작성합니다.
