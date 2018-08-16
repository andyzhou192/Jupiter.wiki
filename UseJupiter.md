<div id="wiki-content" class="d-flex flex-column flex-md-row">
    <div id="wiki-body" class="mt-4 flex-auto min-width-0 gollum-markdown-content instapaper_body">
        <div class="markdown-body">
          <h3>
<a id="user-content-快速入门" class="anchor" href="#%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>快速入门</h3>
<h4>
<a id="user-content-工程依赖" class="anchor" href="#%E5%B7%A5%E7%A8%8B%E4%BE%9D%E8%B5%96" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>工程依赖:</h4>
<ul>
<li>JDK1.7或更高版本</li>
<li>依赖管理工具: Maven3.x版本</li>
</ul>
<p><a href="http://search.maven.org/#search%7Cga%7C1%7Corg.jupiter-rpc" rel="nofollow">最新版本</a></p>
<h4>
<a id="user-content-maven依赖" class="anchor" href="#maven%E4%BE%9D%E8%B5%96" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Maven依赖:</h4>
<div class="highlight highlight-text-xml"><pre>&lt;<span class="pl-ent">dependency</span>&gt;
   &lt;<span class="pl-ent">groupId</span>&gt;org.jupiter-rpc&lt;/<span class="pl-ent">groupId</span>&gt;
   &lt;<span class="pl-ent">artifactId</span>&gt;jupiter-rpc&lt;/<span class="pl-ent">artifactId</span>&gt;
   &lt;<span class="pl-ent">version</span>&gt;${jupiter.version}&lt;/<span class="pl-ent">version</span>&gt;
&lt;/<span class="pl-ent">dependency</span>&gt;
<span class="pl-c"><span class="pl-c">&lt;!--</span> 传输层 <span class="pl-c">--&gt;</span></span>
&lt;<span class="pl-ent">dependency</span>&gt;
   &lt;<span class="pl-ent">groupId</span>&gt;org.jupiter-rpc&lt;/<span class="pl-ent">groupId</span>&gt;
   &lt;<span class="pl-ent">artifactId</span>&gt;jupiter-transport-netty&lt;/<span class="pl-ent">artifactId</span>&gt;
   &lt;<span class="pl-ent">version</span>&gt;${jupiter.version}&lt;/<span class="pl-ent">version</span>&gt;
&lt;/<span class="pl-ent">dependency</span>&gt;
<span class="pl-c"><span class="pl-c">&lt;!--</span> 序列化/反序列化, 可选择只其中依赖一种或者同时依赖多种 <span class="pl-c">--&gt;</span></span>
&lt;<span class="pl-ent">dependency</span>&gt;
   &lt;<span class="pl-ent">groupId</span>&gt;org.jupiter-rpc&lt;/<span class="pl-ent">groupId</span>&gt;
   &lt;<span class="pl-ent">artifactId</span>&gt;jupiter-serialization-hessian&lt;/<span class="pl-ent">artifactId</span>&gt;
   &lt;<span class="pl-ent">version</span>&gt;${jupiter.version}&lt;/<span class="pl-ent">version</span>&gt;
&lt;/<span class="pl-ent">dependency</span>&gt;
&lt;<span class="pl-ent">dependency</span>&gt;
   &lt;<span class="pl-ent">groupId</span>&gt;org.jupiter-rpc&lt;/<span class="pl-ent">groupId</span>&gt;
   &lt;<span class="pl-ent">artifactId</span>&gt;jupiter-serialization-java&lt;/<span class="pl-ent">artifactId</span>&gt;
   &lt;<span class="pl-ent">version</span>&gt;${jupiter.version}&lt;/<span class="pl-ent">version</span>&gt;
&lt;/<span class="pl-ent">dependency</span>&gt;
&lt;<span class="pl-ent">dependency</span>&gt;
   &lt;<span class="pl-ent">groupId</span>&gt;org.jupiter-rpc&lt;/<span class="pl-ent">groupId</span>&gt;
   &lt;<span class="pl-ent">artifactId</span>&gt;jupiter-serialization-kryo&lt;/<span class="pl-ent">artifactId</span>&gt;
   &lt;<span class="pl-ent">version</span>&gt;${jupiter.version}&lt;/<span class="pl-ent">version</span>&gt;
