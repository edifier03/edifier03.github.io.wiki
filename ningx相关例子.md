*  [nginx静动态分离](https://raw.githubusercontent.com/wiki/edifier03/edifier03.github.io/doc/nginx.config/nginxConfig(%E9%9D%99%E5%8A%A8%E6%80%81%E5%88%86%E7%A6%BB).txt)
* [nginx负载均衡](https://raw.githubusercontent.com/wiki/edifier03/edifier03.github.io/doc/nginx.config/nginxConfig(%E8%B4%9F%E8%BD%BD%E5%9D%87%E8%A1%A1).txt)
* [nginxWEB缓存](https://raw.githubusercontent.com/wiki/edifier03/edifier03.github.io/doc/nginx.config/nginxConfig(web%E7%BC%93%E5%AD%98).txt) <br/>

  遇到问题，导致缓存无效，主要是因为返回的头文件没有忽略<br/>
  proxy_ignore_headers "Cache-Control" "Expires" "Set-Cookie";<br/>