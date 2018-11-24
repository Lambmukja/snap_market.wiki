* `/home/`
* `/member/`
    * `/member/signup/` : 회원등록 - GET(회원등록 페이지) POST(회원등록 시도)
    * `/member/login/`  : 로그인
* `/market/`
    * `/market/photographer/<pk>/markets/` : GET - 해당 사진작가의 모든 마켓
    * `/market/<pk>/` : GET - 해당 마켓 정보
* `/tag/`
    * `/api/tag/tags/`      : GET - RetrieveListView, POST - 새로운 태그 등록
    * `/api/tag/tags/<pk>/` : GET - 해당 pk의 tag 정보 가져옴, PUT - 해당 태그 수정
    * `/api/tag/recommend/` : GET
* `/contract/`
    * `/api/contract/member/<pk>/contracts/` : Get - RetrieveListView
    * `/api/contract/member/<pk>/contracts/<pk>/` : Get
    * `/contract/market/<pk>/` : GET - 계약 페이지, POST- 계약 시도
* `/review/`
    * `/review/market/<pk>/` : Get - 리뷰 페이지, POST - 리뷰 시도
    * `/review/market/<pk>/reviews/` : GET - RetrieveListView
