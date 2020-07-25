### Retrofit은 무엇인가? 

Retrofit의 '사전적인 뜻은 (기계속 원래 없던 부품을) 새로 장착하거나 제공' 한다는 뜻을 가지고 있다.   
왜 이런 단어를 채택했는지에 대한 고민 결과 안드로이드 앱 자체에서 가지고 있는 데이터가 아닌 서버와 통신을 통해 생긴 데이터를 안드로이드 앱에 제공한다는 의미에서 채택 된거라고 생각한다.   
   
Retrofit의 역할은 client / server 패턴에서 client가 server와 HTTP 통신을 가능하게 해준다.   
(이 과정에서 서버로 부터 받은 데이터를 앱에서 출력해 사용자가 볼 수 있게 해주는 라이브러리이다.)   


***


### Retrofit 등장배경   
      
1. 초기 안드로이드 통신 방식은 Http Client 방식   
2. FrontEnd와 BackEnd로 분리되기 시작하면서 새로운 패러다임이 필요했고, Json 형태로 데이터를 제공하는 API가 등장   
3. 그 결과 Http Client 방식을 가지고 API를 사용할 때 유지, 보수가 힘듬   
4. HttpUrlConnection 등장   
5. HttpUrlConnection을 이용해 server와 통신할 때, 그 이외에 Connection 연결, input/output stream을 직접 생성 및 할당 작업을 반복해야하는 번거로움이 존재하면서 통신을 위해서는 너무 많은 노력이 필요하다는 문제를 인식   
6. 이러한 문제를 해결하고 도움을 주기 위해 나온 라이브러리가 OkHttp 방식이 등장   
7. OkHttp는 Asynctask와 함께 사용해야 했기 때문에 비교적 속도 저하라는 이슈를 가지고 있었고, 그 외에도 문제 발생   
8. 이런 문제를 해결하기 위해 자체적으로 비동기 처리를 할 수 있는 Retrofit이 등장하게 되었다.(여기서 알아둬야 할 것은 OkHttp 방식을 베이스로 Retrofit이 생긴 것)   

***
   
### Retrofit은 어떻게 사용하는가?   

1. API Response 값을 보고 domain 생성   
2. HTTP API를 인터페이스 형태로 생성   
  * GET / POST / PUT / DELETE 어노테이션 사용   
  * 위의 메소드 뒤에 BaseUrl 이외의 주소를 작성    
  * Call<User> getUser / Call<List<User> getUsers 와 같이 자료형에 맞게 작성   
3. Retrofit 클래스로 위에서 만든 인터페이스를 구현하여 생성   
  * 생성시 싱글톤 패턴으로 생성   
  * ( Interface ) -> RetrofitService   
  * ( Retrofit Class ) -> RetrofitClient    
  * RetrofitService service = RetrofitClient.create(RetrofitService.class)
   
4. 생성된 Retrofit 객체를 이용해 동기, 비동기 통신을 시작   
  * Call<User> / Call<LIst<User>> tmp = service.getUser / service.getUsers();

***
   
### GIT 주소 참조   
서비스 계층을 사용해서 약간 다를 수 있습니다.   
https://github.com/leewoongi/How-to-Use-Retrofit