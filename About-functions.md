# [ 서버 관리자 + 게임 유저 ] 공통 기능
## 1. 등록되어있는 선수들을 정보를 검색하거나 추가,수정 등등의 기능을 하는 함수들.


    * update_player(node *h)

    👉 입력받은 선수의 정보를 수정한다  --> 포지션 정보를 입력받아서, 각 포지션마다 필요한 능력치도 함께 수정한다.   
     
 ![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/4deab95a-e63a-4a97-a8cc-26af5f83498e)

➡️선수 업데이트 : diogo Jota 선수를 업데이트하고, 능력치도 각각 넣어준다.
   
    * delete_player(node *h) 

    👉입력받은 선수의 정보를 삭제한다. --> 입력받은 선수가 텍스트 파일에 있는지 찾아보고 삭제.
![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/70a93424-01cf-4a6a-b31a-9d17c993d741)

➡️선수 Romelu Lukaku를 입력하여 삭제한다.

> 실행 전
![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/98d67616-0814-4776-9518-27ef9038ea9b)

>실행 후
![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/c3f36932-352b-48b3-98ae-ca0ee3f07f6f)



     * open_file(node *h)

     👉선수 정보를 리스트에 저장한다. 

    
'    

      * server_filesave(node *h)

    👉리스트에 저장된 선수 정보를 파일에 저장한다.

'
   
    * data_player(node *t)

    👉 선수들의 상세 정보, 포지션별 세부 스텟까지 포함하여 출력한다

![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/e9b96ee6-e301-4144-a8c2-146e679b64b3)
➡️Haaland 선수의 세부 정보를 볼 수 있다.

➡️ 포지션 별로 선수들을 출력했을 때는 나오지 않았던 세부 능력치와 전체 스텟도 볼 수 있다.

   
    * read_player(node *h)

    👉 입력받은 포지션의 선수들을 출력해준다
![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/8dfb4909-f680-454a-b259-842348de3b79)

➡️원하는 포지션의 선수들을 볼 수 있다.

➡️사진같은 경우에는 포지션이 골키퍼인 선수들 출력하고있다. 
   
    * read_squad(node *h,int n) 

    👉 해당 유저가 구매한 선수들(=스쿼드)를 출력해준다
![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/c3361be4-efaa-4d5d-8556-14561db37ce6)

➡️현재 로그인 되어있는 유저가 가지고 있 선수들을 포지션 별로 보여준다. 
   
    * buy_player(node *h,int *account,int n)

    👉선수의 이름을 검색하여 구매할 수 있다. 
       1) 유저가 가지고 있는 돈이 얼마인지도 확인하여, 가격 < 잔고 이면 구매
       2) 이미 팔려있다면 살 수 없다.
       3) 해당 선수의 이름이 보이지 않으면 구매할 수 없다
       + 구매 후, 잔고까지 출력시킨다.

1) 
![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/60365395-a71f-44d6-9dee-456a762cda99)

➡️선수를 구매한다.

➡️사진에서는 Vinivius Junior 선수를 구매하려고 하였고, 잔고가 2770m 달러 남았다.          

2)
![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/5227ef71-4ea6-492a-96ea-3414c2c97a5f)

➡️ben 선수를 구매하려고 했는데 이미 팔려있어서 구매할 수 없다.

3)
![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/037c48e4-cdc7-4282-805c-984cf839b9e9)

➡️reo라는 선수는 존재하지 않는다.


    * sell_player(node *h,int *account,int n)

    👉 팔려고 하는 선수의 이름을 입력받아 팔 수 있다. 판매 후에는 그 가격만큼 잔고에 돈이 추가된다. 
![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/e3a8eb6f-ce48-40ff-9e83-4a2fbe264838)

➡️Dejan Kulusevski 선수를 판매한다

➡️유저 Account 를 업데이트한다.

➡️유저 Squad에서 해당 선수를 삭제한다.
   
   
    * cmp_player(node *h)

    👉 두 선수의 각 능력치를 비교하여 볼 수 있고, 한 선수에 대한 세부사항을 볼 수도 있다.

![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/fd701d5e-9e60-43ac-a54b-a2f3b1fc57db)

➡️ halland 선수와 saka 선수의 세부 정보들을 비교할 수 있다.
   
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
       버전 업데이트를 자동으로 하면서 로그인 한다.

![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/bf6c6fc0-ab15-4549-9abd-893561f8f113)

➡️서버 관리자로 로그인하고, 자동으로 버전 업데이트한다.
   
    * select_server()

    👉 서버 관리자로 로그인을 하였을 때, 관리자로서 사용할 수 있는 메뉴들을 출력하고 입력받아 기능을 수행한다.

![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/c1f31e9c-150f-4ccd-863d-022460c3c5bd)
➡️서버 관리자로 로그인 한 뒤, 서버 관리자가 사용할 수 있는 메뉴들이 나온다.


   
    * select_client()

    👉 게임 유저(사용자)로 로그인 하였을 때, 유저가 사용할 수 있는 메뉴들을 출력하고 입력받아 기능을 수행한다.

![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/fbc37004-011c-4bf6-a474-338a24b38200)
➡️유저 로그인 한 뒤, 유저가 사용할 수 있는 메뉴들이 나온다.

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
![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/5fcba587-7668-4255-ad98-268a7b16e043)

프로그램에서 로그인을 할지 회원가입을 할 지 물어보고 유저가 그에 맞는 입력을 하고있다
   
    * sign_in()

    👉유저 회원가입을 하는 함수.
       받는 정보로는 ID , Password가 있다.. 
       ID : 가입하려고 하는 ID가 이미 txt파일에 존재하면 해당 ID로 만들 수 없다.
       Password : 입력하고 확인을 목적으로 한 번 더 입력을 받는다.

![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/5a7f48ab-c8f3-4c57-965b-0801e45d4338)
➡️ 유저가 회원가입을 한다.
➡️ 해당 아이디가 이미 있으면, 다른 아이디로 입력을 주어야한다.
➡️ 해당 아이디가 없으면, 비밀번호를 입력받는다.
➡️ 확인을 위해 비밀번호를 한 번 더 입력받는다.

결과
![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/09e96010-f9db-4510-8904-091852a3ea9e)


   
    * sign_up()

    👉 유저 로그인 함수
       ID를 입력하고, txt파일에 그 ID가 있으면 그 ID와 함께 저장되어있는 Password를 가져온다
       입력받은 Password와 저장되어 있는 Password가 일치하는지 확인하여 로그인
'
   
    * get_account(int n)

    👉 [유저가 로그인할 때 실행되는 함수] 
        txt 파일에 저장되어있는 해당 유저의 잔고를 불러온다. 
'
   
    * save_account(int u,int n)

    👉 [ 유저가 로그아웃할 때 실행되는 함수] 
        현재 로그인 되어있는 user의 account 정보들을 txt파일에 업로드한다.

![image](https://github.com/Gogumalang/OSSL_Big_Project/assets/74346735/46152e8b-cd45-4c96-bc8f-79ffb8b809f5)

➡️유저가 로그아웃할 때 account.txt파일에 해당 유저의 account를 업데이트한다.
