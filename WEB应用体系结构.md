# **容器概念**

_why?_

    容器可以满足上千客户的访问,servelt没有main 所以受控于另一个java应用，这个应用称为Container.

_function？_ 

     1. ### 通讯支持通过容器的提供的方法，你能轻松的让servelt与Web服务器对话，你不用自己创建\ServerSocket,监听某个端口，创建流，容器自己会与web服务器之间的协议。
     2，### 生命周期的管理，容器控制者servlet的生死，他会负责类加载，实例化，初始化servlet，调用service方法，以及servlet实例化被垃圾回收 
     3，###  容器会自动为每个servlet创建一个新的线程，针对客户端的请求，如果servlet已经完成相应的http服务，这个线程就会死去，但你还要考虑线程安全的问题。
     4，###   利用容器，可以使用xml配置描述文件的安全性，你不必将硬编码写到servelt中，你不必修改java就可以管理和修改安全配置。 

   **容器如何处理请求** 
 
        1，用户点击一个链接，只指向一个servlet（通过映射）而不是一个静态页面------->>容器看出这个请求要的是一个servlet所以创建两个对象HttpServletResponse,HttpServletResponse-------->>容器根据请求的url找到正确的servlet，并未这个请求创建一个线程，并把请求和响应传给这个servlet-------->>容器调用 servlet的service（）方法，service()则调用dopost(),doget()方法-------->>线程结束。

# **servlet**   > servlet的存在就是客户端的存在
    1,使用HttpServletResponse接口 用来获得html表单的参数，获取http请求首部信息，或者获取cookie
    2,使用HttpServletResponse接口 设置http响应首部，内容类型（html/text,application/pdf/jar/zar/）,获得一个文本流，一个二进制流重定向，或者像响应增加cookie.
    3,service生命周期  1，servlet类加载  2，servlet实例化 3,调用init()方法 4，调用service(),5 调用destory()
    4,  ServletConfig,                                     ServletContext区别
        * 每个Servlet都有一个ServletConfig对象 。            1. 每个WebYing应用都有一个ServletContext。
        *用于向servlet传递部署时信息，而你不想把这个           2，用于访问web应用参数。
          信息硬编码到servlet中。                            3，相当于应用的一个公告栏，可以在这里放些信息。
        *用于访问servletContext。。                          4，用于得到服务器信息，包括容器的版本以及所支持的api版本。
        *参数都在部署描述文件中配置。






                                                                                                                                                                                                                                                                                                                                               