&lt;/<span class="pl-ent">dependency</span>&gt;
&lt;<span class="pl-ent">dependency</span>&gt;
   &lt;<span class="pl-ent">groupId</span>&gt;org.jupiter-rpc&lt;/<span class="pl-ent">groupId</span>&gt;
   &lt;<span class="pl-ent">artifactId</span>&gt;jupiter-serialization-protostuff&lt;/<span class="pl-ent">artifactId</span>&gt;
   &lt;<span class="pl-ent">version</span>&gt;${jupiter.version}&lt;/<span class="pl-ent">version</span>&gt;
&lt;/<span class="pl-ent">dependency</span>&gt;
<span class="pl-c"><span class="pl-c">&lt;!--</span> 注册中心, jupiter-registry-zookeeper/jupiter-registry-default二选一 <span class="pl-c">--&gt;</span></span>
&lt;<span class="pl-ent">dependency</span>&gt;
   &lt;<span class="pl-ent">groupId</span>&gt;org.jupiter-rpc&lt;/<span class="pl-ent">groupId</span>&gt;
   &lt;<span class="pl-ent">artifactId</span>&gt;jupiter-registry-default&lt;/<span class="pl-ent">artifactId</span>&gt;
   &lt;<span class="pl-ent">version</span>&gt;${jupiter.version}&lt;/<span class="pl-ent">version</span>&gt;
&lt;/<span class="pl-ent">dependency</span>&gt;
<span class="pl-c"><span class="pl-c">&lt;!--</span> 集成Spring支持, 如不集成Spring可不依赖 <span class="pl-c">--&gt;</span></span>
&lt;<span class="pl-ent">dependency</span>&gt;
   &lt;<span class="pl-ent">groupId</span>&gt;org.jupiter-rpc&lt;/<span class="pl-ent">groupId</span>&gt;
   &lt;<span class="pl-ent">artifactId</span>&gt;jupiter-spring-support&lt;/<span class="pl-ent">artifactId</span>&gt;
   &lt;<span class="pl-ent">version</span>&gt;${jupiter.version}&lt;/<span class="pl-ent">version</span>&gt;
&lt;/<span class="pl-ent">dependency</span>&gt;
&lt;<span class="pl-ent">dependency</span>&gt;
   &lt;<span class="pl-ent">groupId</span>&gt;org.springframework&lt;/<span class="pl-ent">groupId</span>&gt;
   &lt;<span class="pl-ent">artifactId</span>&gt;spring-context&lt;/<span class="pl-ent">artifactId</span>&gt;
   &lt;<span class="pl-ent">version</span>&gt;4.3.0.RELEASE&lt;/<span class="pl-ent">version</span>&gt;
&lt;/<span class="pl-ent">dependency</span>&gt;
<span class="pl-c"><span class="pl-c">&lt;!--</span> telnet监控模块(可选) <span class="pl-c">--&gt;</span></span>
&lt;<span class="pl-ent">dependency</span>&gt;
   &lt;<span class="pl-ent">groupId</span>&gt;org.jupiter-rpc&lt;/<span class="pl-ent">groupId</span>&gt;
   &lt;<span class="pl-ent">artifactId</span>&gt;jupiter-monitor&lt;/<span class="pl-ent">artifactId</span>&gt;
   &lt;<span class="pl-ent">version</span>&gt;${jupiter.version}&lt;/<span class="pl-ent">version</span>&gt;
&lt;/<span class="pl-ent">dependency</span>&gt;
<span class="pl-c"><span class="pl-c">&lt;!--</span> flightexec(可选) <span class="pl-c">--&gt;</span></span>
&lt;<span class="pl-ent">dependency</span>&gt;
   &lt;<span class="pl-ent">groupId</span>&gt;org.jupiter-rpc&lt;/<span class="pl-ent">groupId</span>&gt;
   &lt;<span class="pl-ent">artifactId</span>&gt;jupiter-flightexec&lt;/<span class="pl-ent">artifactId</span>&gt;
   &lt;<span class="pl-ent">version</span>&gt;${jupiter.version}&lt;/<span class="pl-ent">version</span>&gt;
