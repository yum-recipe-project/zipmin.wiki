


## 1. Git 브랜치 생성 및 정리

### 1.1 브랜치 생성

원격에 브랜치가 이미 있는 경우 원격 브랜치 정보를 최신 상태로 가져온 후 원격 브랜치를 기준으로 로컬 브랜치를 생성하고 이동합니다.

```
git fetch
git checkout -b feat/recipe origin/feat/recipe
```

원격 브랜치가 없는 경우 로컬에서 생성한 후 원격에 올립니다.

```
git switch -c feat/recipe
git push -u origin feat/recipe
```

<br/><br/>

### 1.2 브랜치 정리

원격에서 삭제되어 로컬에만 남은 죽은 원격 추적 브랜치를 정리합니다.

```
git remote prune origin
```

다른 브랜치로 전환한 후 불필요한 로컬 브랜치를 삭제합니다. 이때 안전 삭제(-d 옵션)는 대상 브랜치가 현재 브랜치에 이미 병합된 경우에만 가능합니다.

```
git branch -d feat/recipe
```

