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
   
    * read_player(node *h)

    👉 입력받은 포지션의 선수들을 출력해준다
'
   
    * read_squad(node *h,int n) 

    👉 해당 유저가 구매한 선수들 = 스쿼드를 출력해준다
'
   
    * buy_player(node *h,int *account,int n)

    👉선수의 이름을 검색하여 구매할 수 있다. 
       1) 유저가 가지고 있는 돈이 얼마인지도 확인하여, 가격 > 잔고 이면 구매할 수 없다
       2) 이미 팔려있다면 살 수 없다.
           
'
   
    * sell_player(node *h,int *account,int n)

    👉 팔려고 하는 선수의 이름을 입력받아 팔 수 있다. 판매 후에는 그 가격만큼 잔고에 돈이 추가된다. 
'
   
   
    * cmp_player(node *h)

    👉 두 선수의 각 능력치를 비교하여 볼 수 있고, 한 선수에 대한 세부사항을 볼 수도 있다.
'
   
    * read_all_players(node *h)

    👉모든 포지션 선수들을 출력해준다. 순서는 Striker  ->  Defender -> GoalKeeper 순으로 출력

'
      

     * random_stat_allocation(int *s,int n)

      👉 선수들의 능력치를 선수의 가격에 따라 임의로 정해주는 함수.

***

# 2. Client의 계정을 받고, 그 계정이 입력하는 메뉴를 받는 기능


'
   
    * server_login()

    👉서버 관리자로서 로그인 할 때 사용되는 함수. 
       관리자는 1명으로 , 아이디와 비밀번호가 정해져있다.
'
   
    * select_server()

    👉 서버 관리자로 로그인을 하였을 때, 관리자로서 사용할 수 있는 메뉴들을 출력하고 입력받아 기능을 수행한다.
'
   
    * select_client()

    👉 게임 유저(사용자)로 로그인 하였을 때, 유저가 사용할 수 있는 메뉴들을 출력하고 입력받아 기능을 수행한다.

***


# 3. 선수들 저장 형태를 조정하는 함수

   
    * deallocation(node *h)

    👉선수들의 저장 형태가 linked list로 되어있는데, link가 다시 되어야 할 때 할당을 해제하고 다시 연결하기 위해 사용되는 함수.
'

    *  reset_data(node *t,node *h)

    👉 서버 관리자로 로그인하였을 때, 업데이트된 linked lists를 가져온다.

***

# 4. 유저 계정을 등록, 로그인 혹은 데이터를 로딩하는 기능

'
   
    * sign_in_or_up()

    👉 회원가입을 할지 로그인을 할 지 입력을 받는 함수
'
   
    * sign_in()

    👉유저 회원가입을 하는 함수.
       받는 정보로는 ID , Password가 있다.. 
       ID : 가입하려고 하는 ID가 이미 txt파일에 존재하면 해당 ID로 만들 수 없다.
       Password : 입력하고 확인을 목적으로 한 번 더 입력을 받는다.
'
   
    * sign_up()

    👉 유저 로그인 함수
       ID를 입력하고, txt파일에 그 ID가 있으면 그 ID와 함께 저장되어있는 Password를 가져온다
       입력받은 Password와 저장되어 있는 Password가 일치하는지 확인하여 로그인
'
   
    * get_account(int n)

    👉 txt 파일에 저장되어있는 해당 유저의 잔고를 불러온다. 
'
   
    * save_account(int u,int n)

    👉 현재 로그인 되어있는 user의 account 정보들을 txt파일에 업로드한다.