# [ 서버 관리자 + 게임 유저 ] 공통 기능
## 1. 등록되어있는 선수들을 정보를 검색하거나 추가,수정 등등의 기능을 하는 함수들.


    * update_player(node *h)

    👉 입력받은 선수의 정보를 수정한다  --> 포지션 정보를 입력받아서, 각 포지션마다 필요한 능력치도 함께 수정한다.   
      (여기에 사진 삽입)   

(사진 엄청 간단히 설명)
   
    * delete_player(node *h) 

    👉입력받은 선수의 정보를 삭제한다. --> 입력받은 선수가 텍스트 파일에 있는지 찾아보고 삭제.

'

     * open_file(node *h)

     👉선수 정보를 리스트에 저장한다. 

    
'    

      * server_filesave(node *h)

    👉리스트에 저장된 선수 정보를 파일에 저장한다.

'
   
    * data_player(node *t)

    👉 선수들의 상세 정보, 포지션별 세부 스텟까지 포함하여 출력한다
'
   
    * read_player(node *h); // 선수 정보를 포지션 별로 구분하여 볼 수 있는 함수 

    👉
'
   
    * read_squad(node *h,int n); // 자신의 스쿼드를 볼 수 있는 함수 

    👉
'
   
    * buy_player(node *h,int *account,int n); // 선수 구입 함수

    👉
'
   
    * sell_player(node *h,int *account,int n); // 선수 판매 함수 

    👉
'
   
    * sell_player(node *h,int *account,int n); // 선수 판매 함수

    👉
'
   
    * cmp_player(node *h); // 선수 비교 함수 

    👉
'
   
    * read_all_players(node *h); // 모든 선수 정보를 보는 함수

    👉


***

# 2. Client의 계정을 받고, 그 계정이 입력하는 메뉴를 받는 기능


'
   
    * server_login(); // 서버 로그인 함수 

    👉
'
   
    * select_server(); // 서버 메뉴 함수 

    👉
'
   
    * select_client(); // 유저 메뉴 함수 

    👉

***


# 3. 선수들 저장 형태를 조정하는 함수

   
    * deallocation(node *h); // 링크드 리스트 할당을 해제 함수

    👉
# 4. 유저 계정을 등록, 로그인 혹은 데이터를 로딩하는 기능

'
   
    * int sign_in_or_up(); // 회원가입 로그인 선택하기 

    👉
'
   
    * void sign_in(); // 유저로서 회원가입 하기 

    👉
'
   
    * int sign_up(); // 유저로서 로그인 하기 

    👉
'
   
    * int get_account(int n); // 해당 계좌 읽어들이기 

    👉
'
   
    * void save_account(int u,int n); // 계좌파일로 업로드

    👉