## web.xml
JacobApplication を継承したクラスをフィルタで指定する。
```xml
<filter>
     <filter-name>JacobFilter</filter-name>
     <filter-class>org.jacob.JacobFilter</filter-class>
     <init-param>
         <param-name>applicationClassName</param-name>
         <param-value>jp.sample.SampleApplication</param-value>
     </init-param>
 </filter>
 <filter-mapping>
    <filter-name>JacobFilter</filter-name>
    <url-pattern>/*</url-pattern>
 </filter-mapping>
```
## URIによる応答レスポンス実装の振り分け
JacobApplication を継承したクラスの　init() メソッドで定義する
(　Webアプリ、コンテキスト名＝'sample' の例)
```java
public class SampleApplication extends JacobApplication {
       @Override
       public JsonResponder init(){
          RequestTranslater translater = getRequestTranslater();

          // class SalesResponder implements JsonResponder を呼び出す設定
          translater.add("/sample/json/sales", SalesResponder.class);

          // class ContactResponder implements JsonResponder を呼び出す設定
          translater.add("/sample/json/contact", ContactResponder.class);

          return translater;
       }
```
**目的の処理は、この振り分けで実行される JsonResponderを実装するクラスで処理を記述する**
## JsonResponderの実装
JSONをHTTP応答結果として返すように、interface 定義として JsonResponder が存在する。
```java
public interface JsonResponder{
   public String answer(HttpServletRequest request);
   public default int getStatus(){
      return 200;
   }
}
```
### HttpServletRequest  から要求パラメータの読込み
RequestWrapper が用意されている
```java
public class SampleResponder implements JsonResponder{
   @Override
   public String answer(HttpServletRequest request){
      RequestWrapper requestWrapper = RequestWrapper.get(request);
      String p1 = requestWrapper.getParameterValue("param1");
      String[] p2 = requestWrapper.getParameterValues("param2");
      //
      return "{ 'status': 0 }";
   }
}
```
数値パラメータを受信するための **getParameterValueInt 、getParameterValueLong** も用意されいる


**ServletContext の取得**

JsonResponder 以下のクラス内で、サーブレットコンテキストを参照したい場合がある。
以下のように、@Inject で Google guice によりインスタンスが注入されるようになっており
この為の Module を書く必要はない。
```java
@Inject private ServletContext servletContext;
```
**リクエストBODYの取得**

HttpServletRequest から InputStreamを取得して読み込む例。
```java
public class SampleResponder implements JsonResponder{
   @Override
   public String answer(HttpServletRequest request){
      String body = getRequestBody(request);
      //
      return "{ 'status': 0 }";
   }
   private String getRequestBody(HttpServletRequest request){
       String rtn = null;
       try(Scanner s = new Scanner(request.getInputStream(), "UTF-8").useDelimiter("\\A")){
           StringBuilder sb = new StringBuilder();
           while(s.hasNext()){
              sb.append(s.next());
           }
           rtn = sb.toString();
        }catch(Exception ex){
           logger.warn(ex.getMessage(), ex);
        }
        return rtn;
   }
}
```


#### テキスト以外を返したい時、
JSONを返す目的で構成されたＷｅｂアプリケーションではあるけれど、バイナリデータを返すために
HttpServletResponse をJsonResponder 以下のクラス内で取得できるようになっているのでこれを利用することが可能なっている。
```java
@Response  private  HttpServletResponse  response;

response.setContentType("application/octet-stream");
```
