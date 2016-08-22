tomcat-servlet
学习下 Tomcat  servlet。

目标是，能起一个tomcat服务，提供2个接口，接收请求的访问。然后根据请求的一些url参数、header参数、做一些业务逻辑处理（比如 请求header内的某个参数，与tomcat本地的数据做对比校验）保存下校验结果，返回 response给请求调用方。

自己写个简单的demo，了解下tomcat内部的请求处理流程。

未实现      
           1.与tomcat本地的数据做对比校验
           2.保存下校验结果       