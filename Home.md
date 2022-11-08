
# 추천시스템 DRF 프로젝트 (💵 USD 팀)

## 1. 👏 소개
- 프로젝트명 : **Na-Dle** (나랑 들을래?)
  - 'Na-Dle'은 사용자의 취향을 반영하여 취향에 맞는 음악을 추천해주고, 취향이 비슷한 다른 사용자의 플레이리스트를 보여주는 추천서비스 입니다.

<br>

## 2. ⏱︎ 개발기간
- 2022.11.02 ~ 2022.11.08

<br>

## 3. 🦕 역할분담

- 🖥 Frontend
  - 팀원 전체

- ⚙ Backend 
  - 박수인 : 평정, 리뷰
  
  - 이동영 : 유저기능
  
  - 이현지 : 추천시스템
  
  - 정현주 : 평점, 리뷰
  
  - 최해민 : 추천시스템

## 4. 📂 기능 명세서

![](https://velog.velcdn.com/images/haeminchoi2/post/3477fd26-c395-4050-b9b9-8426b49ee16d/image.png)


<br>

## 5. 📗 DB설계

![](https://velog.velcdn.com/images/haeminchoi2/post/49400507-c337-4c45-9a06-dd2e6e825d9b/image.png)

## 6. 📕 API명세서

| 구분 | NAME | method | URL | request | response |
| --- | --- | --- | --- | --- | --- |
| 회원가입 | 회원가입HTML | GET | /users/signup/ |  | 회원가입 html |
|  | 회원가입 | POST | /users/signup/ | {”fullname”:fullname, ”username”:username, ”password”:password} | redirect(”users/signin/”) |
| 로그인 | 로그인HTML | GET | /users/signin/ |  | 로그인 html |
|  | 로그인 | POST | /users/signin/ | {”username”:username, “password”:password} | redirect(”/”) |
| 로그아웃 | 로그아웃 | POST | /users/logout/ |  | redirect(”/”) |
| 팔로우 | 팔로우 | POST | /users/follow/<int:user_id>/ |  |  |
| 프로필페이지 | 프로필조회 | GET | /users/<str:username> |  | HTML |
|  | 프로필편집 | GET | /users/profile/ | 로그인 유저 | User Object |
|  | 프로필수정 | POST | /users/profile/ | { ”username”:username, “password”:password,”profile_image”:profile_image,”email”:email, ”fullname”:fullname } |  |
| 메인 | 추천시스템 결과 | GET | /musics/recommend |  |  |
| 음원 | 전체음원목록 | GET | /musics/ |  | music Object |
|  | 음원생성 | POST | /musics/ | {”title”:title, ”image”:image, ”artist”:artist, ”album”:album } |  |
|  | 음원상세조회
/리뷰목록 | GET | /musics/<int:music_id> |  | music Object, 
Review Object |
|  | 음원수정 | PUT | /musics/<int:music_id> |  |  |
|  | 음원삭제 | DELETE | /musics/<int:music_id> |  |  |
| 리뷰 | 유저리뷰목록 | GET | /reviews/<int:user_id> |  | Review Object |
|  | 리뷰생성 | POST | /musics/<int:music_id>/reviews/ | { ”content”:content, ”grade”:grade } |  |
|  | 리뷰수정 | PUT | /musics/reviews/<int:review_id>/ | { ”content”:content, ”grade”:grade,} | Review Object |
|  | 리뷰삭제 | DELETE | /musics/reviews/<int:review_id>/ |  |  |

## 5. 🍺 이렇게 문제 해결했어요.
<a href="https://github.com/sparta-USD/Na-dle/wiki/%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85#-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85">상세보기 이동!</a>
