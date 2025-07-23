<h1 style="box-sizing: border-box; font-size: 2em; margin-top: 0px !important; margin-right: 0px; margin-bottom: 16px; margin-left: 0px; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 0.555556px solid rgba(209, 217, 224, 0.7); color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">API MicroFramework Documentation</h1>
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; font-weight: 600;">Version:</strong><span> </span>1.0.0<br style="box-sizing: border-box;"><strong style="box-sizing: border-box; font-weight: 600;">Author:</strong><span> </span>nnaemekanweke<br style="box-sizing: border-box;"><strong style="box-sizing: border-box; font-weight: 600;">Last Updated:</strong><span> </span>2025-07-23 23:04:33 UTC</p>
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">A lightweight, modern PHP API framework designed for rapid development of RESTful APIs with built-in database support, authentication, and comprehensive features.</p>
<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background: rgb(209, 217, 224); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 0.555556px solid rgba(209, 217, 224, 0.7); color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Table of Contents</h2>
<ol style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <li style="box-sizing: border-box;"><a href="https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#overview" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: rgb(9, 105, 218); text-decoration: underline; text-underline-offset: 0.2rem;">Overview</a></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><a href="https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#requirements" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: rgb(9, 105, 218); text-decoration: underline; text-underline-offset: 0.2rem;">Requirements</a></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><a href="https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#installation" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: rgb(9, 105, 218); text-decoration: underline; text-underline-offset: 0.2rem;">Installation</a></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><a href="https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#quick-start" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: rgb(9, 105, 218); text-decoration: underline; text-underline-offset: 0.2rem;">Quick Start</a></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><a href="https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#configuration" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: rgb(9, 105, 218); text-decoration: underline; text-underline-offset: 0.2rem;">Configuration</a></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><a href="https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#database" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: rgb(9, 105, 218); text-decoration: underline; text-underline-offset: 0.2rem;">Database</a></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><a href="https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#authentication" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: rgb(9, 105, 218); text-decoration: underline; text-underline-offset: 0.2rem;">Authentication</a></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><a href="https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#api-endpoints" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: rgb(9, 105, 218); text-decoration: underline; text-underline-offset: 0.2rem;">API Endpoints</a></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><a href="https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#advanced-features" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: rgb(9, 105, 218); text-decoration: underline; text-underline-offset: 0.2rem;">Advanced Features</a></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><a href="https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#architecture" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: rgb(9, 105, 218); text-decoration: underline; text-underline-offset: 0.2rem;">Architecture</a></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><a href="https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#contributing" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: rgb(9, 105, 218); text-decoration: underline; text-underline-offset: 0.2rem;">Contributing</a></li>
</ol>
<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background: rgb(209, 217, 224); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 0.555556px solid rgba(209, 217, 224, 0.7); color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Overview</h2>
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The API MicroFramework is a lightweight PHP framework specifically designed for building RESTful APIs quickly and efficiently. It provides:</p>
<ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <li style="box-sizing: border-box;">✅<span> </span><strong style="box-sizing: border-box; font-weight: 600;">Database Integration</strong><span> </span>(MySQL/SQLite)</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">✅<span> </span><strong style="box-sizing: border-box; font-weight: 600;">Authentication &amp; Authorization</strong></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">✅<span> </span><strong style="box-sizing: border-box; font-weight: 600;">Rate Limiting</strong></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">✅<span> </span><strong style="box-sizing: border-box; font-weight: 600;">Request/Response Handling</strong></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">✅<span> </span><strong style="box-sizing: border-box; font-weight: 600;">Migration System</strong></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">✅<span> </span><strong style="box-sizing: border-box; font-weight: 600;">Logging &amp; Monitoring</strong></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">✅<span> </span><strong style="box-sizing: border-box; font-weight: 600;">CORS Support</strong></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">✅<span> </span><strong style="box-sizing: border-box; font-weight: 600;">Input Validation</strong></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">✅<span> </span><strong style="box-sizing: border-box; font-weight: 600;">MVC Architecture</strong></li>
</ul>
<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background: rgb(209, 217, 224); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 0.555556px solid rgba(209, 217, 224, 0.7); color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Requirements</h2>
<ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <li style="box-sizing: border-box;"><strong style="box-sizing: border-box; font-weight: 600;">PHP:</strong><span> </span>8.0 or higher</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Database:</strong><span> </span>MySQL 5.7+ or SQLite 3</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Extensions:</strong><span> </span>PDO, pdo_mysql (for MySQL), JSON</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Web Server:</strong><span> </span>Apache, Nginx, or PHP built-in server</li>
</ul>
<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background: rgb(209, 217, 224); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 0.555556px solid rgba(209, 217, 224, 0.7); color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Installation</h2>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">1. Clone or Download</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r79k:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r79k:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">bash</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;">git <span class="hljs-built_in" node="[object Object]" style="box-sizing: border-box; color: rgb(149, 56, 0);">clone</span> https://github.com/nnaemekanweke/api-microframework.git
<span class="hljs-built_in" node="[object Object]" style="box-sizing: border-box; color: rgb(149, 56, 0);">cd</span> api-microframework
</code></pre>
   </div>
</figure>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">2. Set Permissions</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r79q:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r79q:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">bash</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-built_in" node="[object Object]" style="box-sizing: border-box; color: rgb(149, 56, 0);">chmod</span> -R 755 storage/
<span class="hljs-built_in" node="[object Object]" style="box-sizing: border-box; color: rgb(149, 56, 0);">chmod</span> +x migrate.php
</code></pre>
   </div>
</figure>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">3. Configure Environment</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7a0:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7a0:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">bash</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-built_in" node="[object Object]" style="box-sizing: border-box; color: rgb(149, 56, 0);">cp</span> .env.example .<span class="hljs-built_in" node="[object Object]" style="box-sizing: border-box; color: rgb(149, 56, 0);">env</span>
</code></pre>
   </div>
