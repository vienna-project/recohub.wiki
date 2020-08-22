하나의 웹 서비스를 이용할 때, 크게 3가지의 프로그램이 필요합니다. Web Server, Web Application, 그리고 Middleware인 CGI 프로그램입니다. Web Server로 가장 많이 쓰이는 Apache와 Nginx는 "고객의 요청(request)에 따른 응답(response)를 제공하는 프로그램"입니다. 이 때, 응답은 HTML, CSS, JS와 같은 static file로 구성되어 있습니다. 고객이 우리의 웹사이트를 방문했다 했을 때, 랜딩 페이지를 보여주는 것이 바로 Web Server의 역할입니다.

초기에 단순했던 Web에서는 정적인 파일을 제공하는 것만으로도 충분하였습니다. 하지만 점차 Web이 복잡해지고, 고객의 요청에 따라 동적인 반응을 해야했습니다. 예를 들어 고객에 따라 아이템을 추천해준다던지, 고객이 아이템을 구매하는 등의 부가적인 기능은 서버에서 동적으로 처리해야 합니다. 어떻게 처리할지에 대한 로직은 보통 Java, Python, Go, PHP 등 다양한 범용 프로그래밍 언어를 이용해 구현할 수 있습니다. 이렇게 web에서 동적인 처리를 할 수 있도록 작성한 프로그램을 Web Application이라 부릅니다.

Web Server는 client의 요청에 따라, 정적인 파일을 보낼 때는 직접 수행하고, 동적으로 처리할 때에는 Web Application에게 위임합니다. 이 때, Web Server가 어떤 식으로 Web Application에게 요청을 보낼 수 있을까요? 이러한 과정을 수행하기 위해 필요한 것이 바로 Gunicorn, wCGI와 같은 MiddleWare입니다. 이 middleware들은 web server의 요청에 따라, Web application을 실행시키고 그 결과를 전달하는 역할을 수행합니다. 동적 처리를 전담하는 Web Server가 바로 Gunicorn과 같은 미들웨어입니다. 

그렇기 때문에, Static File에 대한 처리가 필요 없는 API Server들은 middleware와 Web Application 으로만 이루어져있고, Static File에 대한 처리가 필요한 경우에는 Web Server + MiddleWare + Web Application 같은 방식으로 구성하게 됩니다.



![](https://miro.medium.com/proxy/1*nFxyDwJ2DEH1G5PMKPMj1g.png)

