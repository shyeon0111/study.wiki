문제 : 특정 도메인 접근시 사파리 및 ios 단말에서 페이지가 안열리는 문제.  
증상 : NSPOSIXErrorDomain:100 에러 노출 하며 웹페이지가 안열림  
참고 : [https://serverfault.com/questions/937253/https-doesnt-work-with-safari](https://serverfault.com/questions/937253/https-doesnt-work-with-safari)
  
웹페이지 구현 중 이상하게 ios 에서만 안열리는 증상이 발생함..  
서버구성은 apache와 tomcat이 modjk 로 연결되어 있고 아무리 로그를 봐도 정상적으로 잘 들어오긴한다.. 검색끝에..   
  
아파치 설정중 http/2 쪽이 on 되어 있는데 프로토콜 오류로 인해서 페이지가 정상적으로 작동이 안된거 같아서...  
찾다찾다  위에 참고 사이트 정보를 확인하고 http/2 와 모듈 불로 오는 부분을 전부 삭제 하니 정상 작동됨..