</figure>
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Edit<span> </span><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">.env</code><span> </span>with your database credentials:</p>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7a6:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7a6:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">env</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"># Database Configuration
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=microframework
DB_USERNAME=root
DB_PASSWORD=your_password

# Application Settings
APP_NAME="Your API Name"
APP_ENV=production
CURRENT_USER=your_username
</code></pre>
   </div>
</figure>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">4. Create Database</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7ac:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(227, 140, 0); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7ac:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">SQL</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">CREATE</span> DATABASE microframework <span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">CHARACTER SET</span> utf8mb4 <span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">COLLATE</span> utf8mb4_unicode_ci;
</code></pre>
   </div>
</figure>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">5. Run Migrations</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7ai:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7ai:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">bash</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;">php migrate.php
</code></pre>
   </div>
</figure>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">6. Start Server</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7ao:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7ao:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">bash</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Development</span>
php -S localhost:8000 -t public/

<span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Production (use Apache/Nginx)</span>
</code></pre>
   </div>
</figure>
<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background: rgb(209, 217, 224); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 0.555556px solid rgba(209, 217, 224, 0.7); color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Quick Start</h2>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Basic API Call</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7au:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7au:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">bash</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Get API information</span>
curl http://localhost:8000/

<span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Response:</span>
{
  <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"status"</span>: <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"success"</span>,
  <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"message"</span>: <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"API MicroFramework by nnaemekanweke"</span>,
  <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"timestamp"</span>: <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"2025-07-23 23:04:33 UTC"</span>,
  <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"data"</span>: {
    <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"name"</span>: <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"API MicroFramework"</span>,
    <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"version"</span>: <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"1.0.0"</span>,
    <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"author"</span>: <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"nnaemekanweke"</span>,
    <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"environment"</span>: <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"development"</span>
  }
}
</code></pre>
   </div>
</figure>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Authenticated Request</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7b4:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7b4:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">bash</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;">curl -H <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"X-API-Key: nnaemekanweke-key-123"</span> \
     http://localhost:8000/api/v1/users
</code></pre>
   </div>
</figure>
<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background: rgb(209, 217, 224); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 0.555556px solid rgba(209, 217, 224, 0.7); color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Configuration</h2>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Environment Variables</h3>
Variable | Description | Default
-- | -- | --
DB_CONNECTION | Database driver (mysql/sqlite) | mysql
DB_HOST | Database host | 127.0.0.1
DB_PORT | Database port | 3306
DB_DATABASE | Database name | microframework
DB_USERNAME | Database username | root
DB_PASSWORD | Database password | (empty)
APP_NAME | Application name | API MicroFramework
APP_ENV | Environment (development/production) | development
CURRENT_USER | Default user for operations | nnaemekanweke
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Validation Errors</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7gu:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(41, 41, 41); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7gu:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">JSON</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-punctuation" node="[object Object]" style="box-sizing: border-box;">{</span>
  <span class="hljs-attr" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">"status"</span><span class="hljs-punctuation" node="[object Object]" style="box-sizing: border-box;">:</span> <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"error"</span><span class="hljs-punctuation" node="[object Object]" style="box-sizing: border-box;">,</span>
  <span class="hljs-attr" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">"message"</span><span class="hljs-punctuation" node="[object Object]" style="box-sizing: border-box;">:</span> <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"Validation failed"</span><span class="hljs-punctuation" node="[object Object]" style="box-sizing: border-box;">,</span>
  <span class="hljs-attr" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">"timestamp"</span><span class="hljs-punctuation" node="[object Object]" style="box-sizing: border-box;">:</span> <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"2025-07-23 23:04:33 UTC"</span><span class="hljs-punctuation" node="[object Object]" style="box-sizing: border-box;">,</span>
  <span class="hljs-attr" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">"errors"</span><span class="hljs-punctuation" node="[object Object]" style="box-sizing: border-box;">:</span> <span class="hljs-punctuation" node="[object Object]" style="box-sizing: border-box;">{</span>
    <span class="hljs-attr" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">"name"</span><span class="hljs-punctuation" node="[object Object]" style="box-sizing: border-box;">:</span> <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"Name is required"</span><span class="hljs-punctuation" node="[object Object]" style="box-sizing: border-box;">,</span>
    <span class="hljs-attr" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">"email"</span><span class="hljs-punctuation" node="[object Object]" style="box-sizing: border-box;">:</span> <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"Invalid email format"</span>
  <span class="hljs-punctuation" node="[object Object]" style="box-sizing: border-box;">}</span>
<span class="hljs-punctuation" node="[object Object]" style="box-sizing: border-box;">}</span>
</code></pre>
   </div>
</figure>
<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background: rgb(209, 217, 224); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 0.555556px solid rgba(209, 217, 224, 0.7); color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Advanced Features</h2>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Rate Limiting</h3>
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Default: 100 requests per hour per IP address.</p>
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Configure in<span> </span><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">middleware/RateLimitMiddleware.php</code>:</p>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7h4:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(79, 93, 149); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7h4:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">PHP</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">protected</span> <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$maxRequests</span> = <span class="hljs-number" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">100</span>; <span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);">// per hour</span>
<span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">protected</span> <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$window</span> = <span class="hljs-number" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">3600</span>; <span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);">// 1 hour in seconds</span>
</code></pre>
   </div>
</figure>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Logging</h3>
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Logs are automatically created in<span> </span><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">storage/logs/api-YYYY-MM-DD.log</code>.</p>
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; font-weight: 600;">Log Levels:</strong></p>
<ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <li style="box-sizing: border-box;"><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">INFO</code><span> </span>- General information</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">WARNING</code><span> </span>- Warning conditions</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">ERROR</code><span> </span>- Error conditions</li>
</ul>
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; font-weight: 600;">Manual Logging:</strong></p>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7ha:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(79, 93, 149); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7ha:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">PHP</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">use</span> <span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">App</span>\<span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Logger</span>;

