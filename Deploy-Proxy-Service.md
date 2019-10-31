**Example**

***request***

http://10.57.241.140:8008/k8s/clusters/c-c5sf8/api/v1/namespaces/istio-system/services/http:kiali-http:80/proxy/console/graph/namespaces/?edges=noEdgeLabels&graphType=versionedApp&namespaces=api-space&unusedNodes=true&injectServiceNodes=true&pi=15000&duration=60&layout=dagre

***redirect***

https://10.62.164.168/k8s/clusters/c-q87xk/api/v1/namespaces/istio-system/services/http:kiali-http:80/proxy/console/graph/namespaces/?edges=noEdgeLabels&graphType=versionedApp&namespaces=api-space&unusedNodes=true&injectServiceNodes=true&pi=15000&duration=60&layout=dagre

**Command for nginx**

sudo yum install nginx

sudo systemctl enable nginx

sudo systemctl start nginx

sudo systemctl restart nginx

sudo systemctl stop nginx

sudo nginx -t
find out the path of config file and test

**Config for nginx**

sudo vi /etc/nginx/nginx.conf


    server {
        listen       8008 default_server;
        root         /usr/share/nginx/html;

        rewrite ^/(.*)$ https://10.62.164.163/$1;

        # Load configuration files for the default server block.
        include /etc/nginx/default.d/*.conf;

        location / {
        }

        error_page 404 /404.html;
            location = /40x.html {
        }

        error_page 500 502 503 504 /50x.html;
            location = /50x.html {
        }
    }