&lt;/<span class="pl-ent">dependency</span>&gt;</pre></div>
<h4>
<a id="user-content-简单调用示例" class="anchor" href="#%E7%AE%80%E5%8D%95%E8%B0%83%E7%94%A8%E7%A4%BA%E4%BE%8B" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>简单调用示例:</h4>
<h5>
<a id="user-content-1-创建服务接口" class="anchor" href="#1-%E5%88%9B%E5%BB%BA%E6%9C%8D%E5%8A%A1%E6%8E%A5%E5%8F%A3" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>1. 创建服务接口:</h5>
<div class="highlight highlight-source-java"><pre><span class="pl-k">@ServiceProvider</span>(<span class="pl-c1">group</span> <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">"</span>test<span class="pl-pds">"</span></span>, <span class="pl-c1">name</span> <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">"</span>serviceTest<span class="pl-pds">"</span></span>)
<span class="pl-k">public</span> <span class="pl-k">interface</span> <span class="pl-en">ServiceTest</span> {
    <span class="pl-smi">String</span> <span class="pl-en">sayHelloString</span>();
}

<span class="pl-k">@ServiceProvider</span><span class="pl-k">:</span>
    <span class="pl-k">-</span> 建议每个服务接口通过此注解来指定服务信息, 如不希望业务代码对jupiter依赖也可以不使用此注解而手动去设置服务信息
        <span class="pl-k">+</span> group<span class="pl-k">:</span> 服务组别(选填, 默认组别为<span class="pl-s"><span class="pl-pds">'</span>Jupiter<span class="pl-pds">'</span></span>)
        <span class="pl-k">+</span> name<span class="pl-k">:</span> 服务名称(选填, 默认名称为接口全限定名称)</pre></div>
<h5>
<a id="user-content-2-创建服务实现" class="anchor" href="#2-%E5%88%9B%E5%BB%BA%E6%9C%8D%E5%8A%A1%E5%AE%9E%E7%8E%B0" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>2. 创建服务实现:</h5>
<div class="highlight highlight-source-java"><pre><span class="pl-k">@ServiceProviderImpl</span>(<span class="pl-c1">version</span> <span class="pl-k">=</span> <span class="pl-s"><span class="pl-pds">"</span>1.0.0<span class="pl-pds">"</span></span>)
<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">ServiceTestImpl</span> <span class="pl-k">implements</span> <span class="pl-e">ServiceTest</span> {

    <span class="pl-k">@Override</span>
    <span class="pl-k">public</span> <span class="pl-smi">String</span> <span class="pl-en">sayHelloString</span>() {
        <span class="pl-k">return</span> <span class="pl-s"><span class="pl-pds">"</span>Hello jupiter<span class="pl-pds">"</span></span>;
    }
}

<span class="pl-k">@ServiceProviderImpl</span><span class="pl-k">:</span>
    <span class="pl-k">-</span> 建议每个服务实现通过此注解来指定服务版本信息, 如不希望业务代码对jupiter依赖也可以不使用此注解而手动去设置版本信息
        <span class="pl-k">+</span> version<span class="pl-k">:</span> 服务版本号(选填, 默认版本号为<span class="pl-s"><span class="pl-pds">'</span>1.0.0<span class="pl-pds">'</span></span>)</pre></div>
<h5>
<a id="user-content-3-启动注册中心" class="anchor" href="#3-%E5%90%AF%E5%8A%A8%E6%B3%A8%E5%86%8C%E4%B8%AD%E5%BF%83" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>3. 启动注册中心:</h5>
<h6>
<a id="user-content---选择1-使用jupiter默认的注册中心" class="anchor" href="#--%E9%80%89%E6%8B%A91-%E4%BD%BF%E7%94%A8jupiter%E9%BB%98%E8%AE%A4%E7%9A%84%E6%B3%A8%E5%86%8C%E4%B8%AD%E5%BF%83" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>- 选择1: 使用jupiter默认的注册中心:</h6>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">HelloJupiterRegistryServer</span> {

    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) {
        <span class="pl-c"><span class="pl-c">//</span> 注册中心</span>
        <span class="pl-smi">RegistryServer</span> registryServer <span class="pl-k">=</span> <span class="pl-smi">RegistryServer</span><span class="pl-k">.</span><span class="pl-smi">Default</span><span class="pl-k">.</span>createRegistryServer(<span class="pl-c1">20001</span>, <span class="pl-c1">1</span>);
        <span class="pl-k">try</span> {
            registryServer<span class="pl-k">.</span>startRegistryServer();
        } <span class="pl-k">catch</span> (<span class="pl-smi">InterruptedException</span> e) {
            e<span class="pl-k">.</span>printStackTrace();
        }
    }
}</pre></div>
<h6>
<a id="user-content---选择2-使用zookeeper作为注册中心" class="anchor" href="#--%E9%80%89%E6%8B%A92-%E4%BD%BF%E7%94%A8zookeeper%E4%BD%9C%E4%B8%BA%E6%B3%A8%E5%86%8C%E4%B8%AD%E5%BF%83" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>- 选择2: 使用<a href="https://zookeeper.apache.org/doc/trunk/zookeeperStarted.html" rel="nofollow">zookeeper</a>作为注册中心:</h6>
<div class="highlight highlight-text-xml"><pre>默认注册中心只建议在测试环境使用, 线上建议使用zookeeper实现

