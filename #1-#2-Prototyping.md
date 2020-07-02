# 배민 사용자 추천 서비스 프로토타이핑
[사용자 맞춤형 추천 서비스가 없어요 #1](https://github.com/Loloara/woowaForIssueTrackingPractice/issues/1), 
[메인화면 검색바 위치 #2](https://github.com/Loloara/woowaForIssueTrackingPractice/issues/2)
## 비지니스 로직
1. 자주 사용하는 종류의 인기 식당 추천
- 최근 주문내역 10건에서 종류를 카운트해서 유저의 선호 종류 식당을 설정
- 메인 화면에 카드형식으로 출력
- 리스트는 이미 구현되어 있다.
 
2. 해당 시간대와 해당 장소에서 자주 먹는 식당 추천
- 선호 식당을 설정할 때, 시간대도 고려
 
3. 자주 먹는 식당과 같은 종류의 새로 생긴 식당 추천
- 리스트에 새로 생긴 식당이 있으면 1개 limit으로 추가
 
## 부가 기능
1. 사용자마다 자주먹는 음식의 종류에 맞게 타이틀을 달기
- 선호 종류 식당 설정 후, 거기에 해당하는 타이틀을 유저에게 부여한다 (한식러버, 뉴요커)

## UI
![](https://github.com/Loloara/woowaForIssueTrackingPractice/blob/master/KakaoTalk_Photo_2020-07-02-11-08-57.jpeg?raw=true)
![](https://lh4.googleusercontent.com/LLEqT7UaFS_s3l25frMntrDXNmiGfot5KsJcprYNaviHCskwIHYiN5Eu6R-gi0p49sJ9QDWbsCCiTBVTykmj=w2490-h1928-rw)
