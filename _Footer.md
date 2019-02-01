<div id="wiki-wrapper" class="page">
  

  <div class="d-flex flex-column flex-md-row gh-header">
    <h1 class="flex-auto min-width-0 mb-2 mb-md-0 mr-0 mr-md-2 gh-header-title instapaper_title">如何部署My Site</h1>

      <div class="mt-0 mt-lg-1 flex-shrink-0 gh-header-actions">
        <a href="#wiki-pages-box" class="d-md-none ">Jump to bottom</a>

      </div>
  </div>

    <div class="mt-2 mt-md-1 pb-3 gh-header-meta">
      WinterChenS.github.io edited this page <relative-time datetime="2018-05-03T12:13:29Z" title="2018年5月3日 GMT+8 下午8:13">on 3 May 2018</relative-time>
      ·
      <a href="/WinterChenS/my-site/wiki/%E5%A6%82%E4%BD%95%E9%83%A8%E7%BD%B2My-Site/_history" class="muted-link">
        1 revision
      </a>
    </div>

  <div id="wiki-content" class="d-flex flex-column flex-md-row">
    <div id="wiki-body" class="mt-4 flex-auto min-width-0 gollum-markdown-content instapaper_body">
        <div class="markdown-body">
          <h1>
<a id="user-content-如果部署my-site" class="anchor" href="#%E5%A6%82%E6%9E%9C%E9%83%A8%E7%BD%B2my-site" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>如果部署My Site</h1>
<p>部署的方式分为两种：</p>
<ul>
<li>docker容器部署；</li>
<li>普通jar包部署；</li>
</ul>
<h1>
<a id="user-content-下载项目" class="anchor" href="#%E4%B8%8B%E8%BD%BD%E9%A1%B9%E7%9B%AE" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>下载项目</h1>
<pre><code>git clone https://github.com/WinterChenS/my-site.git

</code></pre>
<p>目录结构：</p>
<pre><code>my-site
    ├── file
         ├── lu_tale.sql
    ├── src
         ├── docker
         ├── main/java
         └── main/resources
    └── pom.xml
        
</code></pre>
<h1>
<a id="user-content-部署方式" class="anchor" href="#%E9%83%A8%E7%BD%B2%E6%96%B9%E5%BC%8F" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>部署方式</h1>
<p>有docker启动和jar包启动两种方式，默认为jar包启动。
确认基础环境搭建完成之后，即可进行部署，详见<a href="http://www.ityouknow.com/springboot/2018/03/19/spring-boot-docker.html" rel="nofollow">基础环境</a></p>
<h1>
<a id="user-content-更改需要的配置" class="anchor" href="#%E6%9B%B4%E6%94%B9%E9%9C%80%E8%A6%81%E7%9A%84%E9%85%8D%E7%BD%AE" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>更改需要的配置</h1>
<ul>
<li>修改配置文件中的mysql地址和端口，本网站的文章使用的是markdown，如果需要使用图片直接上传，需要七牛云对象存储的配置.</li>
</ul>
<h3>
<a id="user-content-七牛云对象存储" class="anchor" href="#%E4%B8%83%E7%89%9B%E4%BA%91%E5%AF%B9%E8%B1%A1%E5%AD%98%E5%82%A8" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>七牛云对象存储</h3>
<p>由于本网站很多功能都与markdown息息相关，blog和摄影作品的上传都是用了七牛云对象存储服务，如果需要使用图片上传服务的话，需要进行服务的配置,该配置在<code>QiniuCloudService.java</code>中：
没有使用的同学可以参照官方文档：<a href="https://developer.qiniu.com/kodo/sdk/1239/java" rel="nofollow">官方文档</a></p>
<ul>
<li>ACCESS_KEY：存取键</li>
<li>SECRET_KEY：秘钥</li>
<li>BUCKET：仓库名</li>
<li>QINIU_UPLOAD_SITE：外网访问地址
<img src="https://camo.githubusercontent.com/2226ee0c0cf49f4163608ddd4ed13f8eefe9e034/687474703a2f2f6f7a6c7077346a61392e626b742e636c6f7564646e2e636f6d2f75706c6f61642f323031382f30352f6f6a6461743234343667687564716173667163363361666f35672e706e67" alt="" data-canonical-src="http://ozlpw4ja9.bkt.clouddn.com/upload/2018/05/ojdat2446ghudqasfqc63afo5g.png">
</li>
</ul>
<p>当然，也可以不使用七牛云，可以自己上传之后再贴进来，不过这样比较麻烦就是了！</p>
<h3>
<a id="user-content-jar包启动my-site" class="anchor" href="#jar%E5%8C%85%E5%90%AF%E5%8A%A8my-site" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>jar包启动My Site</h3>
<ul>
<li>导入数据库文件：file/lu_tale.sql</li>
<li>使用maven进行打包</li>
</ul>
<pre><code>mvn clean package
</code></pre>
<p>在target包下找到生成的jar包：</p>
<pre><code>## 开发环境 dev
nohup java -jar my-site-1.0.0.RELEASE.jar --spring.profiles.active=dev

