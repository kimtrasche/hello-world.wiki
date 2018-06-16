# 2018.06.16 개발환경 구축
## 이클립스
- JRE로 기본 세팅되어있는거 JDK로 변경
 - preferences > java > Installed JREs
 - JDK로 변경하고, 디폴트로 설정
- 인코딩 변경 (한글이 깨질수 있음)
 - preferences > General > workspace > Text file Encoding 
 - 기본 MS949 -> UTF8

## 이클립스 Git 설정
- Perspective > Git 추가
- 프로젝트 선택 > 우클릭 Team > Shared Project
- use or create repository... 체크 후 아래 프로젝트 선택
- Create Repository 버튼 클릭 - finish
- 파일들이 다 ? 표시될것임
- 프로젝트 선택 > team > Add to Index > 물음표 사라짐
- 프로젝트 선택 커밋

## 이클립스와 github 연결
- 프로젝트 선택 > 우클릭 > push branch master..
- URI 입력 부분에 github 생성한 프로젝트 URI 넣음 ``# 2018.06.16 개발환경 구축
## 이클립스
- JRE로 기본 세팅되어있는거 JDK로 변경
 - preferences > java > Installed JREs
 - JDK로 변경하고, 디폴트로 설정
- 인코딩 변경 (한글이 깨질수 있음)
 - preferences > General > workspace > Text file Encoding 
 - 기본 MS949 -> UTF8

## 이클립스 Git 설정
- Perspective > Git 추가
- 프로젝트 선택 > 우클릭 Team > Shared Project
- use or create repository... 체크 후 아래 프로젝트 선택
- Create Repository 버튼 클릭 - finish
- 파일들이 다 ? 표시될것임
- 프로젝트 선택 > team > Add to Index > 물음표 사라짐
- 프로젝트 선택 커밋

## 이클립스와 github 연결
- 프로젝트 선택 > 우클릭 > push branch `master`..
- URI 입력 부분에 github 생성한 프로젝트 URI 넣음 ``https://github.com/kimtrasche/hello-world.git``
- next next

```
이후로는 로컬에서 커밋 후, Push 하면 Github로 감
```
