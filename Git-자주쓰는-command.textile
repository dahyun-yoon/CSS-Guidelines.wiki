git commit --amend
git log -1

remote 커밋 삭제
git reset HEAD^ --hard
git reset --soft HEAD~1
git reset --hard ORIG_HEAD
git revert "commit_number"
# a text editor will open, close it with ctrl+x (editor 
git push dhyoon "your_branch"
git log --branches --not --remotes 푸쉬안됨 브런치 커밋 확인
git push dhyoon --delete <branch_name> (remote 브런치 삭제)
git push --force (강제 push)
git stash/git stash pop(로컬 임시저장)

git branch -m 변경전 변경후
git push --set-upstream dhyoon new_branch
git push dhyoon :삭제할 이전 브런치 이름

git fetch --prune
git remote prune origin
git clean -fd --dry-run
git clean -f
git log --author
git log -p -2 (단락으로 2줄 표시)
git log -U1 --word-diff

remote에서 바로 당겨받기
git checkout -t origin/eventsource

레포지토리에서 초기셋팅 안되면
 git remote set-url origin git@gitlab.hancom.io:netffice24/netffice-web-app.git