</code></pre>
<pre><code>## 生产环境 prod
nohup java -jar my-site-1.0.0.RELEASE.jar --spring.profiles.active= prod
</code></pre>
<h3>
<a id="user-content-docker-部署启动" class="anchor" href="#docker-%E9%83%A8%E7%BD%B2%E5%90%AF%E5%8A%A8" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>docker 部署启动</h3>
<p>将项目 <code>my-site</code> 拷贝服务器中，进入项目路径下进行打包测试.</p>
<pre><code>#打包
mvn package
#启动
java -jar target/my-site-1.0.0.RELEASE.jar
</code></pre>
<p>看到 Spring Boot 的启动日志后表明环境配置没有问题，接下来我们使用 DockerFile 构建镜像。</p>
<pre><code>mvn package docker:build
</code></pre>
<p>第一次构建可能有点慢，当看到以下内容的时候表明构建成功：</p>
<pre><code>[INFO] Building image springboot/my-site
Step 1/4 : FROM openjdk:8-jdk-alpine
 ---&gt; 224765a6bdbe
Step 2/4 : VOLUME /tmp
 ---&gt; Using cache
 ---&gt; bef8b6ae93aa
Step 3/4 : ADD my-site-1.0.0.RELEASE.jar app.jar
 ---&gt; fe7f4dff781d
Step 4/4 : ENTRYPOINT java -Djava.security.egd=file:/dev/./urandom -jar /app.jar
 ---&gt; Running in 7def475e609d
 ---&gt; 66653a573692
Removing intermediate container 7def475e609d
ProgressMessage{id=null, status=null, stream=null, error=null, progress=null, progressDetail=null}
Successfully built 66653a573692
Successfully tagged springboot/my-site:latest
[INFO] Built springboot/my-site
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 25.119 s
[INFO] Finished at: 2018-05-03T19:16:05+08:00
[INFO] Final Memory: 48M/578M
[INFO] ------------------------------------------------------------------------
</code></pre>
<p>然后我们使用<code>docker images</code>命令查看镜像：</p>
<pre><code>hendonghuadeMacBook-Pro% docker images
REPOSITORY           TAG                 IMAGE ID            CREATED             SIZE
springboot/my-site   latest              66653a573692        47 seconds ago      142MB
&lt;none&gt;               &lt;none&gt;              1bec22fbcef1        6 days ago          133MB
openjdk              8-jdk-alpine        224765a6bdbe        3 months ago        102MB