// 设置使用zookeeper作为注册中心
JServer server = new DefaultServer(RegistryService.RegistryType.ZOOKEEPER)
JClient client = new DefaultClient(RegistryService.RegistryType.ZOOKEEPER)

在server和client中配置jupiter-registry-zookeeper依赖(jupiter-all包含jupiter-registry-zookeeper)

&lt;<span class="pl-ent">dependency</span>&gt;
    &lt;<span class="pl-ent">groupId</span>&gt;org.jupiter-rpc&lt;/<span class="pl-ent">groupId</span>&gt;
    &lt;<span class="pl-ent">artifactId</span>&gt;jupiter-registry-zookeeper&lt;/<span class="pl-ent">artifactId</span>&gt;
    &lt;<span class="pl-ent">version</span>&gt;${jupiter.version}&lt;/<span class="pl-ent">version</span>&gt;
&lt;/<span class="pl-ent">dependency</span>&gt;</pre></div>
<h5>
<a id="user-content-4-启动服务提供server" class="anchor" href="#4-%E5%90%AF%E5%8A%A8%E6%9C%8D%E5%8A%A1%E6%8F%90%E4%BE%9Bserver" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>4. 启动服务提供(Server):</h5>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">HelloJupiterServer</span> {

    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
        <span class="pl-smi">JServer</span> server <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">DefaultServer</span>()<span class="pl-k">.</span>withAcceptor(<span class="pl-k">new</span> <span class="pl-smi">JNettyTcpAcceptor</span>(<span class="pl-c1">18090</span>));
        <span class="pl-c"><span class="pl-c">//</span> provider</span>
        <span class="pl-smi">ServiceTestImpl</span> service <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">ServiceTestImpl</span>();
        <span class="pl-c"><span class="pl-c">//</span> 本地注册</span>
        <span class="pl-smi">ServiceWrapper</span> provider <span class="pl-k">=</span> server<span class="pl-k">.</span>serviceRegistry()
                .provider(service)
                .register();
        <span class="pl-c"><span class="pl-c">//</span> 连接注册中心</span>
        server<span class="pl-k">.</span>connectToRegistryServer(<span class="pl-s"><span class="pl-pds">"</span>127.0.0.1:20001<span class="pl-pds">"</span></span>);
        <span class="pl-c"><span class="pl-c">//</span> 向注册中心发布服务</span>
        server<span class="pl-k">.</span>publish(provider);
        <span class="pl-c"><span class="pl-c">//</span> 启动server</span>
        server<span class="pl-k">.</span>start();
    }
}</pre></div>
<h5>
<a id="user-content-5-启动服务消费者client" class="anchor" href="#5-%E5%90%AF%E5%8A%A8%E6%9C%8D%E5%8A%A1%E6%B6%88%E8%B4%B9%E8%80%85client" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>5. 启动服务消费者(Client)</h5>
<div class="highlight highlight-source-java"><pre><span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-en">HelloJupiterClient</span> {

    <span class="pl-k">public</span> <span class="pl-k">static</span> <span class="pl-k">void</span> <span class="pl-en">main</span>(<span class="pl-k">String</span>[] <span class="pl-v">args</span>) {
        <span class="pl-smi">JClient</span> client <span class="pl-k">=</span> <span class="pl-k">new</span> <span class="pl-smi">DefaultClient</span>()<span class="pl-k">.</span>withConnector(<span class="pl-k">new</span> <span class="pl-smi">JNettyTcpConnector</span>());
        <span class="pl-c"><span class="pl-c">//</span> 连接RegistryServer</span>
        client<span class="pl-k">.</span>connectToRegistryServer(<span class="pl-s"><span class="pl-pds">"</span>127.0.0.1:20001<span class="pl-pds">"</span></span>);
        <span class="pl-c"><span class="pl-c">//</span> 自动管理可用连接</span>
        <span class="pl-smi">JConnector</span><span class="pl-k">.</span><span class="pl-smi">ConnectionWatcher</span> watcher <span class="pl-k">=</span> client<span class="pl-k">.</span>watchConnections(<span class="pl-smi">ServiceTest</span><span class="pl-k">.</span>class);
        <span class="pl-c"><span class="pl-c">//</span> 等待连接可用</span>
        <span class="pl-k">if</span> (<span class="pl-k">!</span>watcher<span class="pl-k">.</span>waitForAvailable(<span class="pl-c1">3000</span>)) {
            <span class="pl-k">throw</span> <span class="pl-k">new</span> <span class="pl-smi">ConnectFailedException</span>();
        }

        <span class="pl-smi">ServiceTest</span> service <span class="pl-k">=</span> <span class="pl-smi">ProxyFactory</span><span class="pl-k">.</span>factory(<span class="pl-smi">ServiceTest</span><span class="pl-k">.</span>class)
                .version(<span class="pl-s"><span class="pl-pds">"</span>1.0.0<span class="pl-pds">"</span></span>)
                .client(client)
                .newProxyInstance();

        service<span class="pl-k">.</span>sayHelloString();
    }
}</pre></div>
<h4>
<a id="user-content-结合spring使用示例" class="anchor" href="#%E7%BB%93%E5%90%88spring%E4%BD%BF%E7%94%A8%E7%A4%BA%E4%BE%8B" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>结合Spring使用示例:</h4>
<ol>
<li>
<p><a href="https://github.com/fengjiachun/Jupiter/blob/master/jupiter-example/src/main/resources/spring-provider.xml">Server端配置</a></p>
</li>
<li>
<p><a href="https://github.com/fengjiachun/Jupiter/blob/master/jupiter-example/src/main/resources/spring-consumer.xml">Client端配置</a></p>
</li>
</ol>
<p><a href="https://github.com/fengjiachun/Jupiter/tree/master/jupiter-example/src/main/java/org/jupiter/example/spring">Server/Client代码示例</a></p>
<h4>
<a id="user-content-更多示例代码" class="anchor" href="#%E6%9B%B4%E5%A4%9A%E7%A4%BA%E4%BE%8B%E4%BB%A3%E7%A0%81" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a><a href="https://github.com/fengjiachun/Jupiter/tree/master/jupiter-example/src/main/java/org/jupiter/example">更多示例代码</a>
</h4>

        </div>

        <div id="wiki-footer" class="mt-5 muted-link wiki-footer">
          <a class="d-block p-3 muted-link text-center border border-dashed rounded-1" href="/fengjiachun/Jupiter/wiki/_new?wiki%5Bname%5D=_Footer"><svg class="octicon octicon-plus mr-1" viewBox="0 0 12 16" version="1.1" width="12" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M12 9H7v5H5V9H0V7h5V2h2v5h5v2z"></path></svg> Add a custom footer</a>
        </div>
    </div>

    <div id="wiki-rightbar" class="mt-4 ml-md-6 flex-shrink-0 width-full wiki-rightbar">
      <div id="wiki-pages-box" class="mb-4 wiki-pages-box js-wiki-pages-box" role="navigation">
        