<span class="hljs-title class_" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Logger</span>::<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">info</span>(<span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'User created'</span>, [<span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'user_id'</span> =&gt; <span class="hljs-number" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">123</span>]);
<span class="hljs-title class_" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Logger</span>::<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">warning</span>(<span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Rate limit approaching'</span>, [<span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'ip'</span> =&gt; <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'127.0.0.1'</span>]);
<span class="hljs-title class_" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Logger</span>::<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">error</span>(<span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Database connection failed'</span>, [<span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'error'</span> =&gt; <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$e</span>-&gt;<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">getMessage</span>()]);
</code></pre>
   </div>
</figure>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Custom Middleware</h3>
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Create middleware in<span> </span><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">middleware/</code><span> </span>directory:</p>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7hg:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(79, 93, 149); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7hg:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">PHP</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-meta" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">&lt;?php</span>
<span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">namespace</span> <span class="hljs-title class_" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Middleware</span>;
<span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">use</span> <span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">App</span>\<span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Response</span>;

<span class="hljs-class" node="[object Object]" style="box-sizing: border-box;"><span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">class</span> <span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">CustomMiddleware</span> 
</span>{
    <span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">public</span> <span class="hljs-function" node="[object Object]" style="box-sizing: border-box;"><span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">function</span> <span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">handle</span>(<span class="hljs-params" node="[object Object]" style="box-sizing: border-box;"><span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$request</span></span>) 
    </span>{
        <span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);">// Your middleware logic</span>
        <span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">if</span> (!<span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$condition</span>) {
            <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$response</span> = <span class="hljs-title class_" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Response</span>::<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">error</span>(<span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Access denied'</span>, <span class="hljs-number" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">403</span>);
            <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$response</span>-&gt;<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">send</span>();
            <span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">exit</span>();
        }
    }
}
</code></pre>
   </div>
</figure>
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Apply in routes:</p>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7hm:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(79, 93, 149); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7hm:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">PHP</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-variable language_" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">$this</span>-&gt;<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">middleware</span>(<span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Middleware\CustomMiddleware'</span>)
     -&gt;<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">get</span>(<span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'/protected'</span>, <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Controller@method'</span>);
</code></pre>
   </div>
</figure>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Database Transactions</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7hs:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(79, 93, 149); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7hs:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">PHP</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">use</span> <span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">App</span>\<span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Database</span>;

<span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$pdo</span> = <span class="hljs-title class_" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Database</span>::<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">connection</span>();
<span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$pdo</span>-&gt;<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">beginTransaction</span>();

<span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">try</span> {
    <span class="hljs-title class_" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Database</span>::<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">insert</span>(<span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"INSERT INTO users ..."</span>, <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$userData</span>);
    <span class="hljs-title class_" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Database</span>::<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">insert</span>(<span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"INSERT INTO profiles ..."</span>, <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$profileData</span>);
    <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$pdo</span>-&gt;<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">commit</span>();
} <span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">catch</span> (<span class="hljs-built_in" node="[object Object]" style="box-sizing: border-box; color: rgb(149, 56, 0);">Exception</span> <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$e</span>) {
    <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$pdo</span>-&gt;<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">rollback</span>();
    <span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">throw</span> <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$e</span>;
}
</code></pre>
   </div>
</figure>
<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background: rgb(209, 217, 224); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 0.555556px solid rgba(209, 217, 224, 0.7); color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Architecture</h2>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Directory Structure</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7i2:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7i2:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">Code</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;">microframework/
├── config/
│   └── database.php          # Database configuration
├── controllers/
│   ├── ApiController.php     # API info &amp; status
│   └── UserController.php    # User management
├── database/
│   └── migrations/           # Database migrations
├── middleware/
│   ├── AuthMiddleware.php    # API key authentication
│   └── RateLimitMiddleware.php # Rate limiting
├── models/
│   └── User.php             # User model
├── public/
│   └── index.php            # Entry point
├── routes/
│   └── api.php              # Route definitions
├── src/
│   ├── App.php              # Application class
│   ├── Database.php         # Database connection
│   ├── Logger.php           # Logging system
│   ├── Migration.php        # Migration runner
│   ├── Model.php            # Base model class
│   ├── QueryBuilder.php     # Query builder
│   ├── Request.php          # Request handling
│   ├── Response.php         # Response handling
│   └── Router.php           # Routing system
├── storage/
│   ├── logs/                # Application logs
│   └── cache/               # Cache files
├── .env                     # Environment configuration
├── autoload.php             # Autoloader
└── migrate.php              # Migration runner
</code></pre>
   </div>
</figure>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Request Lifecycle</h3>
<ol style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <li style="box-sizing: border-box;"><strong style="box-sizing: border-box; font-weight: 600;">Entry Point</strong><span> </span>(<code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">public/index.php</code>)</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Environment Loading</strong><span> </span>(<code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">.env</code>)</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Application Bootstrap</strong><span> </span>(<code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">src/App.php</code>)</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Request Capture</strong><span> </span>(<code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">src/Request.php</code>)</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Middleware Processing</strong><span> </span>(<code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">middleware/</code>)</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Route Matching</strong><span> </span>(<code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">src/Router.php</code>)</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Controller Execution</strong><span> </span>(<code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">controllers/</code>)</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Model Operations</strong><span> </span>(<code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">models/</code>)</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Response Generation</strong><span> </span>(<code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">src/Response.php</code>)</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Logging</strong><span> </span>(<code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">src/Logger.php</code>)</li>
</ol>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Adding New Features</h3>
<h4 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 16px; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">1. Create a Model</h4>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7i8:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(79, 93, 149); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7i8:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">PHP</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-meta" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">&lt;?php</span>
<span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">namespace</span> <span class="hljs-title class_" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Models</span>;
<span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">use</span> <span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">App</span>\<span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Model</span>;

