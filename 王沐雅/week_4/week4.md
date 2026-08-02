学习笔记/记录

Maven相关

 Maven概述：理解了Maven的项目构建与依赖管理功能，完成本地安装与环境变量配置。
 IDEA集成Maven：
   配置了Maven的settings.xml及本地仓库路径。
   成功创建了第一个Maven项目（quickstart骨架）。
   掌握了导入已有Maven项目的操作流程（通过pom.xml导入）。
 依赖管理：
   学习了依赖配置（groupId/artifactId/version）及依赖传递机制（compile/test/runtime等范围的作用）。
   了解了Maven生命周期（clean、default、site）及各阶段关键插件。

Web入门基础

 SpringBootWeb快速入门：使用Spring Initializer创建了简单的RESTful接口，体验了“启动即用”的便捷性。
 HTTP协议：
   理解了HTTP请求/响应报文结构（请求行/头/体，状态行/头/体）。
   学习了常见请求方法（GET/POST）和状态码（200/404/500等）含义。
   通过抓包工具观察了实际请求响应交互过程。
 Tomcat服务器：
   下载并配置了Tomcat，手动部署了war包并启动访问。
   明白了SpringBoot内嵌Tomcat的原理（无需外部部署）。



遇到的难题及解决方法

问题：使用SpringBoot启动后，访问端口被占用（Address already in use）。
    解决方法：在application.properties中通过server.port=8081修改端口，或使用netstat -ano找到占用进程并结束。



刷题记录

（本周暂无刷题，后续开始后会补充）
