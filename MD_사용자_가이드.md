<br/>
<br/>

<p align="center"><img src="https://user-images.githubusercontent.com/98035984/168480151-865e36e0-4aa8-4e0b-99da-12cf4221ca64.png" height="300px" width="300px"></p>

<br/>

<br/>

## 💡 오늘의 추천 메뉴 함수 [Product todayMenu (Product *rp)] 💡

<img width="425" alt="스크린샷 2022-05-12 오후 7 23 18" src="https://user-images.githubusercontent.com/98035984/168049829-613022ef-c08a-4cce-afbb-bc2e8e795ee9.png">

 - 랜덤으로 오늘의 메뉴를 추천해주는 함수
 - 망설이지 말고 간편하게 사용하세요 ;)

<br/>

## 🍩 제품을 추가하는 함수 [int ceateProduct(Product *p)] 🍩

<img width="349" alt="스크린샷 2022-05-12 오후 7 11 22" src="https://user-images.githubusercontent.com/98035984/168047637-86837f18-51ae-4898-b6cb-e97313c80276.png">

 - 메뉴 추가 함수 
 - 바쁜 주문시간에 간편한 번호 입력으로 주문리스트를 제작하세요 
 - 번호 입력하여 음료/디저트 구분 
 - 메뉴 이름과 설탕 추가여부, 가격 입력

<br/>

## 💰 주문리스트 출력함수 [void readProduct(Product *p)] 💰

<img width="503" alt="스크린샷 2022-05-12 오후 7 11 35" src="https://user-images.githubusercontent.com/98035984/168047665-24600cf1-ec99-4ed5-bcef-4d832490a048.png">

 - 메뉴 출력함수
 - 사용자가 입력한 주문내역을 읽어오는 함수

<br/>

## 💰 제품을 수정하는 함수 [int updateProduct(Product *p)] 💰

<img width="453" alt="스크린샷 2022-05-12 오후 7 11 48" src="https://user-images.githubusercontent.com/98035984/168047703-076fb697-03d6-4d86-9a8c-6c806f7c8e93.png">

 - 주문내역 수정 할수 있는 함수 입니다! 
 - 음료/디저트 구분/이름/시럽추가 여부/가격 수정을 통해 주문내역이 수정 가능합니다

<img width="312" alt="스크린샷 2022-05-16 오전 11 05 25" src="https://user-images.githubusercontent.com/98035984/168507915-0822f83b-e6b6-4613-8cda-23dc08a8edbc.png">

 - 주문 수정 결과

<br/>

## 💰 제품을 삭제하는 함수 [int deleteProduct(Product *p)]💰

<img width="371" alt="스크린샷 2022-05-12 오후 7 31 16" src="https://user-images.githubusercontent.com/98035984/168051295-980d7dc1-01f9-426a-a3ca-6e10b748c2de.png">

<img width="422" alt="스크린샷 2022-05-12 오후 7 31 30" src="https://user-images.githubusercontent.com/98035984/168051342-0b1fa234-3273-4dc3-87f6-41a36b5cd8d0.png">

 - 주문내역을 삭제 할 수 있는 함수 입니다.

<br/>

# 🥑 상품 검색 함수 🥑

## 🔎 주문 메뉴 이름으로 검색하는 함수 [void searchProductName(Product *p, int count)] 🔎

<img width="516" alt="스크린샷 2022-05-12 오후 7 24 25" src="https://user-images.githubusercontent.com/98035984/168050041-730d3864-5eda-405c-a0ef-894f85cc65cf.png">
 
 - 상품의 이름 검색

<img width="324" alt="스크린샷 2022-05-12 오후 7 26 38" src="https://user-images.githubusercontent.com/98035984/168050445-175c4d34-5709-4042-a528-2480c5448abf.png">

 - 만약에 검색한 상품이 없을 경우 데이터 없음 메시지 출력

<br/>

## 🔎 가격으로 이름 검색하는 함수 [void searchProductPrice(Product *p, int count)] 🔎

<img width="418" alt="스크린샷 2022-05-12 오후 7 25 54" src="https://user-images.githubusercontent.com/98035984/168050290-5ebd71ae-0652-49ee-8579-2f7bb93e4ad2.png">

 - 상품 가격 검색 기능

<img width="324" alt="스크린샷 2022-05-12 오후 7 26 38" src="https://user-images.githubusercontent.com/98035984/168050445-175c4d34-5709-4042-a528-2480c5448abf.png">

 - 만약에 검색한 상품이 없을 경우 데이터 없음 메시지 출력

<br/>

## 🔎 시럽추가 리스트 출력 함수 [void searchProductSugar(Product *p, int count)] 🔎
<img width="366" alt="스크린샷 2022-05-12 오후 7 27 10" src="https://user-images.githubusercontent.com/98035984/168050547-fa534aaf-5e14-484a-b7d9-6fec9c4fb240.png">

 - 시럽 추가 또는 추가하지 않은 메뉴들을 출력하는 함수 

<img width="324" alt="스크린샷 2022-05-12 오후 7 26 38" src="https://user-images.githubusercontent.com/98035984/168050445-175c4d34-5709-4042-a528-2480c5448abf.png">

 - 만약에 검색한 상품이 없을 경우 데이터 없음 메시지 출력

<br/>

## 🔎 이전의 주문내역 저장 함수 [save & load] 🔎

<img width="373" alt="스크린샷 2022-05-14 오후 2 57 06" src="https://user-images.githubusercontent.com/98035984/168412881-bfd57730-ec00-4e7d-8633-32a7ce1d6131.png">

 - 메뉴를 입력하고 5번을 누를 경우 이전의 주문내역이 저장됨

<img width="535" alt="스크린샷 2022-05-14 오후 2 57 33" src="https://user-images.githubusercontent.com/98035984/168412895-46b57d25-e58a-4cf2-aa01-9385f1529319.png">

 - 프로그램 재시작시 저장되어있는 파일을 불러온다.