<span class="hljs-class" node="[object Object]" style="box-sizing: border-box;"><span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">class</span> <span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Post</span> <span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">extends</span> <span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Model</span> 
</span>{
    <span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">protected</span> <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$table</span> = <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'posts'</span>;
    <span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">protected</span> <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$fillable</span> = [<span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'title'</span>, <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'content'</span>, <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'author_id'</span>];
}
</code></pre>
   </div>
</figure>
<h4 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 16px; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">2. Create a Controller</h4>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7ie:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(79, 93, 149); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7ie:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">PHP</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-meta" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">&lt;?php</span>
<span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">namespace</span> <span class="hljs-title class_" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Controllers</span>;
<span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">use</span> <span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">App</span>\<span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Response</span>;
<span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">use</span> <span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Models</span>\<span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Post</span>;

<span class="hljs-class" node="[object Object]" style="box-sizing: border-box;"><span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">class</span> <span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">PostController</span> 
</span>{
    <span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">public</span> <span class="hljs-function" node="[object Object]" style="box-sizing: border-box;"><span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">function</span> <span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">index</span>(<span class="hljs-params" node="[object Object]" style="box-sizing: border-box;"><span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$request</span></span>) 
    </span>{
        <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$posts</span> = (<span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">new</span> <span class="hljs-title class_" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Post</span>())-&gt;<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">all</span>();
        <span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">return</span> <span class="hljs-title class_" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Response</span>::<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">success</span>(<span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$posts</span>, <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Posts retrieved'</span>);
    }
}
</code></pre>
   </div>
</figure>
<h4 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 16px; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">3. Add Routes</h4>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7ik:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(79, 93, 149); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7ik:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">PHP</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);">// In routes/api.php</span>
<span class="hljs-variable language_" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">$this</span>-&gt;<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">middleware</span>(<span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Middleware\AuthMiddleware'</span>)
     -&gt;<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">get</span>(<span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'/api/v1/posts'</span>, <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'Controllers\PostController@index'</span>);
</code></pre>
   </div>
</figure>
<h4 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 16px; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">4. Create Migration</h4>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7iq:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(79, 93, 149); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7iq:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">PHP</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-meta" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">&lt;?php</span>
<span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);">// In database/migrations/003_create_posts_table.php</span>
<span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">use</span> <span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">App</span>\<span class="hljs-title" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Database</span>;

<span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$sql</span> = <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"CREATE TABLE posts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    content TEXT,
    author_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)"</span>;

<span class="hljs-title class_" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">Database</span>::<span class="hljs-title function_ invoke__" node="[object Object]" style="box-sizing: border-box; color: rgb(102, 57, 186);">query</span>(<span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$sql</span>);
</code></pre>
   </div>
</figure>
<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background: rgb(209, 217, 224); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 0.555556px solid rgba(209, 217, 224, 0.7); color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Production Deployment</h2>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Apache Configuration</h3>
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Create<span> </span><code node="[object Object]" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: rgba(129, 139, 152, 0.12); border-radius: 6px;">.htaccess</code><span> </span>in public directory:</p>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7j0:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7j0:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">apache</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-attribute" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">RewriteEngine</span> <span class="hljs-literal" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">On</span>
<span class="hljs-attribute" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">RewriteCond</span> <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">%{REQUEST_FILENAME}</span> !-f
<span class="hljs-attribute" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">RewriteCond</span> <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">%{REQUEST_FILENAME}</span> !-d
<span class="hljs-attribute" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">RewriteRule</span> ^(.*)$ index.php<span class="hljs-meta" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);"> [QSA,L]</span>
</code></pre>
   </div>
</figure>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Nginx Configuration</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7j6:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(0, 150, 57); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7j6:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">Nginx</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-section" node="[object Object]" style="box-sizing: border-box; font-weight: 600; color: rgb(5, 80, 174);">server</span> {
    <span class="hljs-attribute" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">listen</span> <span class="hljs-number" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">80</span>;
    <span class="hljs-attribute" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">server_name</span> your-domain.com;
    <span class="hljs-attribute" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">root</span> /path/to/microframework/public;
    <span class="hljs-attribute" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">index</span> index.php;

    <span class="hljs-section" node="[object Object]" style="box-sizing: border-box; font-weight: 600; color: rgb(5, 80, 174);">location</span> / {
        <span class="hljs-attribute" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">try_files</span> <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$uri</span> <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$uri</span>/ /index.php?<span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$query_string</span>;
    }

    <span class="hljs-section" node="[object Object]" style="box-sizing: border-box; font-weight: 600; color: rgb(5, 80, 174);">location</span> <span class="hljs-regexp" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">~ \.php$</span> {
        <span class="hljs-attribute" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">fastcgi_pass</span> unix:/var/run/php/php8.2-fpm.sock;
        <span class="hljs-attribute" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">fastcgi_index</span> index.php;
        <span class="hljs-attribute" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">fastcgi_param</span> SCRIPT_FILENAME <span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$realpath_root</span><span class="hljs-variable" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">$fastcgi_script_name</span>;
        <span class="hljs-attribute" node="[object Object]" style="box-sizing: border-box; color: rgb(5, 80, 174);">include</span> fastcgi_params;
    }
}
</code></pre>
   </div>
</figure>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Environment Setup</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7jc:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7jc:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">bash</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Set permissions</span>
<span class="hljs-built_in" node="[object Object]" style="box-sizing: border-box; color: rgb(149, 56, 0);">chmod</span> -R 755 storage/
<span class="hljs-built_in" node="[object Object]" style="box-sizing: border-box; color: rgb(149, 56, 0);">chown</span> -R www-data:www-data storage/