<div class="Box Box--condensed box-shadow">
  <div class="Box-header js-wiki-toggle-collapse" style="cursor: pointer">
    <h3 class="Box-title">
      <svg class="octicon octicon-triangle-down js-wiki-sidebar-toggle-display" viewBox="0 0 12 16" version="1.1" width="12" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M0 5l6 6 6-6H0z"></path></svg>
      <svg class="octicon octicon-triangle-right js-wiki-sidebar-toggle-display d-none" viewBox="0 0 6 16" version="1.1" width="6" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M0 14l6-6-6-6v12z"></path></svg>
      Pages <span class="Counter Counter--gray">9</span>
    </h3>
  </div>
  <div class=" js-wiki-sidebar-toggle-display">
      <div class="filter-bar">
        <input type="text" id="wiki-pages-filter" class="form-control input-sm input-block js-filterable-field" placeholder="Find a Page…" aria-label="Find a Page…">
      </div>

    <ul class="m-0 p-0 list-style-none" data-filterable-for="wiki-pages-filter" data-filterable-type="substring">
        <li class="Box-row">
          <strong><a class="d-block" href="/fengjiachun/Jupiter/wiki">Home</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/fengjiachun/Jupiter/wiki/Architecture">Architecture</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/fengjiachun/Jupiter/wiki/Benchmark">Benchmark</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/fengjiachun/Jupiter/wiki/Config">Config</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/fengjiachun/Jupiter/wiki/Flightexec">Flightexec</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/fengjiachun/Jupiter/wiki/Module">Module</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/fengjiachun/Jupiter/wiki/RoadMap">RoadMap</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/fengjiachun/Jupiter/wiki/Transport">Transport</a></strong>
        </li>
        <li class="Box-row">
          <strong><a class="d-block" href="/fengjiachun/Jupiter/wiki/UseJupiter">UseJupiter</a></strong>
        </li>
    </ul>
  </div>