</code></pre>
<p><code>springboot/my-site </code>就是我们构件好的镜像，下一步就是运行该镜像</p>
<pre><code>docker run -p 8080:8080 -t springboot/my-site
</code></pre>
<p>启动完成之后我们使用<code>docker ps</code>查看正在运行的镜像：</p>
<pre><code>chendonghuadeMacBook-Pro% docker ps
CONTAINER ID        IMAGE                COMMAND                  CREATED             STATUS              PORTS                    NAMES
0617b1dc12f1        springboot/my-site   "java -Djava.secur..."   46 seconds ago      Up 44 seconds       0.0.0.0:8080-&gt;1111/tcp   festive_pike
</code></pre>
<p>启动成功之后访问：
<a href="http://localhost:8080" rel="nofollow">http://localhost:8080</a> 访问首页
<a href="http://localhost:8080/admin" rel="nofollow">http://localhost:8080/admin</a> 访问后台
默认账密：admin 123456</p>

        </div>

    </div>

    <div id="wiki-rightbar" class="mt-4 ml-md-6 flex-shrink-0 width-full wiki-rightbar">
      <div id="wiki-pages-box" class="mb-4 wiki-pages-box js-wiki-pages-box" role="navigation">
        
<div class="Box Box--condensed box-shadow">
  <div class="Box-header js-wiki-toggle-collapse" style="cursor: pointer">
    <h3 class="Box-title">
      <svg class="octicon octicon-triangle-down js-wiki-sidebar-toggle-display" viewBox="0 0 12 16" version="1.1" width="12" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M0 5l6 6 6-6H0z"></path></svg>
      <svg class="octicon octicon-triangle-right js-wiki-sidebar-toggle-display d-none" viewBox="0 0 6 16" version="1.1" width="6" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M0 14l6-6-6-6v12z"></path></svg>
      Pages <span class="Counter Counter--gray">2</span>
    </h3>
  </div>
  <div class=" js-wiki-sidebar-toggle-display">
    <div class="filter-bar">
      <input type="text" id="wiki-pages-filter" class="form-control input-sm input-block js-filterable-field" placeholder="Find a Page…" aria-label="Find a Page…">
    </div>

    <ul class="m-0 p-0 list-style-none" data-filterable-for="wiki-pages-filter" data-filterable-type="substring">
        <li class="Box-row">
          <strong><a class="d-block" href="/WinterChenS/my-site/wiki">Home</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/WinterChenS/my-site/wiki/%E5%A6%82%E4%BD%95%E9%83%A8%E7%BD%B2My-Site">如何部署My Site</a></strong>
        </li>
    </ul>
  </div>
</div>

      </div>


      <h5 class="mt-0 mb-2">Clone this wiki locally</h5>
      <div class="width-full input-group">
        <input id="wiki-clone-url" type="text" data-autoselect="" class="form-control input-sm text-small text-gray input-monospace" aria-label="Clone URL for this wiki" value="https://github.com/WinterChenS/my-site.wiki.git" readonly="readonly">
        <span class="input-group-button">
          <clipboard-copy for="wiki-clone-url" aria-label="Copy to clipboard" class="btn btn-sm zeroclipboard-button" tabindex="0" role="button">
            <svg class="octicon octicon-clippy" viewBox="0 0 14 16" version="1.1" width="14" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M2 13h4v1H2v-1zm5-6H2v1h5V7zm2 3V8l-3 3 3 3v-2h5v-2H9zM4.5 9H2v1h2.5V9zM2 12h2.5v-1H2v1zm9 1h1v2c-.02.28-.11.52-.3.7-.19.18-.42.28-.7.3H1c-.55 0-1-.45-1-1V4c0-.55.45-1 1-1h3c0-1.11.89-2 2-2 1.11 0 2 .89 2 2h3c.55 0 1 .45 1 1v5h-1V6H1v9h10v-2zM2 5h8c0-.55-.45-1-1-1H8c-.55 0-1-.45-1-1s-.45-1-1-1-1 .45-1 1-.45 1-1 1H3c-.55 0-1 .45-1 1z"></path></svg>
          </clipboard-copy>
        </span>
      </div>
    </div>
  </div>


  </div>