<span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Install dependencies (if using Composer)</span>
composer install --no-dev --optimize-autoloader

<span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Set environment</span>
<span class="hljs-built_in" node="[object Object]" style="box-sizing: border-box; color: rgb(149, 56, 0);">cp</span> .env.example .<span class="hljs-built_in" node="[object Object]" style="box-sizing: border-box; color: rgb(149, 56, 0);">env</span>
<span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Edit .env with production values</span>
</code></pre>
   </div>
</figure>
<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background: rgb(209, 217, 224); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 0.555556px solid rgba(209, 217, 224, 0.7); color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Testing</h2>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">API Testing Examples</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7ji:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7ji:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">bash</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Test API health</span>
curl http://your-api.com/

<span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Test authentication</span>
curl -H <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"X-API-Key: your-key"</span> http://your-api.com/api/v1/users

<span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Test CRUD operations</span>
curl -X POST http://your-api.com/api/v1/users \
     -H <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"Content-Type: application/json"</span> \
     -H <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"X-API-Key: your-key"</span> \
     -d <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">'{"name":"Test User","email":"test@example.com"}'</span>

<span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Test pagination</span>
curl -H <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"X-API-Key: your-key"</span> \
     <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"http://your-api.com/api/v1/users?page=2&amp;limit=5"</span>

<span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Test search</span>
curl -H <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"X-API-Key: your-key"</span> \
     <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"http://your-api.com/api/v1/users?search=john"</span>
</code></pre>
   </div>
</figure>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Performance Testing</h3>
<figure class="CodeBlock-module__container--BRsgk CodeBlock-module__immersive--vxBb6" aria-labelledby=":r7jo:" style="box-sizing: border-box; display: block; margin: 0px 0px 16px; --header-height: 3rem; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <div class="CodeBlock-module__header--RMUQr" style="box-sizing: border-box; align-items: center; background-color: rgb(246, 248, 250); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 12px 12px 0px 0px; color: rgb(89, 99, 110); display: flex; gap: 4px; height: 48px; padding-left: 16px; padding-right: 40px;"><span class="LanguageDot-module__languageDot--h8s9C" style="box-sizing: border-box; background-color: rgb(239, 242, 245); border-color: rgba(31, 35, 40, 0.15); border-style: solid; border-width: 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 9999px; display: inline-block; height: 10px; width: 10px;"></span><span id=":r7jo:" class="CodeBlock-module__languageName--ZLWCa" style="box-sizing: border-box; flex-grow: 1; font-size: 14px; margin-left: 4px;">bash</span></div>
   <div class="CodeBlock-module__copyContainer--HAOPj" style="box-sizing: border-box; position: sticky; top: 48px;">
      <div class="CodeBlock-module__copyContent--RfUYZ" style="box-sizing: border-box; right: 8px; align-items: center; bottom: 0px; display: flex; height: 48px; position: absolute;"></div>
   </div>
   <div class="CodeBlock-module__codeContainer--dAEis" style="box-sizing: border-box; background-color: rgb(255, 255, 255); border-color: rgba(209, 217, 224, 0.7); border-style: solid; border-width: 0px 0.555556px 0.555556px; border-image: none 100% / 1 / 0 stretch; border-radius: 0px 0px 12px 12px; overflow: hidden;">
      <pre class="CodeBlock-module__code--KUcqT" tabindex="0" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; margin: 0px !important; overflow-wrap: normal; padding: 16px 24px !important; overflow: auto; line-height: 1.45; color: rgb(31, 35, 40); background: none !important; border-radius: 0px !important;"><code class="" style="box-sizing: border-box; font-family: &quot;Monaspace Neon&quot;, ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 14px; padding: 0px; margin: 0px; white-space: pre; background: rgba(0, 0, 0, 0); border-radius: 6px; word-break: normal; border: 0px; display: inline; overflow: visible; line-height: inherit; overflow-wrap: normal;"><span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Load testing with Apache Bench</span>
ab -n 1000 -c 10 -H <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"X-API-Key: your-key"</span> http://your-api.com/api/v1/users

<span class="hljs-comment" node="[object Object]" style="box-sizing: border-box; color: rgb(89, 99, 110);"># Check response times</span>
<span class="hljs-keyword" node="[object Object]" style="box-sizing: border-box; color: rgb(207, 34, 46);">time</span> curl -H <span class="hljs-string" node="[object Object]" style="box-sizing: border-box; color: rgb(10, 48, 105);">"X-API-Key: your-key"</span> http://your-api.com/api/v1/users
</code></pre>
   </div>
</figure>
<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background: rgb(209, 217, 224); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 0.555556px solid rgba(209, 217, 224, 0.7); color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Contributing</h2>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Development Setup</h3>
<ol style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <li style="box-sizing: border-box;">Fork the repository</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Create a feature branch</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Make your changes</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Test thoroughly</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Submit a pull request</li>
</ol>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Coding Standards</h3>
<ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <li style="box-sizing: border-box;">Follow PSR-4 autoloading</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Use meaningful variable names</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Comment complex logic</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Write descriptive commit messages</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Include error handling</li>
</ul>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Bug Reports</h3>
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Include:</p>
<ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <li style="box-sizing: border-box;">PHP version</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Database type/version</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Steps to reproduce</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Expected vs actual behavior</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Error logs</li>
</ul>
<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background: rgb(209, 217, 224); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 0.555556px solid rgba(209, 217, 224, 0.7); color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Support &amp; Contact</h2>
<ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <li style="box-sizing: border-box;"><strong style="box-sizing: border-box; font-weight: 600;">Author:</strong><span> </span>nnaemekanweke</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">GitHub:</strong><span> </span><a href="https://github.com/nnaemekanweke/api-microframework" target="_blank" rel="noopener noreferrer" style="box-sizing: border-box; background-color: rgba(0, 0, 0, 0); color: rgb(9, 105, 218); text-decoration: underline; text-underline-offset: 0.2rem;">https://github.com/nnaemekanweke/api-microframework</a></li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">Documentation:</strong><span> </span>Updated 2025-07-23 23:04:33 UTC</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;"><strong style="box-sizing: border-box; font-weight: 600;">License:</strong><span> </span>MIT</li>
</ul>
<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background: rgb(209, 217, 224); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
<h2 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 0.555556px solid rgba(209, 217, 224, 0.7); color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Changelog</h2>
<h3 style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.25em; font-weight: 600; line-height: 1.25; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Version 1.0.0 (2025-07-23)</h3>
<ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
   <li style="box-sizing: border-box;">Initial release</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Core API functionality</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Database integration (MySQL/SQLite)</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Authentication system</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Rate limiting</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Logging system</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Migration system</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">CRUD operations</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">Input validation</li>
   <li style="box-sizing: border-box; margin-top: 0.25em;">CORS support</li>
