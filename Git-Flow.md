# 1. 개념

## 1.1. Git flow란?

브랜치를 나누는 방법에 대한 분류 중 하나로, 브랜치를 5종류로 나누어 관리하는 전략이다.
<br>

- 브랜치 종류: main, develop, feature, release, hotfix
<br>

## 1.2. branch 종류
1. **main(master) 브랜치**
    
    **서비스를 직접 배포**하는 역할을 하는 브랜치.
    
    제품을 출시할 때 해당 브랜치를 사용하며, release 브랜치에서 QA 검사가 끝난 후 main으로 병합하여 출시
<br>
    
2. **develop 브랜치**
    
    **다음 출시 버전을 개발**하는 브랜치로 feature에서 개발된 코드들이 합쳐짐
<br>
    
3. **feature 브랜치**
    
    각 **기능을 개발**하는 브랜치.
    
    해당 브랜치에서 개발 후 develop 브랜치로 merge
<br>
    
4. **release 브랜치**
    
    **이번 출시 버전**을 준비하는 브랜치
    
    배포 하기 전 내용을 QA(품질 검사) 하기 위한 브랜치로, 개발이 완료되면 develop 브랜치에서 release 브랜치를 파생하여 버그 수정 및 품질 검사를 진행 → 이후 다시 develop으로 병합
    
    release 브랜치에서 QA가 완료되면 develop과 main 브랜치로 동시 병합하며 이때 버전이 업데이트됨
    
    ex) v0.4 → v1.0
<br>
    
5. **hotfix 브랜치**
    
    **main 브랜치 출시 후 발생한 버그를 수정**하는 브랜치
    
    수정 후 다시 main으로 병합하며, 이때 버전이 업데이트됨.
    
    ex) v0.1 → v0.2
<br>

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9c98bee0-7b43-4ad8-b663-b06b0420d3bc/b9e5c6ea-f3f9-4069-b56d-23cce80c3e1a/Untitled.png)