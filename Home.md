### 사용자 기능 사항

1) 인증
     - [회원가입](https://github.com/chljidn/docker/blob/36f9d90f429318bb8ac57aa6beca71280a246070/cos_project3/common/views/auth_views.py#L15)
     - [로그인](https://github.com/chljidn/docker/blob/36f9d90f429318bb8ac57aa6beca71280a246070/cos_project3/common/views/auth_views.py#L36)


2) 마이페이지
     - [내 정보 조회](https://github.com/chljidn/docker/blob/36f9d90f429318bb8ac57aa6beca71280a246070/cos_project3/common/views/auth_views.py#L71)
       - 정보 : 내 상세 정보, 좋아요 목록, 리뷰 목록, 추천 목록, QNA 목록
     - [내 정보 수정](https://github.com/chljidn/docker/blob/36f9d90f429318bb8ac57aa6beca71280a246070/cos_project3/common/views/auth_views.py#L93)
     - [회원탈퇴](https://github.com/chljidn/docker/blob/36f9d90f429318bb8ac57aa6beca71280a246070/cos_project3/common/views/auth_views.py#L101)


3) 화장품 추천
     - [이미지 업로드 및 화장품 추천](https://github.com/chljidn/docker/blob/36f9d90f429318bb8ac57aa6beca71280a246070/cos_project3/app/views.py#L27) 
     - [내 추천 목록 조회](https://github.com/chljidn/docker/blob/36f9d90f429318bb8ac57aa6beca71280a246070/cos_project3/app/views.py#L48)
     - [내 추천 파일 다운로드](https://github.com/chljidn/docker/blob/36f9d90f429318bb8ac57aa6beca71280a246070/cos_project3/app/views.py#L66)
     - [내 추천 파일 삭제](https://github.com/chljidn/docker/blob/36f9d90f429318bb8ac57aa6beca71280a246070/cos_project3/app/views.py#L79)

4) 좋아요
     - [좋아요 생성/ 좋아요 삭제](https://github.com/chljidn/docker/blob/36f9d90f429318bb8ac57aa6beca71280a246070/cos_project3/app/views.py#L93)
     - [내 좋아요 목록 확인](https://github.com/chljidn/docker/blob/36f9d90f429318bb8ac57aa6beca71280a246070/cos_project3/common/views/auth_views.py#L71)

5) QNA 
     - 전체 QNA 리스트 조회 
          - 조건에 따른 검색
     - 상세 QNA 페이지 조회
     - 상세 QNA 작성(생성)
     - 상세 QNA 내용 수정/ 상세 QNA 삭제(내가 작성한 QNA 일 경우)

6) 리뷰   
     - 전체 리뷰 리스트 조회 
          - 조건에 따른 검색
     - 상세 리뷰 페이지 조회
     - 상세 리뷰 작성(생성)
     - 상세 리뷰 내용 수정/ 상세 리뷰 삭제(내가 작성한 리뷰 일 경우)