</ul>
<hr style="box-sizing: border-box; height: 0.25em; overflow: hidden; margin: 24px 0px; background: rgb(209, 217, 224); border: 0px; padding: 0px; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
<p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 0px !important; color: rgb(31, 35, 40); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><em style="box-sizing: border-box;">This documentation is maintained by nnaemekanweke. For the latest updates, visit the GitHub repository.</em></p>
API MicroFramework Documentation
Version: 1.0.0
Author: nnaemekanweke
Last Updated: 2025-07-23 23:04:33 UTC
A lightweight, modern PHP API framework designed for rapid development of RESTful APIs with built-in database support, authentication, and comprehensive features.
Table of Contents
[Overview](https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#overview)
[Requirements](https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#requirements)
[Installation](https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#installation)
[Quick Start](https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#quick-start)
[Configuration](https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#configuration)
[Database](https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#database)
[Authentication](https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#authentication)
[API Endpoints](https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#api-endpoints)
[Advanced Features](https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#advanced-features)
[Architecture](https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#architecture)
[Contributing](https://github.com/nnaemekanweke/api-microframework/wiki/Documentation#contributing)
Overview
The API MicroFramework is a lightweight PHP framework specifically designed for building RESTful APIs quickly and efficiently. It provides:
✅ Database Integration (MySQL/SQLite)
✅ Authentication & Authorization
✅ Rate Limiting
✅ Request/Response Handling
✅ Migration System
✅ Logging & Monitoring
✅ CORS Support
✅ Input Validation
✅ MVC Architecture
Requirements
PHP: 8.0 or higher
Database: MySQL 5.7+ or SQLite 3
Extensions: PDO, pdo_mysql (for MySQL), JSON
Web Server: Apache, Nginx, or PHP built-in server
Installation
1. Clone or Download
bash
git clone https://github.com/nnaemekanweke/api-microframework.git
cd api-microframework
2. Set Permissions
bash
chmod -R 755 storage/
chmod +x migrate.php
3. Configure Environment
bash
cp .env.example .env
Edit .env with your database credentials:
env
# Database Configuration
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=microframework
DB_USERNAME=root
DB_PASSWORD=your_password
# Application Settings
APP_NAME="Your API Name"
APP_ENV=production
CURRENT_USER=your_username
4. Create Database
SQL
CREATE DATABASE microframework CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
5. Run Migrations
bash
php migrate.php
6. Start Server
bash
# Development
php -S localhost:8000 -t public/
# Production (use Apache/Nginx)
Quick Start
Basic API Call
bash
# Get API information
curl http://localhost:8000/
# Response:
{
"status": "success",
"message": "API MicroFramework by nnaemekanweke",
"timestamp": "2025-07-23 23:04:33 UTC",
"data": {
"name": "API MicroFramework",
"version": "1.0.0",
"author": "nnaemekanweke",
"environment": "development"
}
}
Authenticated Request
bash
curl -H "X-API-Key: nnaemekanweke-key-123" \
http://localhost:8000/api/v1/users
Configuration
Environment Variables
Variable	Description	Default
DB_CONNECTION	Database driver (mysql/sqlite)	mysql
DB_HOST	Database host	127.0.0.1
DB_PORT	Database port	3306
DB_DATABASE	Database name	microframework
DB_USERNAME	Database username	root
DB_PASSWORD	Database password	(empty)
APP_NAME	Application name	API MicroFramework
APP_ENV	Environment (development/production)	development
CURRENT_USER	Default user for operations	nnaemekanweke
Database Configuration
The framework supports both MySQL and SQLite. Configure in config/database.php:
PHP
return [
'default' => 'mysql',
'connections' => [
'mysql' => [
'driver' => 'mysql',
'host' => $_ENV['DB_HOST'],
'database' => $_ENV['DB_DATABASE'],
// ... other options
],
'sqlite' => [
'driver' => 'sqlite',
'database' => 'storage/database.sqlite',
],
],
];
Database
Migrations
Create new migrations in database/migrations/:
PHP
// Example: 002_create_posts_table.php
<?php
use App\Database;
$sql = "CREATE TABLE posts (
id INT AUTO_INCREMENT PRIMARY KEY,
title VARCHAR(255) NOT NULL,
content TEXT,
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)";
Database::query($sql);
Run migrations:
bash
php migrate.php
Query Builder
PHP
use App\Database;
// Select
$users = Database::select("SELECT * FROM users WHERE active = ?", [1]);
// Insert
$id = Database::insert("INSERT INTO users (name, email) VALUES (?, ?)", 
['John Doe', 'john@example.com']);
// Update
$affected = Database::update("UPDATE users SET name = ? WHERE id = ?", 
['Jane Doe', 1]);
// Delete
$deleted = Database::delete("DELETE FROM users WHERE id = ?", [1]);
Models
Create models extending the base Model class:
PHP
<?php
namespace Models;
use App\Model;
class Post extends Model 
{
protected $table = 'posts';
protected $fillable = ['title', 'content'];
public function getPublished() 
{
return $this->query()
->where('status', 'published')
->orderBy('created_at', 'DESC')
->get();
}
}
Authentication
API Key Authentication
The framework uses API key authentication. Valid keys are defined in middleware/AuthMiddleware.php.
Default API Keys:
nnaemekanweke-key-123 (Admin)
dev-key-456 (Developer)
Usage:
bash
curl -H "X-API-Key: nnaemekanweke-key-123" \
http://localhost:8000/api/v1/users
Custom Authentication:
Modify middleware/AuthMiddleware.php to integrate with your user system:
PHP
public function handle($request) 
{
$apiKey = $request->header('X-API-Key');
// Validate against database
$user = Database::selectOne(
"SELECT * FROM api_keys WHERE key_value = ? AND active = 1", 
[$apiKey]
);
if (!$user) {
$response = Response::error('Invalid API Key', 401);
$response->send();
exit();
}
$_ENV['CURRENT_USER'] = $user['username'];
}
API Endpoints
Base URL
Code
http://your-domain.com/api/v1
Authentication
All endpoints except root (/) and status (/api/v1) require API key authentication.
Core Endpoints
1. API Information
HTTP
GET /
Response:
JSON
{
"status": "success",
"message": "API MicroFramework by nnaemekanweke",
"timestamp": "2025-07-23 23:04:33 UTC",
"data": {
"name": "API MicroFramework",
"version": "1.0.0",
"author": "nnaemekanweke",
"environment": "development",
"endpoints": {
"GET /": "API information",
"GET /api/v1": "API v1 status",
"GET /api/v1/users": "List users"
}
}
}
2. API Status
HTTP
GET /api/v1
Response:
JSON
{
"status": "success",
"message": "API v1 is healthy and running",
"timestamp": "2025-07-23 23:04:33 UTC",
"data": {
"version": "1.0.0",
"status": "active",
"uptime": "Running",
"current_user": "nnaemekanweke",
"memory_usage": "2.1 MB",
"php_version": "8.2.0"
}
}
User Management
3. List Users
HTTP
GET /api/v1/users
Headers:
Code
X-API-Key: nnaemekanweke-key-123
Query Parameters:
page (int): Page number (default: 1)
limit (int): Items per page (default: 10)
search (string): Search in name/email
Example:
bash
curl -H "X-API-Key: nnaemekanweke-key-123" \
"http://localhost:8000/api/v1/users?page=1&limit=5&search=john"
Response:
JSON
{
"status": "success",
"message": "Users retrieved successfully",
"timestamp": "2025-07-23 23:04:33 UTC",
"data": {
"users": [
{
"id": 1,
"name": "nnaemekanweke",
"email": "nnaemeka@example.com",
"created_at": "2025-07-23 22:38:11",
"created_by": "nnaemekanweke"
}
],
"pagination": {
"current_page": 1,
"per_page": 10,
"total": 4,
"total_pages": 1,
"has_next": false,
"has_prev": false
}
}
}
4. Get User by ID
HTTP
GET /api/v1/users/{id}
Headers:
Code
X-API-Key: nnaemekanweke-key-123
Example:
bash
curl -H "X-API-Key: nnaemekanweke-key-123" \
http://localhost:8000/api/v1/users/1
5. Create User
HTTP
POST /api/v1/users
Headers:
Code
Content-Type: application/json
X-API-Key: nnaemekanweke-key-123
Body:
JSON
{
"name": "John Doe",
"email": "john@example.com"
}
Example:
bash
curl -X POST http://localhost:8000/api/v1/users \
-H "Content-Type: application/json" \
-H "X-API-Key: nnaemekanweke-key-123" \
-d '{"name":"John Doe","email":"john@example.com"}'
Response:
JSON
{
"status": "success",
"message": "User created successfully",
"timestamp": "2025-07-23 23:04:33 UTC",
"data": {
"id": 6,
"name": "John Doe",
"email": "john@example.com",
"created_at": "2025-07-23 23:04:33",
"created_by": "nnaemekanweke"
}
}
6. Update User
HTTP
PUT /api/v1/users/{id}
Headers:
Code
Content-Type: application/json
X-API-Key: nnaemekanweke-key-123
Body:
JSON
{
"name": "John Smith",
"email": "johnsmith@example.com"
}
7. Delete User
HTTP
DELETE /api/v1/users/{id}
Headers:
Code
X-API-Key: nnaemekanweke-key-123
Error Responses
All errors follow a consistent format:
JSON
{
"status": "error",
"message": "Error description",
"timestamp": "2025-07-23 23:04:33 UTC",
"errors": {
"field": "Specific field error"
}
}
Common Error Codes
Code	Description
400	Bad Request - Invalid input
401	Unauthorized - Missing/invalid API key
404	Not Found - Resource doesn't exist
422	Validation Error - Input validation failed
429	Too Many Requests - Rate limit exceeded
500	Internal Server Error
Validation Errors
JSON
{
"status": "error",
"message": "Validation failed",
"timestamp": "2025-07-23 23:04:33 UTC",
"errors": {
"name": "Name is required",
"email": "Invalid email format"
}
}
Advanced Features
Rate Limiting
Default: 100 requests per hour per IP address.
Configure in middleware/RateLimitMiddleware.php:
PHP
protected $maxRequests = 100; // per hour
protected $window = 3600; // 1 hour in seconds
Logging
Logs are automatically created in storage/logs/api-YYYY-MM-DD.log.
Log Levels:
INFO - General information
WARNING - Warning conditions
ERROR - Error conditions
Manual Logging:
PHP
use App\Logger;
Logger::info('User created', ['user_id' => 123]);
Logger::warning('Rate limit approaching', ['ip' => '127.0.0.1']);
Logger::error('Database connection failed', ['error' => $e->getMessage()]);
Custom Middleware
Create middleware in middleware/ directory:
PHP
<?php
namespace Middleware;
use App\Response;
class CustomMiddleware 
{
public function handle($request) 
{
// Your middleware logic
if (!$condition) {
$response = Response::error('Access denied', 403);
$response->send();
exit();
}
}
}
Apply in routes:
PHP
$this->middleware('Middleware\CustomMiddleware')
->get('/protected', 'Controller@method');
Database Transactions
PHP
use App\Database;
$pdo = Database::connection();
$pdo->beginTransaction();
try {
Database::insert("INSERT INTO users ...", $userData);
Database::insert("INSERT INTO profiles ...", $profileData);
$pdo->commit();
} catch (Exception $e) {
$pdo->rollback();
throw $e;
}
Architecture
Directory Structure
Code
microframework/
├── config/
│   └── database.php          # Database configuration
├── controllers/
│   ├── ApiController.php     # API info & status
│   └── UserController.php    # User management
├── database/
│   └── migrations/           # Database migrations
├── middleware/
│   ├── AuthMiddleware.php    # API key authentication
│   └── RateLimitMiddleware.php # Rate limiting
├── models/
│   └── User.php             # User model
├── public/
│   └── index.php            # Entry point
├── routes/
│   └── api.php              # Route definitions
├── src/
│   ├── App.php              # Application class
│   ├── Database.php         # Database connection
│   ├── Logger.php           # Logging system
│   ├── Migration.php        # Migration runner
│   ├── Model.php            # Base model class
│   ├── QueryBuilder.php     # Query builder
│   ├── Request.php          # Request handling
│   ├── Response.php         # Response handling
│   └── Router.php           # Routing system
├── storage/
│   ├── logs/                # Application logs
│   └── cache/               # Cache files
├── .env                     # Environment configuration
├── autoload.php             # Autoloader
└── migrate.php              # Migration runner
Request Lifecycle
Entry Point (public/index.php)
Environment Loading (.env)
Application Bootstrap (src/App.php)
Request Capture (src/Request.php)
Middleware Processing (middleware/)
Route Matching (src/Router.php)
Controller Execution (controllers/)
Model Operations (models/)
Response Generation (src/Response.php)
Logging (src/Logger.php)
Adding New Features
1. Create a Model
PHP
<?php
namespace Models;
use App\Model;
class Post extends Model 
{
protected $table = 'posts';
protected $fillable = ['title', 'content', 'author_id'];
}
2. Create a Controller
PHP
<?php
namespace Controllers;
use App\Response;
use Models\Post;
class PostController 
{
public function index($request) 
{
$posts = (new Post())->all();
return Response::success($posts, 'Posts retrieved');
}
}
3. Add Routes
PHP
// In routes/api.php
$this->middleware('Middleware\AuthMiddleware')
->get('/api/v1/posts', 'Controllers\PostController@index');
4. Create Migration
PHP
<?php
// In database/migrations/003_create_posts_table.php
use App\Database;
$sql = "CREATE TABLE posts (
id INT AUTO_INCREMENT PRIMARY KEY,
title VARCHAR(255) NOT NULL,
content TEXT,
author_id INT,
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)";
Database::query($sql);
Production Deployment
Apache Configuration
Create .htaccess in public directory:
apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.php [QSA,L]
Nginx Configuration
Nginx
server {
listen 80;
server_name your-domain.com;
root /path/to/microframework/public;
index index.php;
location / {
try_files $uri $uri/ /index.php?$query_string;
}
location ~ \.php$ {
fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
fastcgi_index index.php;
fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
include fastcgi_params;
}
}
Environment Setup
bash
# Set permissions
chmod -R 755 storage/
chown -R www-data:www-data storage/
# Install dependencies (if using Composer)
composer install --no-dev --optimize-autoloader
# Set environment
cp .env.example .env
# Edit .env with production values
Testing
API Testing Examples
bash
# Test API health
curl http://your-api.com/
# Test authentication
curl -H "X-API-Key: your-key" http://your-api.com/api/v1/users
# Test CRUD operations
curl -X POST http://your-api.com/api/v1/users \
-H "Content-Type: application/json" \
-H "X-API-Key: your-key" \
-d '{"name":"Test User","email":"test@example.com"}'
# Test pagination
curl -H "X-API-Key: your-key" \
"http://your-api.com/api/v1/users?page=2&limit=5"
# Test search
curl -H "X-API-Key: your-key" \
"http://your-api.com/api/v1/users?search=john"
Performance Testing
bash
# Load testing with Apache Bench
ab -n 1000 -c 10 -H "X-API-Key: your-key" http://your-api.com/api/v1/users
# Check response times
time curl -H "X-API-Key: your-key" http://your-api.com/api/v1/users
Contributing
Development Setup
Fork the repository
Create a feature branch
Make your changes
Test thoroughly
Submit a pull request
Coding Standards
Follow PSR-4 autoloading
Use meaningful variable names
Comment complex logic
Write descriptive commit messages
Include error handling
Bug Reports
Include:
PHP version
Database type/version
Steps to reproduce
Expected vs actual behavior
Error logs
Support & Contact
Author: nnaemekanweke
GitHub: https://github.com/nnaemekanweke/api-microframework
Documentation: Updated 2025-07-23 23:04:33 UTC
License: MIT
Changelog
Version 1.0.0 (2025-07-23)
Initial release
Core API functionality
Database integration (MySQL/SQLite)
Authentication system
Rate limiting
Logging system
Migration system
CRUD operations
Input validation
CORS support
This documentation is maintained by nnaemekanweke. For the latest updates, visit the GitHub repository.