</div>

      </div>

        <div class="mb-4">
          <a class="d-block p-3 muted-link text-center border border-dashed rounded-1" href="/fengjiachun/Jupiter/wiki/_new?wiki%5Bname%5D=_Sidebar"><svg class="octicon octicon-plus mr-1" viewBox="0 0 12 16" version="1.1" width="12" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M12 9H7v5H5V9H0V7h5V2h2v5h5v2z"></path></svg> Add a custom sidebar</a>
        </div>

      <h5 class="mt-0 mb-2">Clone this wiki locally</h5>
      <div class="width-full input-group">
        <input id="wiki-clone-url" type="text" class="form-control input-sm text-small text-gray input-monospace js-url-field" aria-label="Clone URL for this wiki" value="https://github.com/fengjiachun/Jupiter.wiki.git" readonly="readonly">
        <span class="input-group-button">
          <clipboard-copy for="wiki-clone-url" aria-label="Copy to clipboard" class="btn btn-sm zeroclipboard-button" tabindex="0" role="button">
            <svg class="octicon octicon-clippy" viewBox="0 0 14 16" version="1.1" width="14" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M2 13h4v1H2v-1zm5-6H2v1h5V7zm2 3V8l-3 3 3 3v-2h5v-2H9zM4.5 9H2v1h2.5V9zM2 12h2.5v-1H2v1zm9 1h1v2c-.02.28-.11.52-.3.7-.19.18-.42.28-.7.3H1c-.55 0-1-.45-1-1V4c0-.55.45-1 1-1h3c0-1.11.89-2 2-2 1.11 0 2 .89 2 2h3c.55 0 1 .45 1 1v5h-1V6H1v9h10v-2zM2 5h8c0-.55-.45-1-1-1H8c-.55 0-1-.45-1-1s-.45-1-1-1-1 .45-1 1-.45 1-1 1H3c-.55 0-1 .45-1 1z"></path></svg>
          </clipboard-copy>
        </span>
      </div>


        <a href="github-mac://openRepo/https://github.com/fengjiachun/Jupiter.wiki" class="btn btn-sm mt-3" title="Save this wiki to your computer and use it in GitHub Desktop." aria-label="Save this wiki to your computer and use it in GitHub Desktop.">
          <svg class="octicon octicon-desktop-download" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 6h3V0h2v6h3l-4 4-4-4zm11-4h-4v1h4v8H1V3h4V2H1c-.55 0-1 .45-1 1v9c0 .55.45 1 1 1h5.34c-.25.61-.86 1.39-2.34 2h8c-1.48-.61-2.09-1.39-2.34-2H15c.55 0 1-.45 1-1V3c0-.55-.45-1-1-1z"></path></svg>
          Clone in Desktop
        </a>
    </div>
  </div>