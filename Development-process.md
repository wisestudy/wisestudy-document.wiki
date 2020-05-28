# 개발 진행 프로세스
> Issue 등록에서 개발 완료까지의 프로세스를 정리합니다.

## Read guide
- { ... } : 변경 가능한 값입니다.
- > ...   : 추가 설명(comment)입니다.
- Title   : 제목 입력에 관한 내용입니다.
- Content : 내용 입력에 관한 내용입니다.

## ToC
1. [Issue 등록](#Issue-등록)
2. [개발 진행](#개발-진행)
3. [리뷰 진행](#리뷰-진행)
4. [Issue closing](#Issue-closing)

---

### Issue 등록

Issue 등록은 `Issues` 탭에서 등록하며 되며, 이슈 템플릿을 활용하여 등록해주시면 됩니다.

내용 작성시 기입할 내용이 없는 경우, "**없음**"으로 기입해주세요.

**Issue Template**
```
Title: [FEAT] Issue 제목
Content:
**개발 이슈 내용**
- > {개발할 이슈에 대한 내용을 요약합니다.}

**설계**
- [WIKI](WIKI 링크) > 이슈에 대해 개발전 설계가 필요할 경우 WIKI에 작성하고 설계안에 대한 회고를 갖습니다.

**진행사항** > 이슈를 진행할 각 단계에 대해서 작성합니다.
- [ ] ㅇㅇㅇ
- [ ] ㅇㅇㅇ

**예상완료일**
- > {YYYY-MM-DD} 형식으로 작성해주세요
```

- 대주제에 대해서 개발을 진행할 경우는 Epic 기능을 통해 작성하고, 하위에 세부항목으로 이슈를 정의합니다.
- 이슈를 정의할때는 작은 기능 단위를 기준으로 작성합니다.

---

### 개발 진행
> Git Client로 `SourceTree`를 사용하는 경우를 전제로 작성합니다.

**In SourceTree**
1. develop에서 Branch 생성
    - 오래된 경우 `pull` 먼저 실행하여 최신화 후 진행
2. Branch naming rule
```
feature/#{IssueNumber}-{IssueDescription}

> #{IssueNumber}: 개발하려는 Issue 번호
> {IssueDescription}: 이슈에 대한 간략한 내용
```
3. 개발 전 `push` 하여 원격 브랜치 생성
    - commit이 없어도 push는 가능
4. 개발 간 Commit message rule
```
feat(#{IssueNumber}): {작업내용}
- 상세내용
```
5. Github에서 Pull Request 생성
    - **Pull Request Template**
    ```
    Title: [FEAT] Issue 제목 #N > 이슈의 제목 부분을 그대로 복사하여 입력하면 됩니다.
    Content:
    ### 관련이슈
    - #N > Issue 번호 입력하면 이슈에 연결

    ### 작업내용
    - > 실제 작업한 내용들을 서술합니다.

    ### 특이사항
    - > 작업시 발생한 이슈에 대해 WIKI 링크 또는 간단한 경우 서술합니다. 없을 경우 "없음"을 기술합니다.

    ### 작업시간
    - 0d 0h 0m > 일, 시, 분 단위로 작업에 걸린 시간을 산정하여 기입합니다.
    ```
    - Assignees에 본인을 등록하고, Reviewers는 등록하지 않아도 됩니다.
    - Labels에 `feature` 추가합니다.

---

### 리뷰 진행
> `Pull Request`가 등록되었다는 가정으로 서술합니다.

1. Reviewers 지정
    - MunSeongKim + 각 파트 팀원 전체
2. Labels 추가
    - `review` 레이블 추가
3. Review 처리
    - **수정사항이 발생한 경우**
        - 수정사항 반영 후 아래 형식에 따라 커밋
        ```
        refact(#{IssueNumber}): {수정 작업 내용}
        - {상세 내용}
        ```
        - 우측의 Reviewers에 `새로고침` 모양의 버튼을 클릭하여 리뷰 재요청
    - **approve** 완료 된 경우
        - `Merge ...` 버튼 클릭하여 병합 진행
        - `Delete branch` 버튼으로 원격 브랜치 삭제
4. Revert 진행 케이스
    - Merge 후 이슈로 인해 **Revert** 해야 하는 경우
    - `Revert` 버튼으로 Revert pull request 생성
    - Revert 사유 기입
    - 이후 3번과 같이 Review 진행
    - Merge 되면 이전의 소스로 복구

**Review를 받은 사람 대상**
- Review 진행
    - Review 요청을 받으면 우측 상단의 `Add your review` 버튼을 통해 코드 리뷰 진행
    - 줄 번호를 클릭시 해당 라인에 대해 코멘트를 추가할 수 있습니다.
    - 리뷰를 완료하면 우측 상단의 `Review changes` 버튼으로 아래 항목을 설정하여 진행합니다.
         - **Comment**: 일반적인 코멘트를 작성합니다. Merge와 관련이 없습니다.
         - **Approve**: 코드에 이상이 없으며, Merge 해도 좋다는 의미입니다.
         - **Request changes**: 코드 개선 또는 에러 발생 가능성 등의 이유로 Merge 전 코드 수정이 필요한 경우입니다.

- Merge 조건
    - 2명 이상의 **approve** 되었을 경우 Merge 진행

---

### Issue closing

Pull request가 최종 마무리 되어 **Merge**된 경우 Issue를 `Close` 버튼을 통해 닫으며, 공유할 내용이 있을 경우 코멘트에 등록하여 공유합니다.

**Revert** 등의 사유로 닫힌 이슈를 Re-open하는 경우 해당 사유를 코멘트에 등록해주세요.