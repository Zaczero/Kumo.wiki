1. First of all make sure that the `nginx -s reload` command is working properly
2. Edit the Nginx configuration `nginx.conf` file and add the following line `include /etc/nginx/snippets/kumo.conf;`
   *(path must be the same as *NginxBlockSnippetFile* from Kumo `config.json` file)*
3. Double-check that you have configured [Nginx rate limiting](https://www.nginx.com/blog/rate-limiting-nginx/) properly
   and that you are getting [user's real ip](https://www.mysterydata.com/how-to-get-the-real-ip-address-using-cloudflare-and-nginx-cwp-centos-web-panel/) from the Cloudflare header
   *([latest Cloudflare IP ranges](https://www.cloudflare.com/ips/))*