* `/home/`
* `/member/`
    * `/member/signup/` : 회원등록 - GET(회원등록 페이지) POST(회원등록 시도)
    * `/member/login/`  : 로그인
    * `/api/member/photographers/<pk>/` : GET - 해당 사진작가
    * `/api/member/photographers/`      : RetrieveListView
    * `/api/member/consumers/<pk>/`     : GET - 해당 소비자
    * `/api/member/consumers/`          : RetrieveListView
* `/market/`
    * `/market/photographers/<pk>/markets/` : GET - 해당 사진작가의 모든 마켓
    * `/market/<pk>/` : GET - 해당 마켓 정보
* `/tag/`
    * `/api/tags/`      : GET - RetrieveListView, POST - 새로운 태그 등록
    * `/api/tags/<pk>/` : GET - 해당 pk의 tag 정보 가져옴, PUT - 해당 태그 수정
    * `/api/tags/recommend/` : GET
* `/contract/`
    * `/api/contract/member/<pk>/contracts/` : Get - RetrieveListView
    * `/api/contract/member/<pk>/contracts/<pk>/` : Get
    * `/contract/market/<pk>/` : GET - 계약 페이지, POST- 계약 시도
* `/review/`
    * `/review/market/<pk>/` : Get - 리뷰 페이지, POST - 리뷰 시도
    * `/review/market/<pk>/reviews/` : GET - RetrieveListView
