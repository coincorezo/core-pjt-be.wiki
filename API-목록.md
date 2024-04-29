# 공통

- 공통코드 조회 api
    - GET `/api/commmon-code`

# 메인

- 카테고리별 게시글 리스트 api
    - GET `/api/board`

# 게시판

- 게시글 목록 조회 api
    - GET `/api/board`
- 게시글 등록 api
    - POST `/api/board`
- 게시글 수정 api
    - PUT PATCH `/api/board/{id}`
- 게시글 삭제 api
    - DELETE `/api/board/{id}`
- 게시글 상세 조회 api
    - GET `/api/board/{id}`
- 조회한 게시글 이전글/다음글 조회 api
    - GET `/api/board/{id}/adjacent`

# 댓글

- 댓글 목록 조회 api
    - GET `/api/reply/board/{boardId}`
- 댓글 수정 api
    - PUT PATCH `/api/reply/{replyId}/board/{boardId}`
- 댓글 삭제 api
    - DELETE `/api/reply/{replyId}/board/{boardId}`

# 상점

- 이모티콘 등록 api
    - POST `/api/emoticon`
- 이모티콘 목록 조회 api
    - GET `/api/emoticon`
- 이모티콘 상세 조회 api
    - GET `/api/emoticon/{id}`
- 이모티콘 좋아요 api
    - PUT `/api/emoticon/{id}/like`

# 관리자

- 공통코드
    - 공통코드 등록
        - POST `/api/common-code`
    - 공통코드 수정
        - PUT PATCH `/api/common-code`
    - 공통코드 삭제
        - DELETE `/api/common-code`
    - 공통코드 조회
        - GET `/api/common-code`
- 카테고리 포인트
    - 카테고리 포인트 조회
        - GET `/api/category-points`
    - 카테고리 포인트 수정
        - PUT PATCH `/api/category-points`

# 코인

- 사용자 포인트 조회 api
    - GET `/api/user/points`


# 로그인

# 사용자

- 사용자 프로필 이미지 조회
   - GET `/api/user/profile`

---

그 외
- 파일업로드